> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_research_20260905/report.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# CERF graphics emulation research

Research date: 2026-09-05. Source baseline: `86fd5741f180702d975f15ab8ae9cb9d4581b08e` in `D:\Repositories\cerf`.

**Conclusion:** CERF has a substantial but selective software implementation of the i.MX51 2D/vector engine, a very narrow approximation of the 3D engine, and a simplified IPU presentation path. The navigation halt most likely exposes a missing, legitimate PM4 memory-write command. Supporting that command alone will not establish correct navigation graphics. Command framing, memory side effects, context state, shaders, GMEM operations, and presentation need independently testable contracts.

This report distinguishes **documented** hardware facts, **code-derived** behavior, **observed** log/image evidence, and **hypotheses**. Confidence labels describe the evidence, not statistical probabilities. A source comment is evidence of its author's reasoning, not independent hardware verification.

No emulator code, images, provisioning, registry values, USB descriptors, guest events, or NavPlugin behavior were changed. No build or guest run was performed. Research outputs are uncommitted under `tmp/gpu_research_20260905`; downloaded public references are under `references/gpu_research_20260905`. The pre-existing untracked `.claude/settings.local.json` was preserved. The supplied logs are historical observations, not fresh reproductions. The executable hash recorded with those logs is `9D6B11020A7BF7B3AF794FA19E3FBB97F722F3E30FBC7C5BBD036D6C32749A45`; the logs do not themselves prove a source-commit match to today's checkout.

## 1. Hardware identity and evidence hierarchy

**Documented, high confidence:** i.MX51 GPU3D is AMD Z430, also called ATI Yamato DX. The reference manual describes a unified vertex/pixel shader architecture, packet-based DMA command processing, and 128 KB internal GMEM for binned rendering. It is not a Vivante GC-series command processor. GPU2D is a separate bitmap/vector accelerator; Freescale's Linux manual identifies it as AMD Z160. The display scanout/composition block is IPUv3EX, separate from both engines. See [MCIMX51RM, chapter 38, pp. 38-1–38-2](https://www.nxp.com/docs/en/reference-manual/MCIMX51RM.pdf#page=1069), [chapter 37, p. 37-1](https://www.nxp.com/docs/en/reference-manual/MCIMX51RM.pdf#page=1063), and [Freescale i.MX51 Linux reference manual, chapter 15](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/107424/1/mx51_linux.pdf).

The local Rev. 1 hardware manual was inspected as rendered pages, including its interrupt table, GPU memory map, and DP composition fields. It specifies GC register/instruction space at `0x30000000` and GMEM space at `0x20000000` (Table 38-4). Its printed GMEM endpoint needs care: use the stated capacity rather than silently treating the table's endpoint as an inclusive byte limit. GPU3D is not just a framebuffer device.

**Documented/source-derived, high confidence:** the relevant command family is legacy Yamato/A2xx PM4. This is supported by the actual i.MX driver tree, not just related-chip naming:

