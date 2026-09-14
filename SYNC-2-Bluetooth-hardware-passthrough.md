# SYNC 2 real Bluetooth controller passthrough

Investigation and implementation dated 2026-09-14. Branch `codex/sync2-bluetooth-passthrough`, commit `faeca5c0`, based on main commit `6391141f`, implements an opt-in UART-HCI to USB-HCI bridge for a dedicated physical BR/EDR controller. Physical discovery, pairing, music, and calls remain unvalidated. No host adapter driver, pairing, firmware, or radio configuration was changed during development.

## Current state and host requirements

`sync2-bt-hci` adds only two historical documentation commits. Its Broadcom startup stub is already in `main`. The guest contains its own Bluetooth stack and profiles; a controller bridge can reuse those rather than reimplementing L2CAP, SDP, RFCOMM, or A2DP in CERF. The existing stub accepts only H4 command packets and cannot carry connections or media data.

A read-only host inventory found an Intel Wireless Bluetooth USB radio, VID `8087`, PID `0029`, currently bound to Windows' `BTHUSB` service. This establishes its presence, not passthrough compatibility. Its driver was not changed and no HCI commands were sent. Prefer a separate, explicitly selected adapter for testing so Windows can continue using its normal radio.

Windows' standard Bluetooth stack exposes higher-level services, not the transparent guest-owned controller interface needed here. For direct USB access, the selected adapter needs a suitable USB driver binding. The current [libusb Windows documentation](https://github.com/libusb/libusb/wiki/Windows) recommends WinUSB, with libusbK for limitations; it discourages UsbDk because of stability concerns. Driver replacement dedicates that device to the passthrough backend rather than Windows Bluetooth. Do not automatically select the first radio or automatically replace its driver.

The implementation uses libusb 1.0.29 from the pinned vcpkg registry for enumeration, asynchronous input, cancellation, and isochronous transfers. The transport has no vendor-ID allowlist. An adapter still needs a compatible USB driver and working controller firmware before CERF opens it; vendor firmware loading is not implemented. A dedicated, already initialized BR/EDR controller is the hardware requirement.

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

The BD_ADDR check rules out a naive byte-for-byte bridge. CERF resets the physical controller and reads its actual address before starting guest traffic. During the Broadcom bootstrap, the first guest read returns a temporary different address; the local FC01 acknowledgement switches subsequent reads to the actual adapter address. FC2E restarts this bootstrap phase, while ordinary HCI Reset does not. The postload trace continues through c07f78bc/c07f81b0, storing the second read. The requested FC01 address is never written to hardware. This policy is covered by offline tests; physical pairing persistence still needs validation.

