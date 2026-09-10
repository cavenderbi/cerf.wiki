# Display and Guest Additions

[Onboarding](Onboarding) · Next: [State and lifecycle](Architecture-state-and-lifecycle)

## The original display path

```mermaid
flowchart LR
  Driver["Guest graphics driver"] --> Producer["CPU or emulated GPU writes surface"]
  Producer --> Surface["Guest physical pixel memory"]
  Surface --> Scanout["Display controller descriptors and composition"]
  Scanout --> Renderer["FrameRenderer / FrameSource"]
  Renderer --> Canvas["HostCanvas and PresenterCanvas"]
  Canvas --> Window["Windows UI presentation"]
```

[FrameRenderer](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/host/frame_renderer.h) is a host rendering abstraction, and [PanelFrameRenderer](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/host/panel_frame_renderer.h) provides a panel-oriented base. [PanelScanout](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/lcd/panel_scanout.cpp) converts supported pixel formats for host presentation. The i.MX51 [IPU renderer](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_ipu_renderer.cpp) interprets display descriptors, stride, format, and background/foreground composition.

The GPU and IPU do different jobs. GPU emulation can produce correct surface bytes while scanout reads the wrong address or interprets the wrong stride. Conversely, a valid display configuration cannot repair incorrect GPU output. Inspect the guest surface before blaming host presentation.

[HostWindow](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/host/host_window.cpp) starts a UI thread and waits until it is ready. [PresenterCanvas](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/host/presenter_canvas.cpp) posts render work to that thread and presents through the Windows GDI/DIB path. Marshal UI changes through the provided UI-thread mechanism; a device worker should not manipulate windows directly.

## Input returns through a selected guest interface

[PointerRouter](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/host/pointer_router.cpp) selects among available pointer, relative mouse, and touch implementations by readiness and priority while preserving an explicit user selection. Canvas transforms convert host coordinates into guest coordinates. The path then enters the selected emulated or integration input device.

A visible pointer mismatch may be host scaling, rotation, routing, or guest calibration. Guest Additions being enabled does not mean all stock touch calibration assumptions vanish. Inspect which input implementation is actually selected.

## Optional Guest Additions

```mermaid
flowchart LR
  Inject["Boot integration prepares guest component"] --> Stub["Guest loader stub"]
  Stub --> Body["Guest Additions code running inside CE"]
  Body <-->|"Virtual MMIO and DMA protocols"| Virt["Host cerf_virt devices"]
  Virt --> Features["Integrated display, input, folders, network, and tools"]
```

For the flat-container path, [GuestAdditionsInjector](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/boot/guest_additions_injector.cpp) first ensures ROM placement, then replaces configured victim entries through XIP or IMGFS integration. Guest binaries are selected for the guest architecture. A small guest stub loads the larger body exposed by [CerfVirtGuestBody](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/peripherals/cerf_virt/cerf_virt_guest_body.cpp). Host `cerf_virt` devices and code in `ce_apps/cerf_guest` implement the two sides of the protocol.

The NAND path has separate [i.MX51 integration](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/cerf/socs/imx51/imx51_nand_guest_additions.cpp); the flat injector is not the explanation for every board. Enabling integration changes the execution/display path being tested. Record the setting when reporting compatibility or graphics results.

Guest Additions are guest CE binaries, not host DLLs. Rebuilding them uses [build_ce_app.ps1](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/tools/build_ce_app.ps1) and the CE toolchain under `third_party/wince`. A host-only change does not inherently require rebuilding guest binaries. For protocol changes, review host handlers and guest callers together, including size, address, lifetime, and error semantics.

The public baseline's GPU implementation differs substantially from the later local split GPU files. Use [GPU research](GPU-research) for experimental context and check the checked-out revision before following a modern local GPU filename.