- NXP's archived `linux-imx`, revision `a1638da9d9fda588979360b33390cf612a256829`, contains `drivers/mxc/amd-gpu`. Its [gsl_pm4types.h](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/api/gsl_pm4types.h#L67) defines `PM4_MEM_WRITE`, packet-building macros, count fields, and predication.
- Its [Yamato packet definitions](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_ipt.h#L65) independently identify the memory-write packet header.
- [Mesa's A2xx packet description](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/registers/adreno/adreno_pm4.xml#1433) specifies a 32-bit address followed by data words for this generation. Later generations use a different address width.

Do not label this silicon A205, A220, or Xbox 360 Xenos without an additional identification chain. A2xx sources are useful for matching specific fields and behaviors; chip revisions remain significant. NXP's `include/reg/yamato.h` itself selects between register-header variants. Neither current zero-valued CERF chip IDs nor the fact that a packet resembles another AMD product establishes the exact revision.

## 2. Source-linked map of current CERF graphics

```mermaid
flowchart TD
    A[Guest CPU and original graphics drivers] --> B[ARM MMU and routed MMIO]
    B --> C[PeripheralDispatcher]
    C --> D[Imx51Gpu3d: ring kick]
    D --> E[ScanRing -> ScanIb -> packet handlers]
    E --> F[Register/constants map and restricted CPU blit]
    C --> G[Imx51Gpu2d: command-window funnel]
    G --> H[VGV3 walker and VGV2 geometry]
    H --> I[2D fill/copy, vector rasterizer, paint and blend]
    F --> J[EmulatedMemory physical RAM]
    I --> J
    C --> K[IPU registers, CPMEM and SRM]
    J --> L[Imx51IpuRenderer: BG and FG composition]
    K --> L
    L --> M[PanelFrameRenderer -> PresentedFrameRenderer]
    M --> N[CanvasPresenter: host BGRA DIB and GDI]
```

This is a CPU-rendered graphics path. There is no host shader backend in `Imx51Gpu3d`.

| Stage | Current implementation and boundary | Source |
|---|---|---|
| Guest MMIO | ARM I/O stores consume the pending physical address, check alignment, and dispatch by access width. The crash stack follows this path. CPU VA translation is separate from GPU memory addressing. | [arm_routed_access.cpp:52](https://github.com/cavenderbi/cerf/blob/main/cerf/jit/arm/arm_routed_access.cpp#L52), [peripheral_dispatcher.cpp:28](https://github.com/cavenderbi/cerf/blob/main/cerf/peripherals/peripheral_dispatcher.cpp#L28) |
| Board memory | Ford's OAT maps CPU virtual bands onto physical DRAM. An additional physical DRAM tail backs the graphics reservation beyond the cached OAT span. | [ford_sync2_page_table_builder.cpp:27](https://github.com/cavenderbi/cerf/blob/main/cerf/boards/ford_sync2/ford_sync2_page_table_builder.cpp#L27), `BackedMemoryRegions()` |
| GPU3D MMIO | GC aperture registers control ring base, write pointer, and read-pointer writeback. Many reset, MMU, interrupt, shader, and microcode writes are accepted without effects. Status is always idle; interrupt summary and chip identification reads return zero. | [imx51_gpu3d.cpp:34](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu3d.cpp#L34), [register constants](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu3d_regs.h) |
| GPU3D submission | Writing WPTR immediately scans the ring and linked IB on the guest thread, then updates internal pointers and guest RPTR memory. Ring and IB decoders have different supported opcode sets. | [HandleRbWptr / ScanRing:341](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu3d.cpp#L341), [ScanIb:154](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu3d.cpp#L154) |
| GPU3D state/effects | IB TYPE0 and SET_CONSTANT update a sparse register map. REG_TO_MEM and selected EVENT_WRITE forms write guest RAM. There is no shader instruction store or general drawing pipeline. | [StoreType0 / StoreSetConstant:127](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu3d.cpp#L127), [memory side effects:200](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu3d.cpp#L200) |
| GPU3D rendering | DRAW_INDX recognizes a four-vertex auto-indexed, full-surface, 1:1 opaque copy. Source selection uses a texture-base match to COHER_BASE_PM4. Rendering is row copying or 8888-to-565 conversion. | [HandleDrawIndx:237](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu3d.cpp#L237) |
| GPU2D submission | Two-write command-window latches feed separate MH and graphics register spaces. VGV3 CONTROL walks a persistent command cursor using a mark budget and CONTINUE/JUMP/CALL/ABORT behavior. This is not PM4. | [imx51_gpu2d.cpp:142](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu2d.cpp#L142), [command engine](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu2d_command_engine.cpp), `ProcessVgv3Stream`, `ExecPacket` |
| GPU2D rendering | Direct fills/copies, vector paths, quadratic flattening, fill coverage, strokes, a limited programmable blender, image paint, and a GRADW evaluator all write RAM in software. | [direct2d](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu2d_direct2d.cpp), [vg_fill](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu2d_vg_fill.cpp), [rasterizer](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu2d_rasterizer.cpp), [stroker](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu2d_stroker.cpp), [image_paint](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu2d_image_paint.cpp), [gradw_sampler](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu2d_gradw_sampler.cpp) |
| GPU2D completion | A completed submission increments a saturating active count, sets G2D IRQ status, and conditionally asserts IRQ84. Status is W1C; active count is read-clear. | [CompleteSubmit:181](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_gpu2d.cpp#L181) |
| GPU memory access | TryTranslate maps a physical address to a host region, allocating backing if necessary; TryTranslateWrite rejects read-only mappings. These APIs validate an address, not a complete transfer span. | [emulated_memory.cpp:118](https://github.com/cavenderbi/cerf/blob/main/cerf/cpu/emulated_memory.cpp#L118) |
| IPU model | Broad control-register storage plus immediate memory-reset-bit clearing and a display-enable notification. CPMEM decodes EBA0/EBA1, dimensions, stride, format and alpha mode; internal windows serialize their arrays. SRM exposes DP composition fields directly. | [imx51_ipu.cpp](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_ipu.cpp), [CPMEM:22](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_ipu_cpmem.cpp#L22), [SRM](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_ipu_srm.h), [internal memory](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_ipu_internal_mem.h) |
| Scanout | Selects the first valid descriptor from channels 23/28/27/24; BG supports RGB565. FG uses channel27 EBA1, origin zero and matching dimensions, packed 8888. Supports one local-alpha mode and opaque global-alpha mode. | [imx51_ipu_renderer.cpp:82](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx51/imx51_ipu_renderer.cpp#L82), `ActiveDisplay`, `FgActive`, `CompositeFgOverBg` |
| Host presentation | The common renderer prefers Guest Additions when it has a frame, otherwise panel rendering. CanvasPresenter converts this frame source into a host DIB, scales/presents it and can capture the guest surface. | [presented_frame_renderer.cpp:37](https://github.com/cavenderbi/cerf/blob/main/cerf/host/presented_frame_renderer.cpp#L37), [canvas_presenter.cpp:174](https://github.com/cavenderbi/cerf/blob/main/cerf/host/canvas_presenter.cpp#L174), `CaptureSurface` |

### Implemented behavior versus approximations

**GPU3D:** TYPE0 register storage and SET_CONSTANT banks are implemented in IBs, but ring TYPE0 packets are skipped altogether. TYPE2 is consumed; TYPE1 halts. Nested IB dispatch inside an IB is unsupported. Predication and reserved header fields are not checked. NOP, WAIT_FOR_IDLE and INVALIDATE_STATE are inert. LOAD_CONSTANT_CONTEXT, IM_LOAD, IM_LOAD_IMMEDIATE, IM_STORE and SET_SHADER_BASES are accepted without their hardware effects. REG_RMW validates one scratch-register target but does not perform the arithmetic. These are observable omissions once context restoration or real shader drawing matters.

The copy approximation accepts linear 8888/565 textures with selected channel swizzles and point filtering. It rejects tiling, general filtering, alpha-force into 8888, 565-to-8888 expansion, enabled blending, partial masks, viewport transforms, nonmatching geometry and clipping. It does not validate shader identity, actual vertex fetches, all depth/stencil state, or all render-target modes before replacing a draw with a copy. Therefore its guards do not establish equivalence for arbitrary shaders that happen to have the same checked state. The COHER_BASE texture match is also a workload-derived selection rule, not shader resource binding.

**GPU2D:** its scope is materially broader. The current GRADW sampler supports DOT and SQRTMUL operations, nearest/bilinear sampling, and clamp/repeat in the VG-fill path. Image-paint remains gated to particular programs and a narrower texture configuration. Unsupported modes include numerous blend operands/operations, higher-pass combinations, gradient strokes, tiled/swapped/sRGB destinations and other formats. Some command-engine comments still describe radial gradients and later GRADW slots as inert although newer consumers read those slots. Audit behavior from the full producer-consumer chain; do not infer capability from those stale comments.

Coverage and curve/stroke tessellation are software approximations. Quadratic flattening is capped; round strokes use a fixed faceting strategy. Their visual precision needs real-device comparison, especially small glyphs and thin strokes. Fatal gates make many unsupported modes visible, but they do not prove supported-looking operations are pixel-correct.

**IPU:** descriptor storage and frame composition exist, but the model does not implement a general IDMAC ready/current-buffer state machine, timed EOF events, or full shadow-register activation. The renderer chooses descriptors by validity rather than the channel-enable/current-buffer state. FG stride is `fw * 4` rather than decoded `sl`; EBA1 is unconditional. It reads RAM directly on the host presentation thread. No synchronization with guest drawing is visible in these GPU/renderer paths, so torn frames and C++ concurrent-access issues deserve a separate audit. No evidence here establishes that they caused the navigation halt.

## 3. Navigation halt: findings and competing explanations

### What the supplied evidence proves

| Run | Halt time from log start | Evidence |
|---|---:|---|
| runtime | 99.925348 s | runtime.log:6219 (local artifact: `D:/Repositories/cerf/tmp/media_consistency_validation/runtime.log:6219`) |
| GUI cold | 101.677923 s | gui_cold.log:6025 (local artifact: `D:/Repositories/cerf/tmp/media_consistency_validation/gui_cold.log:6025`) |
| GUI resume | 54.827631 s | gui_resume.log:1405 (local artifact: `D:/Repositories/cerf/tmp/media_consistency_validation/gui_resume.log:1405`) |

All three reject `0xC0173D00` at `0x9227E000`, reporting PC `0xC101B9C8` and LR `0xC101664C`. These are host elapsed timestamps; they are not identical guest-time checkpoints. The supplied 96-second observation was not independently located in these three logs. The crash stack:392 (local artifact: `D:/Repositories/cerf/tmp/media_consistency_validation/gui_resume.crash.log:392`) shows `ScanIb -> ScanRing -> WriteWord`, reached from ARM routed MMIO. This is CERF's deliberate unsupported-operation exit, not evidence of an ARM exception or a native memory fault.

Tool-decoding the reported word gives:

| Field | Result |
|---|---|
| Packet type | 3 |
| Opcode | `0x3D`, MEM_WRITE |
| Encoded count plus one | 24 payload DWORDs |
| Predicate bit | 0 |
| Expected payload layout | One destination address, then 23 data DWORDs |
| Packet size including header | 25 DWORDs / 100 bytes |
| Next command address, if this is a valid boundary | `0x9227E064` |
| Destination bytes written under that interpretation | 92 bytes |

The packet header identification is **high confidence**. The payload interpretation follows the A2xx-specific Mesa domain and its [fd2_emit_tile_mem2gmem example](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_gmem.c#286), which emits an address and six data words in a seven-word MEM_WRITE payload. That example demonstrates real resource-memory writes, not merely a completion marker.

Fresh read-only disassembly of the existing extracted `libgsl.dll` confirms that its preferred image base is `0xC1010000`; the function at reported PC loads a mapped register base and stores the supplied value at register-index times four. The LR is the return site after an indirect callback in `kgsl_device_regwrite`. The actual store instruction is `0xC101B9D0`; the reported PC is the function entry, so do not treat it as an instruction-exact fault address without checking JIT PC attribution. Disassembly and binary hash (local artifact: `D:/Repositories/cerf/tmp/gpu_research_20260905/guest_register_write_disassembly.txt`). This establishes callback semantics in that extracted binary; an explicit binary-to-run fingerprint comparison remains necessary for definitive runtime symbolization.

### Ranked explanations

| Explanation | Confidence and evidence | Evidence needed to settle it |
|---|---|---|
| Legitimate MEM_WRITE missing from CERF | **Leading; medium-high confidence for this incident.** Header is a documented command, missing from both CERF dispatch tables; identical word/address across cold and resume argues for a stable workload boundary. | Capture containing IB base/size, ring link, preceding packet chain, all 24 payload words, next header, destination mapping and guest emitter. A successful boundary walk and plausible producer/destination would raise this to high. |
| Earlier packet length or ring framing error lands on data | **Plausible; not demonstrated.** ScanIb never checks that a payload fits its declared IB; handlers read fixed fields without validating their packet-specific counts. Ring geometry is not enforced from RB_CNTL. | Independently decode from the submitted IB's beginning, including every packet endpoint. Check original producer size units. Verify the failure address is a header, not shader/vertex data. |
| GPU address translated/interpreted incorrectly | **Lower likelihood for this header, consequential architecture risk.** Cold logs explicitly report `GSL_MMU_TRANSLATION_ENABLED FALSE`; `0x9227E000` is within backed physical CSD0. Current code always treats GPU addresses as physical. | Capture actual MH_MMU_CONFIG writes through failure, ring/IB GPU addresses and translated bytes. Compare with producer CPU VA mapping. Do not pass the GPU address through Ford's CPU OAT merely because its numeric value resembles a VA. |
| Stale or prematurely consumed command memory | **Plausible but weaker than missing opcode.** Synchronous execution avoids a guest CPU/GPU worker race, but omitted context writes can leave stale data. Future predecode/caching could make this worse. | Record command-memory writes and reads in execution order, hashes at submission and fetch, and the last writer of the offending region. Include REG_TO_MEM, MEM_WRITE, IM_STORE and context fixups. |
| Save-state corruption | **Low as the sole cause:** cold boots fail identically. **Real independent risk:** validation does not guarantee build identity, and modeled state is incomplete. | Same-executable cold/resume trace comparison, verified snapshot hash/provenance, semantic GPU state diff and checkpoint replay. |
| Provisioning/NavPlugin failure | **No positive GPU evidence.** Passed native checks are accepted as task context. Reaching GPU submission establishes a distinct failure boundary. | No provisioning changes are warranted. Only revisit upstream asset production if pixel/resource traces show graphics inputs were never generated. |

The destination and 23 data values are absent from the supplied logs. It is therefore not established whether this packet updates vertices, constants, command memory, a synchronization location, or another resource. An empty literal search in a few extracted DLLs does not locate its producer: the header may be assembled dynamically or emitted by another module. The producer remains unresolved.

**Do not skip it.** A MEM_WRITE omission can alter later commands, resource data or synchronization. Returning success would erase the diagnostic boundary and may make later rendering failures much harder to explain.

### Framing and visibility constraints that matter

NXP's [kgsl_ringbuffer_waitspace](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_ringbuffer.c#L367) emits a NOP header covering the remaining ring tail, submits after advancing WPTR by the header, then resets its software WPTR. A naive rule that every ring packet's declared payload must lie before the submitted WPTR would reject this documented sequence. IB payload bounds and ring-tail NOP semantics need distinct rules.

NXP's [shader context fixup](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L1220) uses REG_RMW and REG_TO_MEM to modify later command operands and deliberately separates the fixup command buffer. This directly contradicts treating command memory as immutable for an entire submission. It also makes CERF's ignored scratch RMW a real semantic omission, even when current drawing does not consume the resulting shader bases.

## 4. Missing icons and rendering completeness

The inspected early frame (local artifact: `D:/Repositories/cerf/tmp/media_consistency_validation/first_runtime_frame.png`) contains Phone/Add Phone, Entertainment and Climate labels, dark unlabeled button interiors, mostly empty quadrants and absent bottom-center controls. It says “Insert Nav SD Card”; it is not the later “Navigation” screen reported by the user. No physical-unit reference frame or separate late resumed screenshot was available in the named evidence directory. Thus there is visual evidence of incompleteness, but not a pixel-level correctness oracle.

Investigate these independently of MEM_WRITE:

1. **Source production:** Were the icon bitmaps/path commands produced? Observe resource-memory writes and 2D submission, using the existing GSL memory-write call as a possible trace point only after fingerprinting the module. If the icon is absent from every input surface, IPU changes cannot recover it. Asset-loading or guest software issues remain possible without authorizing changes to them.
2. **2D/vector execution:** If source pixels exist but the composited destination loses them, inspect image-paint alpha, blend passes, clip rectangles, path coverage, tile origins, gradients and format conversions. The narrow image-paint program gates and approximate coverage are candidates, not proven causes.
3. **3D copy:** Compare source and destination around each C2D operation. Check real shader/fetch binding rather than COHER_BASE matching alone; record alpha and 8888-to-565 loss. A successful checked-state match is insufficient evidence of shader equivalence.
4. **IPU presentation:** Dump BG and both FG buffers with decoded stride, plus alpha as grayscale. Compare each against the final DIB. If an icon exists in EBA0 while CERF reads EBA1, or disappears only when decoded stride differs from width, the failure is localized. Check current-buffer, channel enable, DP shadow-update and foreground-position state.
5. **Host presentation:** Compare the native 800×480 capture before scaling to the displayed image. Guest Additions selection, content latching and host scaling should not be confused with guest rendering. Keep the validation configuration on its existing native panel path.

Local and global alpha must be treated separately. [RM Table 42-116](https://www.nxp.com/docs/en/reference-manual/MCIMX51RM.pdf#page=1348) defines GWAM/GWSEL/FG_EN. Table 42-117 describes global-alpha endpoints and quantization; it is not a derivation of CERF's local-alpha equation. Determine the local-alpha convention, rounding and premultiplication using the exact IPU description, guest programming and controlled pixel cases. Do not reverse all alpha values based on the global-alpha endpoint description.

## 5. Shared infrastructure and other CERF devices

CERF already has useful seams. Keep hardware command vocabularies separate and share the parts whose semantics actually match.

| Existing device/path | Reusable lesson |
|---|---|
| [S3C2410 LCD renderer](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/s3c2410/s3c2410_lcd_renderer.cpp), SA11xx LCD renderer (local artifact: `D:/Repositories/cerf/cerf/socs/sa11xx/sa11xx_lcd_renderer.cpp`) | Device-specific palette/scanout decoding feeds the shared PanelFrameRenderer. Pixel expansion is duplicated; share mathematically identical helpers while retaining hardware-specific format and palette interpretation. |
| [PXA27x scan tick](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/pxa27x/pxa27x_lcd_scan_tick.cpp), [i.MX31 IPU](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/imx31/imx31_ipu.cpp), `OnHostTick` | Display-state advancement and IRQ generation have an existing LcdScanTick seam. i.MX51 lacks an equivalent implemented scan progression. Reuse the interface, not another SoC's interrupt/register behavior. Ultimately guest-visible timing should be deterministic rather than tied to host refresh rate. |
| [MediaQGe](https://github.com/cavenderbi/cerf/blob/main/cerf/peripherals/mediaq_ge/mediaq_ge.cpp), [MQ200 specialization](https://github.com/cavenderbi/cerf/blob/main/cerf/peripherals/mediaq_mq200/mediaq_mq200_ge.cpp) | A shared family engine handles FIFO/pending command state and serialization while variants specify layouts/operations. Useful precedent for separating state ownership from packet and raster logic. |
| [SED1356 BitBLT](https://github.com/cavenderbi/cerf/blob/main/cerf/peripherals/epson_sed1356/sed1356_bitblt.cpp) | Explicit latched operations, CPU-source transfers, direction, transparency and wrapped VRAM access show why a generic memcpy is not every blit. |
| [ATI Rage XL](https://github.com/cavenderbi/cerf/blob/main/cerf/peripherals/ati_ragexl/ati_ragexl.cpp#L291) | PCI/VRAM/scanout separated from a bounded software 2D engine; ROPs and overlap direction are explicit. This is not a reusable Z430 decoder despite the ATI lineage. |
| [OMAP3530 DSS](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/omap3530/omap3530_dss_renderer.cpp), [SGX block](https://github.com/cavenderbi/cerf/blob/main/cerf/socs/omap3530/omap3530_sgx.cpp) | DSS has a framebuffer path, but SGX derives from a stub block and has no shader pipeline here. There is no existing general 3D backend to adopt from this device. |

Recommended shared components, in order:

- **Checked physical-memory transfer API:** explicit length, overflow checks, region permissions, page/region crossings, endian loads/stores and write notification. A GPU address-space adapter should translate GPU addresses before calling it. CPU virtual addresses must remain a distinct type/concept.
- **Capture/replay and diagnostics:** submission IDs, ring/IB provenance, immutable copies of bytes actually fetched, memory side effects, state deltas and failure reason. Share the container and validation tools, not the Z160 and Z430 decoders.
- **Surface access and pixel helpers:** explicit byte stride, format/swizzle, alpha convention, linear/tiled address function and overlap policy. Keep distinct hardware format IDs mapped into this representation; do not globally equate an enum value across GPU2D, GPU3D and IPU.
- **Frame publication:** a consistent snapshot of selected planes and descriptors, plus native-size capture. Do not expose changing guest buffers to an unsynchronized host renderer. Define this boundary before adding worker threads or accelerated rendering.
- **Z430-specific services:** command processor, register/context state, shader store/decoder, draw execution, GMEM/resource handling and completion. Fit CERF service registration/state ownership rather than growing the single peripheral into a monolith. Do not introduce a universal GPU class before a second implementation needs it.

## 6. Prioritized roadmap

| Priority | Work and rationale | Completion evidence |
|---|---|---|
| P0: trustworthy execution evidence | Add optional behavior-neutral capture; establish packet boundaries, source revision, actual MMU settings and resource ownership. Separate unsupported, malformed and unmapped failures. | Replayable failing submission with preceding packets, full payload, dependency memory and host frame/plane captures. |
| P1: command and memory correctness | Factor one PM4 decoder used with ring/IB-specific policies; enforce checked counts, arithmetic and memory spans; implement verified MEM_WRITE semantics. Correct supported register side effects, context RMW/writeback and completion order. Handle ring geometry/wrap deliberately. | Offline packet tests, exact write sets, no reads outside legal packet spans, no premature RPTR/timestamp advancement, cold/resume equivalence. |
| P1: presentation correctness in a separate workstream | Model IPU active buffer selection, descriptor stride, shadow activation, channel enable, EOF/status/IRQ behavior for observed modes. Localize icons via plane captures. | Native-size plane-to-DIB comparisons and buffer-flip/stride/alpha fixtures; icons are only claimed fixed when their source-to-display path is demonstrated. |
| P2: context and rendering completeness | Implement shader instruction memory, IM load/store and context restore; decode actual A2xx shader instructions and vertex/index/texture fetches. Support observed primitive assembly, viewport/scissor, depth/stencil, masks and blend state. | A textured primitive reference workload plus complete context-switch round trips; each first unsupported state is captured rather than ignored. |
| P2: GMEM and resources | Establish direct/system-memory versus GMEM rendering from RB_MODECONTROL and captured streams. Model GMEM color/depth state, bin offsets and resolves. Add formats, texture tiling, filtering, mip levels and compressed formats in observed-use order. | Checkerboards and address-pattern surfaces across tile edges; offscreen render/readback and resolve comparisons; preservation of aliasing. |
| P3: broader compatibility | Extend Z160 blend/paint/curve coverage and Z430 instructions/state based on real workloads. Validate enabled GPU MMU and faults when an actual driver configuration requires them. | Capability matrix tied to fixtures and native applications, with unsupported paths explicit. |
| P4: performance after equivalence | Profile CP parsing, raster coverage, texture fetch, copies and presentation separately. Cache decoded shaders/state, track dirty pages/rectangles and introduce host acceleration where justified. | Identical command effects and agreed image tolerances against the reference path, measured latency/memory use and no new restore divergence. |

**Ordering within P2 is evidence-driven:** the logs already prove command submission and the current code proves a shader gap; they do not prove the navigation workload uses compressed textures, MSAA, every blend mode or every tile layout. Capture format/state/shader inventories before spending effort on those features. Never implement a format solely because a sibling chip supports it.

A software reference executor is the recommended correctness anchor. Start with explicit state and instruction semantics; later translate validated shader IR to a host API if profiling warrants it. Shader cache keys must include code bytes and relevant decode/constant assumptions. Resource caches need GPU and CPU write invalidation, alias handling and restore invalidation. Host GPU completion must precede guest-visible fences and CPU readback.

Useful primary implementations to study:

- **NXP AMD driver:** [gsl_drawctxt.c](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c) for context and GMEM save/restore; [gsl_mmu.c](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_mmu.c) for MH address-space programming; [gsl_ringbuffer.c](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_ringbuffer.c) for submission and timestamp order. These are hardware-programming references, not code to transplant.
- **Mesa Freedreno:** [a2xx.xml](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/registers/adreno/a2xx.xml), especially RB_COLOR_INFO, RB_MODECONTROL, RB_COPY_* and texture constants; [fd2_gmem.c](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_gmem.c), especially `emit_gmem2mem_surf` and `emit_mem2gmem_surf`; [IR2 disassembler](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/ir2/disasm-a2xx.c), especially `disasm_a2xx`, CF, ALU and fetch decoding. It is a driver/compiler reference, not an emulator.
- **Xenia:** [command_processor.cc](https://github.com/xenia-project/xenia/blob/master/src/xenia/gpu/command_processor.cc#L1092), especially `ExecutePacketType3_MEM_WRITE`, packet readers, tracing and shader-load boundaries. It is an established emulator example of separating command execution from rendering. Its Xenos handler performs address-low-bit endian processing; that is specifically a warning against importing its behavior into Z430 without vendor/guest evidence. Similar opcode numbers do not make the two chips interchangeable.

## 7. Bounded experiments and validation strategy

These experiments are proposed work, not results claimed by this report. No temporary runtime probe was installed.

**E1 — Establish the actual failure packet.** In an isolated instrumented build, record a bounded rolling history of 256 command headers plus complete bytes for the containing IB at the failure. Include ring base/control/RPTR/WPTR, submitted IB address/size, command offset, MMU configuration, decoded type/opcode/count and translation results. Capture the destination span only after reading its address safely. Preserve the current fatal. Avoid decoding ahead as part of execution. First run the resumed case to a 65-second cap, then cold to 110 seconds, using the required runner, full logs and disposable copies. Stop at the first captured failure; do not repeatedly extend timeouts. These caps derive from the observed failure times, not from a promise of guest progress.

**E2 — Independent framing validation.** Replay captured command bytes with a small read-only decoder and compare every boundary to the live decoder. Check normal TYPE0/2/3, repeated-register TYPE0, malformed/truncated payloads, unsupported TYPE1, reserved/predicate fields, address overflow, IB bounds, nested-IB diagnostics and ring-tail NOP wrap. Include a preceding packet deliberately one word short to prove detection of the failure class. Do not scan for plausible headers and “resynchronize”; that masks the cause.

**E3 — Memory side effects and self-modification.** With MEM_WRITE semantics grounded, test address plus one/many data words, maximum legal length, page/region boundaries, rejected read-only/unbacked spans, and sequential observation by REG_TO_MEM/WAIT/EVENT operations. Replay a context fixup that writes the operand of a later IB. Verify exact changed bytes and unchanged guard bytes. Explicitly decide aligned-address/endian flag semantics from the i.MX variant before accepting such flags. Decoder caches must observe writes when the hardware would refetch commands.

**E4 — Locate missing icons.** Capture four stages at the same logical frame: input icon/paint texture, destination after GPU2D, destination after GPU3D copy, and IPU BG/FG0/FG1 plus final DIB. Limit tracing to surfaces intersecting the icon regions and a bounded set of frames. Store alpha separately. The first stage where expected pixels disappear chooses the investigation; no icon “fix” should precede this localization.

**E5 — Presentation fixtures.** Use off-guest replay fixtures for RGB565/8888 channel ramps; transparent/opaque/partial alpha; padded stride; distinct EBA0/EBA1 checkerboards; foreground position; enabled/disabled channels; and shadow updates. Compare native-size outputs, with exact equality for copies/packing and specified tolerances only for documented rounding/coverage. Do not conflate DP local/global alpha or Z160 premultiplication with texture byte order.

**E6 — Real drawing and context fixtures.** Capture native shell/home, settings transitions, small text/icons, existing C2D full-surface copies and native navigation entry. Add a controlled textured triangle/quad workload only in a separate test image when authorized for implementation validation. Test color masks, alpha blending, scissor, index fetch and context switches independently. For GMEM use tile-boundary patterns and offscreen render-to-texture/readback. Keep unsupported draw cases fatal and collect their full state.

**E7 — Save/restore equivalence.** Use the same executable for snapshot creation and resume. Compare continuous execution against snapshots after resource upload, between submissions, during a partially filled GPU2D command-window latch, with retained vector geometry, and with pending completion/IRQ state. Compare semantic registers, instruction store, GMEM, RAM side effects, current-buffer selection and frame sequence. Do not use unordered-map byte order as the equivalence oracle.

**Validation corpus and evidence:** preserve the exact executable, ROM/module hashes, input-image manifest, snapshot, command trace and event/script sequence per run. Use runtime_inputs.json (local artifact: `D:/Repositories/cerf/tmp/media_consistency_validation/runtime_inputs.json`) as the existing baseline manifest, not proof of current image contents. Hash originals before/after any future run; run only cloned writable media and separate state paths. Preserve SD identity and configuration. Do not touch navigation provisioning or upstream result values to create a desired screenshot.

For representative native workloads, store an 800×480 unscaled PNG, selected plane images, frame/submission number and the relevant register snapshot together. A real SYNC 2 unit running matching software/assets is the preferred visual oracle; absent that, report differential consistency rather than “hardware-correct.” Exact tests cover packet effects and simple pixels; reference images cover glyph edges, gradients, map layers and interaction. Measure mismatched pixel count, largest regional error and alpha differences, with masks only for known changing content such as clocks. A later unsupported opcode is progress evidence, not a successful navigation result.

Performance measurements should separate guest progress from host elapsed time and logging overhead. Track command counts, pixels processed, translation calls, time per stage, frame publication latency and memory use. Compare captured replay first; then native runs. Avoid optimizing per-pixel memory translation or adding asynchronous queues until their correctness and ownership rules are explicit.

## 8. Save-state and synchronization requirements

The GPU3D peripheral serializes its current modeled pointers, override/control values and register map. GPU2D serializes both command-window latches, MH/IRQ state, command-engine state and rasterizer geometry through its peripheral owner, and reasserts pending enabled IRQ84 after restore. IPU internal arrays are serialized; the main IPU re-notifies display enable. These are implemented, not missing wholesale.

The gap is the **state model**: shader instructions, shadow-context semantics, GMEM and real execution/completion state do not exist. A correct serializer cannot recover unmodeled state. Extending execution must extend serialization in the same milestone. Derived host shaders/textures should be rebuilt or invalidated after restore, not serialized as host handles.

[hibernation.md](https://github.com/cavenderbi/cerf/blob/main/agent_docs/hibernation.md) requires guest pause plus `EmulationFreeze`, complete state serialization and post-restore IRQ recomputation. Any new GPU worker must follow that lock order. The current synchronous GPU3D handler has no worker to freeze, so lack of a worker lock there is not itself a snapshot defect.

**Code-derived validation gap, high confidence:** [ValidateHeader:130](https://github.com/cavenderbi/cerf/blob/main/cerf/state/hibernation.cpp#L130) checks format, ROM entry/total bytes, peripheral-layout signature and Guest Additions mode. [StateImageHeader](https://github.com/cavenderbi/cerf/blob/main/cerf/state/state_image_format.h) contains no executable hash. Contrary to the documentation's exact-build claim, a changed peripheral payload with unchanged header identity can pass these checks. Preserve the project's build-specific snapshot contract by adding an enforceable identity/incompatibility mechanism when implementing state changes; do not invent cross-version migration as a prerequisite. This finding does not prove the supplied resumed state was mismatched.

Synchronous functional execution can remain the initial model, provided its completed work and memory visibility are real. “GPU MMU disabled” alone does not prove cache coherence. With direct host RAM and no GPU cache, certain flushes can be effectless, but this justification must change when resources become cached or host accelerated. Maintain distinct submitted/consumed/completed progress and only expose the completion appropriate to each guest operation.

IRQ wiring also needs care: [RM Table 3-2, p. 3-4](https://www.nxp.com/docs/en/reference-manual/MCIMX51RM.pdf#page=72) identifies IRQ84 as GPU2D general interrupt and IRQ102 as GPU3D idle/power-gating interrupt. It does not justify routing every CP packet interrupt onto IRQ102, nor does it prove all GPU internal status can stay zero. Validate GPU3D status/mask/ack and actual SoC routing against the guest ISR and integration documentation. Keep timestamp polling separate from ARM interrupt delivery.

## 9. Recommended first implementation milestone

**Deliverable: a verifiable Z430 command/memory execution core, exercised by the failing navigation submission, with an unchanged rendering boundary.** This is larger than adding one switch case but bounded enough to review without committing to a new renderer.

Dependencies:

1. E1 capture proving the reported word is at a legal IB boundary, with complete payload and producer/address evidence.
2. Pinned NXP packet/ring sources, the matching guest module fingerprint and the actual MMU configuration.
3. An isolated replay memory image and same-build snapshot/run provenance; untouched baseline media.

Acceptance criteria:

- Ring and IB decoding share one packet representation with explicit bounds and provenance, while preserving their distinct wrap and dispatch rules. A packet's operands are validated before side effects.
- MEM_WRITE performs its specified memory writes in order for the verified Z430 address modes. The captured packet, if validated as above, writes exactly its 23 data DWORDs; it is never discarded or converted into a successful fence.
- Reads/writes use length-aware, overflow-safe access through an explicit GPU-address boundary. Tests cover cross-boundary and invalid spans, and diagnostics identify the offending packet and address.
- The NXP ring-tail NOP pattern remains valid. A malformed/truncated IB cannot be mistaken for an unsupported command from a later data word.
- A self-modifying command fixture observes the later operand at the correct execution point. No eager whole-submission decode cache changes semantics.
- Existing supported C2D replay outputs and memory effects remain identical. Unsupported rendering still stops with the full state needed for the next milestone.
- RPTR and timestamps reflect executed work; failures cannot retire the entire submission. New state round-trips in same-build snapshots with identical semantic replay results.
- A cold run and a same-build resumed run pass the former MEM_WRITE boundary with matching write evidence, or expose a specifically diagnosed framing/mapping defect that must be resolved before declaring the milestone complete. Reaching the next fatal alone is insufficient.

The next rendering milestone should be selected from the resulting native trace: normally shader/context execution plus the first real navigation primitive, while the independent IPU/icon investigation proceeds from plane evidence. Do not promise map completeness from MEM_WRITE support.

## 10. Remaining uncertainty and research artifacts

Unresolved facts are the failing IB payload and producer, the exact silicon/header variant, active MMU settings at the halt, the navigation shader/format inventory, runtime plane/current-buffer state, the matched physical-device visual reference and the snapshot's executable provenance. These are concrete evidence gaps, not reasons to substitute behavior.

The public reference files were downloaded and inspected locally; unsuccessful initial mirror/branch requests were replaced with a verified NXP revision and pinned Mesa source. See source manifest (local artifact: `D:/Repositories/cerf/tmp/gpu_research_20260905/sources.json`) for exact URLs and SHA-256 hashes. The guest disassembly records its own module hash. Manual page PNGs are research inspection artifacts, not generated hardware evidence. No Microsoft Device Emulator or Platform Builder/shared-source trees were used.
