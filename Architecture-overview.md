# Architecture overview

[Onboarding](Onboarding) · Next: [Boot and services](Architecture-boot-and-services)

CERF supplies the machine underneath CE. A normal guest API call still runs through guest libraries and the guest kernel. The emulator executes the resulting CPU instructions and implements the hardware accesses they produce. Optional Guest Additions introduce explicit integration points; they are a separate path from the original device drivers.

```mermaid
flowchart TB
  Apps["Guest CE applications"] --> OS["Guest libraries, kernel, and ROM drivers"]
  OS --> CPU["GuestEngine: ARM or MIPS JIT"]
  CPU --> MMU["Guest MMU and address translation"]
  MMU --> RAM["Physical RAM and ROM backing"]
  MMU --> MMIO["PeripheralDispatcher"]
  MMIO --> Devices["SoC and board peripherals"]
  Devices --> IRQ["Interrupt controller and CPU interrupt channel"]
  IRQ --> CPU
  Devices --> Host["Host display, input, disk, and network services"]
```

## Ownership and threading

`CerfEmulator` owns a selected graph of services for one emulator instance. Registration factories are static, but the selected service objects and their state belong to that emulator. This does not imply that all process infrastructure, such as logging, is instance-isolated. Start with [cerf_emulator.cpp](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/cerf_emulator.cpp) and [service.h](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/service.h).

The main thread boots the instance and waits for exit. `JitRunner` runs guest execution on its worker. `HostWindow` owns a UI thread. Timer, network, and some peripheral work run on additional host workers. Device state is therefore not inherently protected by the fact that guest instructions execute on one thread. Snapshot freezing, device locks, and shutdown order are part of the architecture.

## Where a change belongs

| Directory | Responsibility | Typical change |
| --- | --- | --- |
| `cerf/core` | Services, configuration, shared memory/time infrastructure | Configuration plumbing or service lifecycle |
| `cerf/cpu` | CPU-core-specific architectural strategies | Core-specific ISA behavior |
| `cerf/jit` | Guest execution and native code generation | Translation, dispatch, or cache invalidation |
| `cerf/socs` | On-chip controllers and SoC strategies | A real controller's register behavior |
| `cerf/boards` | BSP mapping, board selection, wiring | A board's boot convention or connections |
| `cerf/peripherals` | Shared or off-chip device models | External touch, flash, or virtual integration device |
| `cerf/boot` | ROM parsing, placement, and boot strategies | A container or startup path |
| `cerf/host`, `cerf/lcd` | Host UI and display interfaces | Presentation, scanout, input routing |
| `cerf/state` | Saved machine state and consistency | Serialization and restore ordering |
| `cerf/net` | Host network backend abstraction | Packet transport |
| `ce_apps` | Code built for and executed inside CE | Guest Additions or a diagnostic application |
| `launcher` | Separate launcher application | Bundle management and launching |

Choose the narrowest actual hardware owner. A chip behavior shared by boards belongs to the SoC, while board wiring belongs to the board. Selecting a different device folder is not a substitute for implementing the correct silicon profile.

## Three distinctions that prevent wrong fixes

**Address spaces:** guest VA translation, guest PA backing, and host pointers are distinct. The static BSP placement map helps put ROM bytes into memory; it does not replace the guest's running MMU.

**State versus derived work:** RAM, CPU state, and device registers can affect future guest behavior. Compiled JIT code is derived and rebuilt after restore. External disk images have an independent persistence lifecycle.

**Producing versus presenting pixels:** the GPU may write a surface, a display controller selects and interprets it, and the host presents the result. A visible artifact can originate at any of these boundaries.

For a concrete starting path, read [main.cpp](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/main.cpp), [cerf_emulator.cpp](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/cerf_emulator.cpp), [jit_runner.cpp](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/jit/jit_runner.cpp), and [guest_engine.h](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/jit/guest_engine.h), then follow the subsystem matching your symptom.
