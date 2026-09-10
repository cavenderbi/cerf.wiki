# CERF contributor onboarding

CERF runs a Windows CE machine: guest instructions, kernel, drivers, and applications execute against emulated CPU and device hardware. Most debugging starts by finding which boundary between those pieces stopped behaving as the guest expects.

This guide is a source-based architectural review, written on 2026-09-10 against published fork commit `47b5d356a24a38ac6b0c4b87d95a845246cb0c1c`. Source links are pinned to that revision. It describes implementation, not a certification of hardware accuracy or successful boot of every supported ROM. No new runtime tests were performed for this documentation.

## Reading route

1. [Architecture overview](Architecture-overview) — ownership, subsystem boundaries, and the source map.
2. [Boot and services](Architecture-boot-and-services) — configuration, registration, and getting to the first guest instruction.
3. [CPU, JIT, and memory](Architecture-CPU-JIT-and-memory) — execution, translation, exceptions, and MMIO.
4. [Devices, I/O, and time](Architecture-devices-IO-and-time) — register handlers, interrupts, timers, networking, and disks.
5. [Display and Guest Additions](Architecture-display-and-Guest-Additions) — stock rendering, optional integration, and input.
6. [State and lifecycle](Architecture-state-and-lifecycle) — cold boot, resume, sleep, snapshot consistency, and shutdown.
7. [First contribution](Onboarding-first-contribution) — build, reproduce, investigate, and validate a change.
8. [SYNC 2 walkthrough](Architecture-SYNC-2-walkthrough) — follow one machine through these layers.

Read the overview and first-contribution page first; follow the remaining pages when your investigation crosses their boundaries. Existing [user guides](User-guides) explain usage. [SYNC 2 research](SYNC-2-research) and [GPU research](GPU-research) preserve experiment-specific evidence and open questions.

## Terminology

| Term | Meaning in this guide |
| --- | --- |
| Guest | The emulated CE machine and its software. |
| Host | Windows running CERF, including its native threads, memory, and presentation. |
| Board / BSP | Device wiring and board-specific boot or mapping conventions. |
| SoC | The chip containing the CPU and on-chip controllers. |
| VA / PA | Guest virtual / physical address. Neither is a host pointer. |
| MMIO | Physical addresses routed to device register behavior. |
| JIT block | Cached host instructions implementing a sequence of guest instructions. |
| Scanout | Reading and interpreting display surfaces to produce the visible frame. |
| Guest Additions | Optional guest-side components communicating with CERF virtual devices. |

## Keeping this guide useful

New CERF documentation belongs in this fork's wiki. Its separate Git checkout is `D:\Repositories\cerf.wiki`; keep documentation commits separate from emulator code. Use Mermaid for diagrams. Update the source baseline when behavior changes, and distinguish measured results from source inspection or proposed work.

The local checkout reviewed alongside this baseline was at `718a5b7c84d09c05dc25572fb1c25c08b1b6989c`. It contains additional GPU and vehicle work that was not publicly available at that commit when this guide was written. In particular, its split GPU implementation must not be assumed to exist in the pinned public source. Historical research pages can also describe older behavior.
