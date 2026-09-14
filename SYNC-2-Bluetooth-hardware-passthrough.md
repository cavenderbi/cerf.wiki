# SYNC 2 real Bluetooth controller passthrough

Investigation dated 2026-09-14. The feasible design is a UART-HCI to USB-HCI bridge backed by a dedicated physical BR/EDR controller. This is an implementation proposal supported by code and guest-driver traces, not a hardware-validated feature. No adapter driver, pairing, firmware, or radio configuration was changed.

## Current state and host requirements

`sync2-bt-hci` adds only two historical documentation commits. Its Broadcom startup stub is already in `main`. The guest contains its own Bluetooth stack and profiles; a controller bridge can reuse those rather than reimplementing L2CAP, SDP, RFCOMM, or A2DP in CERF. The existing stub accepts only H4 command packets and cannot carry connections or media data.

A read-only host inventory found an Intel Wireless Bluetooth USB radio, VID `8087`, PID `0029`, currently bound to Windows' `BTHUSB` service. This establishes its presence, not passthrough compatibility. Its driver was not changed and no HCI commands were sent. Prefer a separate, explicitly selected adapter for testing so Windows can continue using its normal radio.

Windows' standard Bluetooth stack exposes higher-level services, not the transparent guest-owned controller interface needed here. For direct USB access, the selected adapter needs a suitable USB driver binding. The current [libusb Windows documentation](https://github.com/libusb/libusb/wiki/Windows) recommends WinUSB, with libusbK for limitations; it discourages UsbDk because of stability concerns. Driver replacement dedicates that device to the passthrough backend rather than Windows Bluetooth. Do not automatically select the first radio or automatically replace its driver.

For CERF's Windows-only first implementation, native WinUSB is a reasonable minimal backend: no existing libusb dependency is present in `vcpkg.json`. Endpoint enumeration, asynchronous transfers, cancellation, and interface selection are still necessary. An adapter requiring vendor firmware initialization adds a separate compatibility problem. Start with a controller verified to work after ordinary enumeration; do not assume an arbitrary Intel or Realtek device is ready without its vendor driver. Native WinUSB versus libusb remains an implementation choice, not a claim of tested compatibility.

## Transport boundary

Keep the guest's UART1/COM1 at `0x73FBC000`. The guest need not see a USB dongle or change its driver. Replace the command-only companion behavior with a complete packet bridge, retaining a narrow Broadcom initialization compatibility layer.

| Guest H4 packet | USB transfer |
| --- | --- |
| `01`: command, three-byte header plus byte-sized parameter length | Control OUT; remove H4 indicator |
| `02`: ACL, four-byte header plus 16-bit payload length | Bulk OUT/IN; add/remove H4 indicator |
| `04`: event, two-byte header plus byte-sized payload length | Interrupt IN; prepend H4 indicator |
| `03`: synchronous data, three-byte header plus byte-sized payload length | Isochronous OUT/IN; requires voice-interface alternate-setting management |

Use descriptor-derived endpoints, not hard-coded endpoint addresses. Preserve packet boundaries, asynchronous events, Command Status/Complete responses, controller command credits, and Number Of Completed Packets flow control. USB completion is not Bluetooth packet completion. Do not forward CERF's existing fixed capability/buffer replies once the real controller is operational; any compatibility restrictions must be consistent with actual hardware capacity.

The [Bluetooth UART transport specification](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-54/out/en/host-controller-interface/uart-transport-layer.html) defines the H4 packet indicators. The [USB transport specification](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-54/out/en/host-controller-interface/usb-transport-layer.html) defines control, interrupt, bulk, and synchronous-data interfaces. Its USB transaction size is distinct from an HCI packet size: a packet can span several USB transactions within a transfer.

```mermaid
flowchart LR
    G[SYNC guest Bluetooth stack] <--> U[Emulated UART1 and SDMA]
    U <--> B[H4 packet bridge and Broadcom startup compatibility]
    B <--> W[Windows USB backend]
    W <--> R[Dedicated real Bluetooth controller]
    R <--> P[Phone]
```

## Guest-driver evidence

Analyzed `tmp/fresh_extract3/fs/Windows/BTHUART.dll`, image base `c07f0000`, SHA256 `9a12346653b8d53a98f980dbdea3a78d421866a5b61401439937b529141609aa`. Historical code comments use a different load base; the addresses below are from this analyzed image.

| Function | Verified behavior |
| --- | --- |
| `HCI_WritePacket`, `c07f561c` | Prepends the caller's packet type and writes it to the serial transport. Checks an existing payload limit of 4096 bytes. |
| `HCI_ReadPacket`, `c07f5700` | Parses ACL, synchronous-data, and event packets with their respective header lengths and bounds checks. This confirms the driver can transport SCO data; it does not prove the active HFP route uses it. |
| `HCI_ReadHciParameters`, `c07f4d1c` | Advertises a 4096-byte transport limit and reads compatibility/time-out settings. The inspected registry names include ResetDelay, SpecV10a, SpecV11, WriteTimeout, Flags, and Drift. |
| Initialization, `c07f5de0` | Runs preload retries and postload; failed initialization can enter the guest recovery/reboot path. |
| Postload, `c07f66e0` | Reads BD_ADDR, invokes the address-write helper, reads it again, and requires the six-byte values to differ before proceeding. |
| Address write, `c07f74b0` | Builds vendor opcode `FC01` with a registry-derived/generated address and reverses byte order for the command. |
| Address read, `c07f76d4` | Sends standard `1009` and validates its response. |
| PCM parameter query, `c07f77c0` | Sends vendor `FC1D`, reads the returned event framing and drains its payload; this function does not apply the returned PCM parameters. |

