# SYNC 2: an end-to-end architecture walkthrough

[Onboarding](Onboarding) · Related: [SYNC 2 research](SYNC-2-research), [GPU research](GPU-research)

SYNC 2 is a useful example because one visible screen depends on CPU execution, NAND, graphics, display, touch, and automotive peripheral behavior. This walkthrough describes the source path at the guide's published baseline; it is not a new boot validation or a completeness claim for vehicle features.

```mermaid
flowchart TD
  Config["ford_sync_2 device configuration"] --> Board["FordSyncGen2 board / i.MX51 / ARM"]
  Board --> NAND["NAND backing and initial NFC RAM staging"]
  NAND --> Bootloader["Guest first-stage bootloader"]
  Bootloader --> CE["Guest CE kernel and drivers under ARM JIT"]
  CE --> GPU["Graphics commands and surface production"]
  GPU --> IPU["IPU scanout and composition"]
  IPU --> Host["Host frame and window"]
  Host --> Input["Selected pointer or touch route"]
  Input --> CE
  CE <--> Vehicle["Emulated vehicle-facing peripherals and peers"]
```

## 1. Select and stage the machine

The device folder supplies configuration, while board metadata selects FordSyncGen2, i.MX51, ARM, and the NAND placement family. The board's 800-by-480 display hint is not sufficient to describe every active surface: controller descriptors determine actual scanout layout.

[Imx51NandStore](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_nand_store.cpp) opens persistent NAND or seeds it from SecFlash input. [Imx51NandBootloaderBoot](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_nand_bootloader_boot.cpp) stages the initial 4 KB into NFC RAM and supplies the cold entry. Guest boot code then drives the controller to load the remaining system. Boot RAM replay preserves the ability to restage the bootstrap on relevant reset paths.

If boot diverges early, inspect NAND provenance and staged bytes before editing the CE application's logic. An existing `nand.img` can contain changes from an earlier session even after selecting cold boot.

## 2. Execute drivers against the SoC

The ARM engine translates guest blocks into native code. Guest virtual accesses pass through the ARM MMU. Physical RAM accesses reach backing memory; controller accesses reach peripheral handlers. The guest kernel and drivers remain active participants: a driver polling a bit, sleeping for an interrupt, or setting a descriptor is real guest code.

An asynchronous completion changes peripheral state and feeds [TZIC](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_tzic.cpp), which publishes the CPU interrupt condition. If a driver waits forever, prove which link stopped progressing rather than forcing its status read to succeed.

## 3. Turn graphics work into a frame

The public baseline includes [imx51_gpu3d.cpp](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_gpu3d.cpp). The later local checkout splits substantial work across GPU command, memory, shader, texture, draw, and related files. Those local filenames are not public-baseline source links.

Regardless of organization, surface production is upstream of the [IPU renderer](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_ipu_renderer.cpp). IPU descriptor interpretation, stride, pixel format, and foreground/background composition determine what reaches the host frame. Host presentation is downstream again.

For a missing icon or wrong color, capture the relevant guest surface and display configuration at the same point. If surface bytes are already wrong, investigate the producer. If they are right, follow scanout and composition. If the composed frame is right, inspect host presentation. Record whether Guest Additions supplied an alternative path.

## 4. Follow input and vehicle behavior separately

Host pointer coordinates pass through canvas transforms and the selected input provider before becoming guest-visible behavior. A working screen does not prove touch routing or calibration is correct.

Vehicle-facing peers and signals provide other inputs expected by the automotive software. Use the [SYNC 2 research index](SYNC-2-research) to locate ILP/VMCU, navigation, media, and instrument-cluster investigations. These pages include historical hypotheses and physical-probe results; check dates, evidence, and revision before turning a result into a general behavioral assumption. The guide's local review revision includes later vehicle changes that are outside its pinned public baseline.

## 5. Reproduce across sessions

Keep the code revision, device configuration, original ROM/SecFlash identity, current NAND/media copies, boot mode, and integration setting together. Full resume restores serialized machine state but does not recreate an earlier external NAND file. A visually identical initial screen does not prove that all underlying state is identical.

The architectural lesson is practical: select one observed request and follow it through guest code, translation, the owning device, its asynchronous effects, and the guest's response. This route provides a bounded investigation even when the final symptom appears in a large CE application.
