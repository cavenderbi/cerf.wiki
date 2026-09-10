# State and lifecycle

[Onboarding](Onboarding) · Next: [First contribution](Onboarding-first-contribution)

## Four different operations

| Operation | What it means |
| --- | --- |
| Cold boot | Start through the selected cold-entry path without applying saved state. |
| Warm boot | Apply the RAM/flash portion of a saved image, then follow boot behavior rather than full CPU/device resume. |
| Full resume | Restore serialized CPU, MMU, memory, peripheral, and related presentation/reset state. |
| Guest deep sleep | A runtime guest power transition whose wake behavior follows the CPU/SoC contract. |

Host pause is another distinct operation: it suspends active execution/time without becoming a guest power-state transition. WFI-style idle and deeper guest sleep also have different delivery/wake implications.

[StateBootGate](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/state/state_boot_gate.cpp) chooses the saved-state action in a runner pre-start hook. CPU reset and registered boot RAM replays connect to [GuestCpuReset](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/guest_cpu_reset.cpp). A cold reset can therefore restage bootstrap data rather than merely setting PC.

## Consistent snapshots require cooperation

```mermaid
sequenceDiagram
  participant Save as Save worker
  participant JIT as JitRunner
  participant Freeze as EmulationFreeze
  participant State as CPU, memory, and devices
  Save->>JIT: Pause guest execution
  Save->>Freeze: Acquire exclusive snapshot section
  Note over Freeze,State: Wait for cooperating state-mutating workers to leave shared sections
  Save->>State: Serialize consistent state
  State-->>Save: State image data
  Save->>Freeze: Release exclusive section
  Save->>JIT: Resume execution
```

[EmulationFreeze](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/state/emulation_freeze.h) coordinates workers with the save operation. Workers normally acquire a shared section before their device mutex. They must release it before sleeping or joining. Some join-sensitive worker paths use `TryWorkerSection`. Adding a worker without considering freeze participation can create inconsistent snapshots; reversing lock order can deadlock them.

[Hibernation](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/state/hibernation.cpp) serializes sections for CPU, MMU, RAM, flash, peripherals, presentation, widgets, and reset state. Mutable service state is not automatically included simply because the object is a service. Peripheral save/restore defaults can be empty; authors must explicitly serialize meaningful state or delegate to the relevant owner.

Restore first validates the header, then applies sections sequentially. It is not a fully transactional operation with rollback after arbitrary mid-restore failures. All peripheral state is restored before the post-restore pass rebuilds relationships such as interrupt levels. Compiled JIT code is invalidated and regenerated, not restored as native executable bytes. Presentation work must respect the UI thread.

## What compatibility checks establish

At this source revision the image has `CERFIMG1` magic and version 18. Validation includes ROM entry/aggregate byte information, an ordered MMIO layout signature, and the Guest Additions setting. It is not an executable hash or a strong ROM-content hash. The NAND boot path lacks the flat parser's ROM identity information and uses zero values for those fields, weakening that particular check.

Treat a matching header as the implementation's acceptance check, not proof that every changed device model is semantically compatible. For reproducible debugging, record the executable revision, bundle/ROM, external media, integration setting, and boot mode yourself.

External NAND or removable disk backing files have their own persistent contents. A saved state is not a complete archival backup of those files. The warm-load flag named `ram_only` also applies the flash section; its name should not be read as a precise inventory.

## Shutdown

The emulator first calls `OnShutdown` on ready services in reverse ownership order, then destroys objects in reverse order. This gives workers a phase in which to stop and join while peer objects still exist. Do not free shared buffers during that first phase if another worker may still read them. Service dependencies do not excuse skipping explicit worker shutdown.
