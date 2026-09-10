# Devices, I/O, and time

[Onboarding](Onboarding) · Next: [Display and Guest Additions](Architecture-display-and-Guest-Additions)

## Register behavior is the hardware interface

The peripheral dispatcher routes physical register ranges to live device implementations using width-specific handlers. Its lookup structures and last-hit cache reduce dispatch cost; they do not supply hardware semantics. A device must implement what the guest driver expects from each register: read-only bits, write-one-to-clear behavior, FIFO effects, reset values, and interrupt consequences where the actual hardware specifies them.

The base peripheral's default read/write behavior fails for unimplemented accesses. Do not make an unknown register appear successful by returning an invented ready bit. Ground new behavior in a permitted hardware reference and the guest driver's observed use. The contributor workflow explains the repository's evidence requirements.

## Interrupts connect device state to CPU execution

```mermaid
sequenceDiagram
  participant Guest as Guest driver
  participant Device as Peripheral
  participant Intc as Interrupt controller
  participant CPU as CPU channel and JIT
  Guest->>Device: Configure or start operation through MMIO
  Device->>Device: Update status on completion
  Device->>Intc: Assert source level
  Intc->>CPU: Publish pending unmasked interrupt
  CPU->>CPU: Exit chain and enter guest exception when eligible
  CPU->>Guest: Execute guest interrupt handler
  Guest->>Device: Acknowledge or clear source
  Device->>Intc: Recompute or deassert level
```

For ARM, interrupt-line state persists; the chain-exit kick is a separate mechanism that brings execution back to a point where delivery can be considered. CPU masking and sleep state affect delivery eligibility. Clearing a kick is not the same thing as clearing a hardware interrupt. The i.MX51 [TZIC](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_tzic.cpp) is a concrete example of pending/mask state feeding the CPU channel.

Diagnose a stuck interrupt by walking the entire chain: device status, source assertion, controller masks, CPU gate, exception entry, and the driver's acknowledge. After restore, those relationships must be rebuilt as well as the numeric registers.

## Time and host concurrency

[VirtualClock](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/virtual_clock.cpp) derives active emulation time from host performance-counter time, excluding paused intervals and reanchoring on resume. This is not a cycle-accurate clock or a guarantee of deterministic replay.

[VirtualTimerList](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/virtual_timer_list.cpp) owns a worker that waits for deadlines and wake signals. Expired callbacks touch emulated state under the shared freeze protocol; waiting occurs outside that protected section. Some devices have dedicated workers, so the timer list is not a universal scheduler for every peripheral.

A device worker should join the emulation-freeze protocol before acquiring its device lock. Do not keep a shared freeze section across sleep or join. Otherwise saving state can deadlock while waiting for an apparently idle worker. See [state and lifecycle](Architecture-state-and-lifecycle).

## Storage and networking

Disk-backed media use a `DiskImage` object per attached disk. Device models translate controller operations into backing-file reads and writes. Disk persistence and snapshot persistence are separate: restoring CPU and RAM does not roll an external disk file back to its earlier contents. Keep media provenance with reproduction records.

[NetworkBackend](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/net/network_backend.h) separates guest-facing adapters from host packet transport. [SlirpBackend](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/net/slirp_backend.cpp) implements user-mode networking through libslirp; a null backend covers disabled networking. A guest NIC still needs its own register, descriptor, interrupt, and packet-delivery behavior. Backend connectivity alone does not establish that a guest driver initialized correctly.

For a missing packet, trace guest descriptor submission, adapter transmission, backend delivery, receiver dispatch, and the guest receive interrupt separately. For removable media, distinguish attachment/UI state, controller-visible status, guest enumeration, and filesystem mounting.
