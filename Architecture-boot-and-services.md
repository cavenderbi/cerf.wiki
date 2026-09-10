# Boot and services

[Onboarding](Onboarding) · Next: [CPU, JIT, and memory](Architecture-CPU-JIT-and-memory)

## From process entry to a selected machine

`main` constructs configuration and host infrastructure, creates `CerfEmulator`, calls `Boot`, and waits for exit. `Boot` bootstraps services before starting `JitRunner`. The runner executes pre-start hooks before it begins guest execution; saved-state boot selection participates here.

```mermaid
flowchart TD
  Main["main: config and host setup"] --> Boot["CerfEmulator.Boot"]
  Boot --> Graph["Create candidates and resolve service slots"]
  Graph --> Ready["EnsureReady on selected services"]
  Ready --> Strategy["Selected board and boot strategy prepare machine"]
  Strategy --> Hooks["JitRunner pre-start hooks: state boot gate"]
  Hooks --> Run["Start guest execution worker"]
```

This is a conceptual dependency sequence, not a promise of one fixed `OnReady` ordering. Initialization follows service dependencies.

[ConfigLoader](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/config_loader.cpp) reads the executable's `cerf.json` for global preferences and device selection, allows `--device` to override selection, and falls back to `cerfos`. It then loads the selected `devices/<name>/cerf.json`, applies `cerf-user.json` overrides, and finally command-line settings. These are specific loaders, not an arbitrary recursive merge of every possible JSON key.

The selected directory and `board.id` answer different questions: the directory identifies the device bundle; the board ID selects a hardware profile. [BoardContext](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/boards/board_context.cpp) exposes the resulting board, SoC, CPU architecture, and ROM placement mode. Registration predicates use that metadata to select compatible implementations.

## The service contract

[CerfEmulator](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/cerf_emulator.h) registers concrete factories and resolves typed slots. `REGISTER_SERVICE_AS` exposes the same owned object through a base interface and concrete type. A fallback wins only when there is no normal winner. Missing required services, conflicting winners, and dependency cycles are failures, not silent configuration choices.

All candidate constructors can run before selection. Put selected-instance initialization in `OnReady`, and express dependencies through `Get<T>()`. `Get` ensures initialization before returning; `TryGet` expresses optional availability but still initializes an available service. Avoid assuming that a declaration's source order establishes the initialization order. The final readiness sweep covers selected services that were not already reached through dependencies.

Read [service.h](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/service.h) for readiness locking and cycle detection, and [cerf_emulator.cpp](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/core/cerf_emulator.cpp) for construction, selection, and shutdown.

## Two boot families

**Flat-container placement.** [RomParserService](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/boot/rom_parser_service.cpp) discovers the ROM's segments and metadata for the flat-container path. [RomPlacer](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/boot/rom_placer.cpp) copies segments into physical backing using BSP placement conventions, preserves full-flash data where applicable, invokes optional board placement, and registers boot RAM data for replay on reset. [XipPlaceBoot](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/boot/xip_place_boot.cpp) derives the cold entry physical address and initial stack. ARM Thumb entry state is handled separately from the address.

The [PageTableBuilder](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/boards/page_table_builder.h) here describes static board mapping for placement. Once the guest enables its MMU, guest CPU translation rules and guest page tables govern accesses.

**i.MX51 NAND boot.** SYNC 2 selects [Imx51NandBootloaderBoot](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_nand_bootloader_boot.cpp). It stages the initial NAND boot bytes into NFC RAM and enters the guest's first-stage bootloader. The guest bootloader performs subsequent loading. [Imx51NandStore](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_nand_store.cpp) opens persistent `nand.img`, or seeds it from a SecFlash `.sec` source. This path does not use the flat XIP parser as its boot loader.

When boot fails, establish the selected folder, board, placement mode, entry point, and boot mode before investigating application code. A resume image can bypass the startup path you intended to test.