The [Linux Broadcom driver](https://raw.githubusercontent.com/torvalds/linux/master/drivers/bluetooth/btbcm.c) independently identifies `FC01` as address setting, `FC1D` as reading PCM parameters, `FC1C` as writing them, and `FC2E` as starting firmware download. Do not send SYNC's BCM4325 patchram or chip-specific configuration commands to an unrelated controller.

The existing stub's `FC2E`/`FC4C`/`FC4E` firmware handshake and special launch bytes can remain local. Standard operational commands should obtain real results. Unknown vendor commands must not inherit the current unconditional-success fallback: inventory them and implement or reject them with the appropriate response semantics.

The BD_ADDR check rules out a naive byte-for-byte bridge. A candidate policy is to satisfy the early Broadcom bootstrap using a temporary identity, then expose the real adapter address for operation and keep the guest's persistent identity consistent. This is not yet an implemented or validated policy. Trace all later consumers of the address and guest pairing-key storage before choosing it. Do not promise arbitrary address spoofing on generic adapters or expose one operational address while the radio uses another.

[Dolphin's real Bluetooth backend](https://raw.githubusercontent.com/dolphin-emu/dolphin/master/Source/Core/Core/IOS/USB/Bluetooth/BTReal.cpp) is useful precedent for a real-controller bridge with selected vendor-command interception, but its Wii-specific capability adjustments and key handling should not be copied as SYNC behavior.

## CERF prerequisites found by inspection

1. **Packet framing:** `FordSync2BtHci::OnGuestTx` accepts only type `01`, assumes an eight-bit payload length, and uses a 259-byte command buffer. ACL needs separate framing and a larger bounded packet capacity. ACL payload bytes must never be scanned as fresh command indicators.
2. **Lossless receive delivery:** `FreescaleSdmaBase::SdmaRxDeliver` returns only a boolean. It can consume a prefix, encounter an unarmed descriptor, and return true. `FreescaleUartBase::InjectRx` then returns immediately, discarding the suffix. Return a consumed-byte count and retain/drain pending bytes when receive capacity becomes available. This is a static code finding, not a reproduced Bluetooth failure.
3. **Concurrency:** `rx_fifo_` and UART register/IRQ handling currently have no common mutex. A USB worker must not call `InjectRx` concurrently with unsynchronized guest reads. Use a synchronized delivery path or emulator-thread dispatch, preserving lock order. `EmulationFreeze::WorkerSection` coordinates with snapshots; by itself it is not mutual exclusion with other readers of that shared freeze lock.
4. **Lifecycle:** USB handles, outstanding transfers, and live radio links cannot be serialized as guest RAM. Initial passthrough should require cold boot, with explicit disconnect/reset handling on close or unplug. Saved-state resume needs its own reconnect/reset contract; restoring an old connection handle while keeping the real radio live is invalid. This must be integrated deliberately with automatic ignition/session resume.

## Staged implementation and testing

Proposed focused branches from current `main`; none created for this research-only pass:

1. `codex/uart-sdma-rx-retention`: consumed counts, pending receive data, and synchronization. Offline tests cover partial/no DMA capacity, rearming, ordered delivery, and reset.
2. `codex/sync2-bt-h4-transport`: complete command/ACL/event framing and the traced startup compatibility boundary. Offline tests replay fragmented/coalesced packets, embedded type bytes, maximum lengths, event order, and real command-credit handling using a scripted controller.
3. `codex/sync2-bt-usb-passthrough`: explicit adapter selection, native USB backend, asynchronous receive, cancellation, unplug, and clear unavailable-device reporting. Test descriptor interpretation with fixtures; then validate open/reset/inquiry/pairing on the selected physical adapter when the user returns.
4. Add these to an integration branch with entertainment/audio for media testing. Discovery and pairing are the first hardware milestones, followed by Bluetooth music and media controls. USB MP3 playback proves the host PCM output path but does not prove the guest Bluetooth codec or routing path. HFP call audio remains a separate milestone.

Call audio may need USB SCO transport, a guest PCM route, or both. The UART driver's SCO parser is encouraging but does not establish which path this image selects during a call. WinUSB supports isochronous transfers on Windows 8.1 and later, per [Microsoft's isochronous-transfer documentation](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/getting-set-up-to-use-windows-devices-usb). A backend must select the required alternate interface and handle packet status/timing; successful ACL traffic alone does not validate calls. Preserve CERF's older-host compatibility when adding optional newer Windows APIs.

Enough is understood to implement the transport prerequisites and an opt-in discovery/pairing prototype. Full audio/call support, the identity compatibility policy, and saved-state behavior are not yet fully understood or hardware-tested.

## Reproduction and artifacts

Headless Ghidra project: `D:/Repositories/cerf/tmp/power_audio_re_20260914/bthuart`. Use `-process BTHUART.dll -readOnly -noanalysis` after import. Existing `FindStringRefs.java` located the SCO read diagnostic; `DecompMany.java` produced the function bodies above.

Raw local outputs: `tmp/bth-packet-read.c`, `tmp/bth-transport.c`, `tmp/bth-initialization.c`, `tmp/bth-vendor-commands.c`, and `tmp/bth-sco-refs.txt`. Authoritative transport HTML and Broadcom source are stored under `references/bluetooth/`. No code changes or hardware tests were performed in this investigation. The historical branch notes are preserved at [Archive bt hci](Archive-bt-hci).