[Dolphin's real Bluetooth backend](https://raw.githubusercontent.com/dolphin-emu/dolphin/master/Source/Core/Core/IOS/USB/Bluetooth/BTReal.cpp) is useful precedent for a real-controller bridge with selected vendor-command interception, but its Wii-specific capability adjustments and key handling should not be copied as SYNC behavior.

## Original prerequisite findings

1. **Packet framing:** `FordSync2BtHci::OnGuestTx` accepts only type `01`, assumes an eight-bit payload length, and uses a 259-byte command buffer. ACL needs separate framing and a larger bounded packet capacity. ACL payload bytes must never be scanned as fresh command indicators.
2. **Lossless receive delivery:** `FreescaleSdmaBase::SdmaRxDeliver` originally returned only a boolean. It can consume a prefix, encounter an unarmed descriptor, and return true. `FreescaleUartBase::InjectRx` then returns immediately, discarding the suffix. Return a consumed-byte count and retain/drain pending bytes when receive capacity becomes available. This is a static code finding, not a reproduced Bluetooth failure.
3. **Concurrency:** `rx_fifo_` and UART register/IRQ handling originally had no common mutex. A USB worker must not call `InjectRx` concurrently with unsynchronized guest reads. Use a synchronized delivery path or emulator-thread dispatch, preserving lock order. `EmulationFreeze::WorkerSection` coordinates with snapshots; by itself it is not mutual exclusion with other readers of that shared freeze lock.
4. **Lifecycle:** USB handles, outstanding transfers, and live radio links cannot be serialized as guest RAM. Initial passthrough should require cold boot, with explicit disconnect/reset handling on close or unplug. Saved-state resume needs its own reconnect/reset contract; restoring an old connection handle while keeping the real radio live is invalid. This must be integrated deliberately with automatic ignition/session resume.

## Using the implementation

Append `--bluetooth-usb=VVVV:PPPP` to the normal CERF command line, replacing the placeholders with four hexadecimal VID and PID digits. Add `--log=BLUETOOTH` for adapter/interface diagnostics. The option is valid only for the Ford SYNC 2 board. Exactly one matching USB device must exist; zero or multiple matches are rejected before opening hardware. There is no automatic driver replacement, adapter selection, or firmware upload. Omitting the option retains the original startup stub.

The selected adapter must be accessible through WinUSB or libusbK on Windows. It is dedicated to the guest for the session; Windows Bluetooth applications cannot use it simultaneously. VID/PID identifies the selected hardware, not a brand-specific implementation. USB descriptors supply the interface and endpoint addresses. The backend passes actual standard HCI capabilities, command credits, buffer sizes, events, and completion accounting through unchanged.

`FC2E`, `FC4C`, and `FC4E` are acknowledged locally for SYNC's firmware bootstrap, with argument-length validation and the traced two-byte launch announcement. `FC01` is local identity compatibility as described above. Other vendor commands receive Unknown HCI Command; none reach physical hardware. This includes `FC1D`: the traced guest function drains its response without using its status or PCM parameters. Standard commands, ACL packets, and synchronous packets use the real controller.

Receive retry follows MCIMX51RM Rev. 1 §52.12.3.4 (HSTART) and §52.23.1.1, Table 52-96/Figure 52-82 (descriptor ownership, count, and rearming). The RX path retains up to 1 MiB of pending UART data, removes only the exact number of bytes consumed by SDMA, and retries on RX channel HSTART. UART reads, writes, injection, and SDMA share a recursive mutex; the USB worker also obeys the snapshot freeze lock order. Pending UART bytes are saved in ordinary, non-passthrough snapshots. This changes state format 18 to 19: old snapshots require a fresh cold boot.

Passthrough always cold-boots, ignoring the normal boot-state selection, and rejects state save/restore while attached. Live controller handles and links are not resumable from guest RAM. Normal shutdown stops the worker, cancels and drains outstanding transfers, resets the controller, releases claimed interfaces, and closes USB handles. USB failures produce an explicit error and terminate the session; automatic reconnect is not implemented.

Synchronous data uses a descriptor-selected isochronous alternate setting, two queued input transfers, and one shared H4 reassembler across transfers. Output packet counts respect high-speed frame boundaries. Voice bandwidth is released on HCI Reset or the final synchronous-link disconnection. This supplies a transport path; it does not establish which audio route the guest selects during a real call. WinUSB isochronous support requires Windows 8.1 or later. See [Microsoft's isochronous transfer requirements](https://learn.microsoft.com/en-us/windows-hardware/drivers/usbcon/usb-client-driver-contract-in-windows-8) and [libusb's Windows support](https://github.com/libusb/libusb/wiki/Windows).

## Build and offline validation

Build with `./build.ps1 -Mode production`, then run `python tools/check_bluetooth_passthrough.py` from an x86 MSVC developer prompt using the same compiler toolset. The fixtures link against the actual Release objects. The USB fixture supplies simulated libusb functions, so these tests do not enumerate, claim, or configure host hardware.

Verified on 2026-09-14 with MSVC 14.44.35207, Release Win32 production:

- Full `build.ps1` run: **12 succeeded, 0 failed**.
- `tools/check_bluetooth_passthrough.py`: **passed** against the resulting production objects.
- H4 framing: zero and maximum payload lengths for commands, ACL, SCO, and events; embedded packet-type bytes and invalid indicators.
- SYNC bootstrap: local firmware handshake, final real address, argument checks, rejection of every other vendor opcode, and forwarding of standard commands and data.
- UART/SDMA: receive before descriptors are armed, partial consumption, HSTART retry, IRQ behavior, snapshot roundtrip, and ordered concurrent delivery of 100,000 bytes.
- Simulated USB: descriptor-derived endpoints, startup address read, H4 removal/restoration, unchanged controller credits and buffer response, fragmented input across transfers, high-speed SCO packet grouping, reset, cancellation, cleanup, and missing/ambiguous selection before device open.
The Windows static libusb overlay port disables `/GL` for libusb Release objects, without changing other dependency packages. The upstream libusb MSBuild project otherwise embeds compiler-specific intermediate code into its static library, which fails to link when vcpkg uses a newer compiler than CERF's selected supported toolset. This does not change the adapter protocol or introduce a runtime DLL.

Hardware validation remains: explicitly bind a dedicated adapter, boot SYNC, test inquiry and pairing, reconnect after a cold boot, then combine with the entertainment/audio integration branch for music and controls. Calls need separate SCO/PCM routing and timing validation. USB MP3 playback establishes the host PCM output path, not Bluetooth profile or call support.

## Reproduction and artifacts

Headless Ghidra project: `D:/Repositories/cerf/tmp/power_audio_re_20260914/bthuart`. Use `-process BTHUART.dll -readOnly -noanalysis` after import. Existing `FindStringRefs.java` located the SCO read diagnostic; `DecompMany.java` produced the function bodies above.

Raw local outputs: `tmp/bth-packet-read.c`, `tmp/bth-transport.c`, `tmp/bth-initialization.c`, `tmp/bth-vendor-commands.c`, and `tmp/bth-sco-refs.txt`. Authoritative transport HTML and Broadcom source are stored under `references/bluetooth/`. The original investigation was read-only; the implementation branch and offline checks are described above. Physical hardware testing is still pending. The historical branch notes are preserved at [Archive bt hci](Archive-bt-hci).
