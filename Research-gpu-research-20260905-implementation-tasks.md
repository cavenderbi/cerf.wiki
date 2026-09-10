> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_research_20260905/implementation_tasks.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# CERF graphics implementation backlog

Based on the [research report](Research-gpu-research-20260905-report) and its pinned source manifest (local artifact: `D:/Repositories/cerf/tmp/gpu_research_20260905/sources.json`). Implementation has begun; see the [first delivery](Research-gpu-implementation-20260905-delivery) for C01–C03 and C05, their supported scope and validation limits. Subsequent bounded portions of C04, C06 and C08 are tracked separately rather than marking the broader tasks complete. F01–F04 distinguish existing tooling, optional extensions and a separate state-format issue.

Each numbered item is a reviewable deliverable. Later rendering tasks must select an explicit instruction/format/state set from captured workloads before implementation starts. That selection defines a supported capability; it must not turn a hardware operation into a match against one guest address or one magic command sequence. Unimplemented capabilities remain explicit failures.

The [second delivery](Research-gpu-implementation-round2-delivery) implements C04a (ring/scratch register writes), C06a (immediate scratch RMW), and C08a (configured consumed-timestamp shadowing), plus isolation of the existing blitter and checked GPU memory. The combined source passes focused tests, cold boot beyond the original MEM_WRITE boundary, and a native same-executable save/resume to the remaining bin-command halt. C04/C06/C08 remain broader tasks with the additional work described below; the bin/shader/indexed rendering path remains unimplemented.

## Execution rules and common completion criteria

- Preserve baseline NAND/SEC/SD images and unrelated work. Future runs use disposable copies, separate logs/state paths, recorded hashes and the repository runner. Keep navigation provisioning, registry, USB descriptors, guest events and NavPlugin returns unchanged.
- Ground register fields, commands, address rules and numerical behavior in the pinned i.MX sources or fingerprinted guest disassembly. Resolve uncertainty in the relevant task before coding; do not infer Z430 behavior from Xenos or later Adreno.
- Every task changing state includes symmetric save/restore and any required post-restore recomputation. Snapshot testing is continuous; the final integration task is not permission to defer serialization. Use the same executable to create and restore test snapshots; F04 is a separate hardening issue, not a prerequisite for graphics work.
- Every behavior change includes a focused fixture and a representative replay. Use exact memory/state comparison where applicable and justified visual tolerances for raster precision. Keep previous captures as regression cases.
- Distinguish malformed input, unmapped memory, unsupported hardware behavior and an emulated hardware fault. A malformed command must not become a host out-of-bounds access; a deliberate unsupported halt must not report successful completion.
- Refactors preserve replay effects. Hardware corrections are tested separately from refactors. Follow CERF service/state ownership and source-file limits; extract shared infrastructure only where actual consumers need it.
- Record the evidence, test outcome and remaining supported-capability limits in each change. Update stale citations/comments alongside affected code; keep source notices consistent with the references studied.

## Delivery sequence

| Milestone | Deliverable | Tasks |
|---|---|---|
| Existing validation | Reuse screenshot capture, logs and cold/resume runs; no new foundation milestone | F01–F03 are validation notes, not implementation prerequisites |
| M1 | Correct framing, safe memory access and real MEM_WRITE effects | C01–C03, C05, C08; use matching executables for state validation |
| M2 | Correct context, register and completion state | C04, C06–C07, C09; Q01 applies throughout |
| M3 | Correct native plane selection and composition | D01–D04; can proceed independently of most 3D work after capture exists |
| M4 | First fully modeled native 3D draw through presentation | R01–R08, R10 and Q02, using the captured workload's required modes |
| M5 | Broader graphics compatibility | C10, R09, V01–V04, plus evidence-driven extensions of M4 |
| M6 | Measured performance improvements | P01–P03, each gated by correctness comparisons |

M1 acceptance: the original rejected word is proven to be a valid packet or its framing defect is corrected; the command produces the specified bytes; RPTR/timestamps do not retire failed work; the original cold/resume paths pass that boundary with matching evidence. Passing it does not mean navigation rendering is complete.

M4 acceptance: a captured native draw executes its actual shader, resources and render state, writes the correct target, survives a context switch and save/restore, and appears through the correctly selected IPU plane. A new unsupported operation does not count as visual success.

## Existing validation infrastructure and narrowly scoped follow-ups

The original foundation phase overstated the amount of new infrastructure needed. Reuse the existing screenshot workflow, native surface capture, logs, runner and save/resume support. User-provided screenshot CLI support is the intended entry point; do not create another screenshot subsystem.

Verified in this checkout: [HostScreenshot](https://github.com/cavenderbi/cerf/blob/main/cerf/host/host_screenshot.cpp) captures and encodes the guest surface; [LiveScreenshotReporter](https://github.com/cavenderbi/cerf/blob/main/cerf/host/live_screenshot_reporter.cpp) writes periodic `live_state.png`; [hibernation](https://github.com/cavenderbi/cerf/blob/main/cerf/state/hibernation.cpp) writes a companion screenshot; [CLI usage](https://github.com/cavenderbi/cerf/blob/main/cerf/core/cli_usage.cpp) exposes cold/warm/resume boot selection. This inspection did not locate dedicated screenshot CLI switches in that usage/parser path, so no new flag spelling is assumed here.

### F01 — Reuse existing run and screenshot workflows

**Disposition:** remove as a new implementation task. Use existing tooling with isolated copies, existing image manifests and recorded executable/module hashes. Packaging a validation run is part of each implementation task's testing, not a prerequisite infrastructure project.

### F02 — Reuse screenshots; add only missing GPU diagnostics locally

**Disposition:** remove generic capture work. Existing final-frame screenshots are the visual evidence path. If C03/C05 cannot determine command framing or D01 cannot locate lost pixels, add a bounded behavior-neutral probe in that investigation for packet bytes, destination writes or individual planes. Do not require a permanent capture framework before implementing graphics.

**Remaining distinction:** a final composed screenshot does not expose IB payloads, command-memory write order or both IPU plane buffers. Those diagnostics are conditional scope inside the task that needs them, not evidence that the screenshot capability is absent.

### F03 — Use existing cold/resume validation; make offline GPU replay optional

**Disposition:** remove the standalone replay-harness prerequisite. Use existing runs, screenshots and focused fixtures for C01 onward. An offline command replay tool is a possible later productivity improvement if repeated investigations justify it.

**Remaining distinction:** full-machine resume and offline GPU-command replay are different operations. This plan does not mark a GPU replay harness implemented solely because screenshot/save-state CLI support exists, and it does not require one to start.

### F04 — Track exact-build snapshot validation separately

**Disposition:** remove from the graphics critical path. Existing save/restore and companion screenshots are reused. All graphics state changes still require symmetric serialization and same-executable round-trip validation.

**Separate issue retained:** the inspected `ValidateHeader` checks format/ROM/peripheral layout/Guest Additions, but not exact executable identity. If pursued, the deliverable is rejection of a mismatched executable before state mutation—not another screenshot or snapshot facility. Until then, record and match executable hashes operationally. This is not marked fixed by screenshot support.

References to F01–F03 in the remaining tasks mean using these existing validation methods, not waiting for new infrastructure. References to F04 mean observing the same-executable constraint; the separate hardening change does not block graphics work.

## Z430 command processing, memory and state

### C01 — Separate PM4 packet decoding from execution

**Gap:** ScanRing and ScanIb duplicate decoding and expose unchecked operands directly to handlers.

**Work:** introduce a shared bounded packet view containing type, count, flags, opcode, source and validated operand access. Keep ring and IB framing policies explicit. Extract command ownership from the peripheral without changing existing supported effects.

**Done when:** both paths use the same field decoding; packet-specific operand reads cannot escape their payload; existing valid replay effects are identical; malformed versus unsupported failures are distinct.

**Depends on:** F03. **Locations/evidence:** `imx51_gpu3d.cpp::ScanRing/ScanIb`; NXP `gsl_pm4types.h`.

### C02 — Introduce checked GPU memory transfers

**Gap:** TryTranslate checks a starting address; GPU code uses host-pointer casts, unchecked arithmetic and inconsistent span validation.

**Work:** add length-aware read/write operations with overflow, permissions and region-crossing checks. Make byte order explicit. Separate GPU addresses from CPU VAs and host pointers. Route command fetch, writebacks and existing C2D surface transfers through the interface. Record actual MMU config and make unsupported enabled modes explicit until C10.

**Done when:** boundary, read-only, unmapped and overflow fixtures cannot access invalid host memory; the verified MMU-disabled workload preserves existing results. Pointer contiguity is not inferred only from unchecked endpoint arithmetic.

**Depends on:** F03. **Locations/evidence:** `EmulatedMemory`, `Imx51Gpu3d`; report §§2–3 and NXP `gsl_mmu.c`.

### C03 — Implement ring geometry and bounded IB control flow

**Gap:** ring wrap is handled by resetting a cursor when WPTR decreases; ring size is not enforced, and IB framing/control flow is incomplete.

**Work:** decode actual ring geometry, model legal cursor transitions and the documented NOP-tail wrap. Validate IB sizes and arithmetic. Implement supported indirect dispatch at the documented nesting depth, with diagnostic guards against malformed recursion/loops. Define TYPE1, predicate and reserved-bit handling from the actual variant; implement required valid forms and explicitly reject unsupported ones rather than treating them as ordinary TYPE3 packets.

**Done when:** normal/wrapped submissions and valid indirect calls execute exactly once; invalid lengths/depths fail locally; the vendor NOP-tail sequence remains valid; decoding never scans for a plausible header to recover silently.

**Depends on:** C01, C02. **Locations/evidence:** `HandleRbWptr/ScanRing/ScanIb`; NXP `kgsl_ringbuffer_waitspace`, `gsl_pm4types.h`.

### C04 — Model register access, reset and chip identity

**Gap:** MMIO and packet writes have inconsistent effects; many config/reset/identification operations are discarded or fabricated as zero.

**Work:** define documented access/reset behavior for the registers actually touched by captured workloads, with a common state owner for MMIO and packet writes. Correct ring TYPE0 effects. Establish silicon identification from evidence. Classify microcode upload/ME control and power/reset transitions: preserve and model externally observable behavior without requiring firmware execution merely for its own sake.

**Done when:** the same logical register has consistent effects regardless of write path; cold/warm reset tests match their specified domains; IDs and default values have citations; a write is not declared inert merely because its current consumer is missing.

**Depends on:** C01, F02, F04. **Locations/evidence:** `imx51_gpu3d.cpp`, `imx51_gpu3d_regs.h`; i.MX manual and NXP Yamato variant headers.

### C05 — Implement PM4 MEM_WRITE as a real memory operation

**Gap:** opcode `0x3D` has no handler.

**Work:** implement the Z430 address-plus-data operation, including verified address flags/alignment, count and ordering rules. Confirm the incident is a legal packet before applying it. Use C02, not ad hoc pointer writes. Preserve last-writer provenance for command/resource memory.

**Done when:** the validated captured packet writes exactly its payload data and no guard bytes; minimal/maximal legal counts and boundary cases pass; later consumers observe the write; no fence or success status substitutes for the effect.

**Depends on:** F02, C01–C03. **Locations/evidence:** report §3; NXP PM4 definition and Mesa A2xx CP_MEM_WRITE domain.

### C06 — Implement register RMW and context shadow transfers

**Gap:** REG_RMW is inert; LOAD_CONSTANT_CONTEXT and related shadow behavior are not modeled.

**Work:** implement RMW operand semantics, constant banks, register-to-memory transfers and context load/shadow rules for the verified variant. Exercise the actual NXP context-fixup sequence. Keep future command reads sensitive to prior command-memory writes.

**Done when:** context A → B → A restores semantic register/constants state; scratch fixup changes the later operand correctly; tests cover bank/range limits and invalid accesses. No shader draw is needed to prove these memory/state effects.

**Depends on:** C04, C05. **Locations/evidence:** `StoreSetConstant/HandleRegToMem`; NXP `gsl_drawctxt.c` shader fixup and context construction.

### C07 — Model shader instruction storage and load/store commands

**Gap:** IM_LOAD, IM_LOAD_IMMEDIATE, IM_STORE and SET_SHADER_BASES are accepted without effects.

**Work:** implement the instruction store, partitions/base selection and exact load/store payload rules, including memory writeback and invalidation. Keep stored shader bytes independent of any future compiled host representation.

**Done when:** immediate and pointer loads produce matching instruction stores; store/load and context-switch round trips preserve bytes and partition state; invalid ranges fail; snapshot restore preserves the store and invalidates derived caches.

**Depends on:** C02, C04, C06. **Locations/evidence:** NXP `gsl_drawctxt.c`; current ignored handlers in `ScanIb`.

### C08 — Make progress and timestamp completion truthful

**Gap:** RPTR is published after scanning and timestamp/flush behavior does not express an explicit execution-completion contract.

**Work:** specify submitted/consumed/completed progress and event writeback order. Preserve an initial synchronous executor, but derive observable progress from actual work. Document when cache operations have no effects under direct RAM and which future backends must provide barriers. Avoid publishing completion for an unexecuted tail.

**Done when:** a fault or unsupported operation cannot retire later commands; memory effects precede their completion markers; wraparound timestamp comparisons behave as specified; status consumers can distinguish actual pending work from completed work. Wait execution is delivered by C09.

**Depends on:** C03, C05. **Locations/evidence:** `HandleRbWptr`, `HandleEventWrite`; NXP ringbuffer timestamp generation.

### C09 — Implement GPU waits, status and interrupt delivery

**Gap:** GPU3D status is always idle, interrupt summary is fixed zero and waits are simplified or inert. IRQ semantics are not derived from modeled events. GPU2D enable/ack/restore interactions need verification.

**Work:** model supported wait conditions, pending/masked status and acknowledgments using C08's progress state, then connect the actual i.MX51 interrupt sources. Verify the guest ISR and distinguish CP completion from GPU3D idle/power-gating IRQ102. Audit GPU2D count saturation, read-clear, enabling a pending interrupt and post-restore line recomputation.

**Done when:** met/unmet waits have documented behavior without indefinitely blocking the host; pending/enabled/acknowledged combinations and restore tests produce correct line levels and readable status; no CP interrupt is guessed onto IRQ102. A real hardware wait is distinguished from an unsupported emulator path.

**Depends on:** C04, C08; GPU2D tests can start after F03. **Locations/evidence:** GPU peripherals and IrqController; RM Table 3-2 and fingerprinted guest ISR.

### C10 — Implement enabled GPU MMU and protection behavior

**Gap:** GPU addresses are always physical even if translation/protection is programmed.

**Work:** after capturing or constructing a documented enabled-MMU fixture, implement page-table configuration, translation, invalidation, permissions and fault reporting through the C02 adapter. Preserve the disabled identity path. Verify both engines' configuration interfaces independently.

**Done when:** translated aliases, permission failures, page crossings and page-table updates match fixtures; fault address/status/IRQ behavior is correct; disabling translation restores physical addressing. CPU OAT translation is never substituted for GPU translation.

**Depends on:** C02, C04, C09. **Priority:** compatibility work; promote if captures show translation enabled. **Evidence:** NXP `gsl_mmu.c` and variant MH registers.

## Z430 drawing and resources

### R01 — Define surface descriptors and linear pixel access

**Gap:** formats, byte stride, swizzles and alpha assumptions are embedded in drawing/presentation code.

**Work:** define an explicit surface view and hardware-to-view format adapters. Implement tested linear 8888/565 load/store, swizzles, alpha forcing and conversion needed by the existing copy path. Specify overlap behavior rather than relying on memcpy.

**Done when:** channel ramps, padded rows, format conversion and overlapping access fixtures match the documented operation; distinct GPU2D/GPU3D/IPU enum values remain separate.

**Depends on:** C02, F03. **Locations/evidence:** `HandleDrawIndx`, `imx51_pixel_pack.h`, GPU2D pixel access and IPU renderer.

### R02 — Decode the actual Z430 shader ISA

**Gap:** no shader decoder exists.

**Work:** inventory shaders from F02/C07, identify variant encodings, and decode control flow, ALU and fetch instructions into an explicit representation with source offsets. Cross-check using vendor definitions and Mesa IR2 disassembly. Document unsupported encodings accurately.

**Done when:** captured shaders decode reproducibly; control-flow/fetch boundaries agree with independent decoding; malformed instructions fail at their exact location. An instruction is not treated as a no-op because no executor exists yet.

**Depends on:** C07. **Evidence:** Mesa `src/freedreno/ir2/disasm-a2xx.c`, vendor shader definitions and captured shader bytes.

### R03 — Execute vertex shaders and fetch vertices/indices

**Gap:** the copy path infers geometry from a few constants instead of fetching vertices and executing the program.

**Work:** implement the observed vertex instruction set and documented numerical semantics, vertex fetch descriptors, index widths/source selection, constants and exports. Generalize by instruction and descriptor semantics, not shader hash.

**Done when:** known-input shader fixtures produce validated outputs; captured vertex/index fetches use the correct resources and bounds; malformed fetches are diagnosed; context switching changes the correct program/constants.

**Depends on:** R02, C06, C02. **Evidence:** captured native shaders and A2xx fetch/state definitions.

### R04 — Implement primitive assembly, clipping and rasterization

**Gap:** every supported DRAW is replaced with a full-surface copy.

**Work:** implement the first observed primitive families with their index ordering, viewport/window transforms, clipping, scissor, culling, coverage and interpolation rules. Select and document numerical precision using hardware evidence.

**Done when:** primitive-edge, clipping, winding and interpolation fixtures pass; vertex outputs from R03 drive rasterization; offscreen geometry cannot write outside the target. Each supported primitive is complete within its documented state set.

**Depends on:** R03, R01. **Evidence:** captured DRAW/state and vendor rasterizer definitions.

### R05 — Implement texture binding and linear sampling

**Gap:** COHER_BASE matching is used as texture selection; filtering/swizzle support is narrowly gated.

**Work:** bind textures through shader fetch instructions and descriptors. Implement the first observed linear formats, coordinate conventions, address modes, swizzles, nearest/bilinear sampling and required mip selection. Prioritize modes from captures.

**Done when:** texture-slot changes select the right image regardless of coherence-register values; edge/half-texel/wrap and alpha fixtures pass; unsupported formats are explicit rather than misread as 8888.

**Depends on:** R01, R02, C06. **Evidence:** A2xx texture constants and captured fetch instructions.

### R06 — Execute fragment shaders

**Gap:** pixel shaders are never run.

**Work:** execute the observed fragment instruction set, interpolants, texture fetches, constants, control flow and exports. Connect the implementation to the same shader representation used for vertex execution, with stage-specific rules.

**Done when:** known interpolants/textures yield validated colors and discard behavior; control-flow fixtures terminate correctly; captured native fragment programs run without replacement by a fixed copy.

**Depends on:** R02, R04, R05. **Evidence:** captured shaders and variant instruction semantics.

### R07 — Implement render-target state and output merging

**Gap:** blending, partial channel masks, depth/stencil and general target state are unsupported or unchecked by the copy shortcut.

**Work:** implement observed color/depth/stencil formats and tests, blend factors/equations, write masks and target operations. Give each supported state family focused fixtures; add MSAA only when captured use or a separate grounded fixture requires it.

**Done when:** output merging matches controlled color/depth/stencil cases, honors disabled writes and preserves untouched channels; blending is not emulated by overwriting the destination.

**Depends on:** R01, R06. **Evidence:** RB registers, captured state and output references.

### R08 — Model GMEM, bin addressing and resolves

**Gap:** the emulator has no GMEM render model and interprets selected target fields as direct system-memory surfaces.

**Work:** implement the documented GMEM capacity/addressing, RB mode selection, bin offsets and memory-to-GMEM/GMEM-to-memory operations used by the workload. Preserve color/depth contents and context save/restore. Keep direct/system-memory rendering distinct.

**Done when:** tile-edge patterns and partial resolves land at exact destination offsets; mode changes cannot interpret GMEM addresses as arbitrary DRAM; context switches and snapshots preserve unresolved data.

**Depends on:** R01, C06; full draw integration uses R07. **Evidence:** RM chapter 38, NXP GMEM context commands and Mesa `fd2_gmem.c`.

### R09 — Add tiled, compressed and additional resource formats

**Gap:** resource coverage is mostly linear 8888/565.

**Work:** inventory unsupported formats/layouts in captures. Create one follow-up implementation change per grounded format/layout family, including address mapping, decoding, filtering and renderability rules as applicable. Do not import another chip's tiling formula.

**Done when:** independent address-pattern fixtures cover tile/block edges and mip transitions; shader sampling/readback matches references; aliasing is preserved. Unobserved formats stay documented backlog entries until evidence defines their scope.

**Depends on:** R05, R08 as applicable. **Evidence:** actual descriptor inventory plus exact variant format/layout documentation.

### R10 — Retire or prove the C2D draw shortcut

**Gap:** checked state does not prove the draw's shaders and resource bindings equal a surface copy.

**Work:** route existing C2D draws through the real pipeline. Remove the shortcut unless equivalence can be established for all relevant shader, fetch, target, depth/stencil and blend state; retain a shortcut only as a measured optimization with a reference fallback and complete guards.

**Done when:** existing C2D captures render through the reference path; perturbing shader/resource/depth state changes the result correctly and cannot accidentally use the copy shortcut.

**Depends on:** R03–R08 for the captured C2D mode. **Locations/evidence:** `HandleDrawIndx` and native C2D captures.

## IPU presentation and missing icons

### D01 — Localize each missing icon before changing rendering

**Gap:** the missing pixels have not been attributed to production, GPU2D, GPU3D or scanout.

**Work:** compare the icon input, GPU2D output, GPU3D output, both foreground buffers, background and final DIB at the same logical frame. Record alpha planes and clip/descriptor state. Associate each missing region with its first divergent stage.

**Done when:** each selected symptom has a source-to-display evidence chain and a specific owning implementation task. If no input is produced, record the upstream failure without altering provisioning or application results.

**Depends on:** F02. **Evidence:** report §4 and native frame/plane captures. **Type:** bounded diagnostic prerequisite, not a speculative icon patch.

### D02 — Model IPU channel, buffer and shadow state

**Gap:** the renderer uses descriptor validity and fixed EBA1 selection; IDMAC buffer transitions and shadow activation are unmodeled.

**Work:** implement the observed channel-enable, buffer-ready/current-buffer and DP shadow-update state machine. Advance frame/EOF state through the existing timing abstraction with explicitly defined guest-visible timing. Model status/mask/ack and the documented interrupt route.

**Done when:** alternating buffers show the correct image once per transition; disabled channels do not scan; shadow writes activate at the proper boundary; EOF/ack/restore tests preserve guest progress. Host refresh-rate changes do not silently change the intended guest event sequence.

**Depends on:** F03, F04. **Locations/evidence:** IPU/CPMEM/SRM, LcdScanTick patterns and RM chapter 42; do not copy i.MX31 register behavior.

### D03 — Correct scanout stride, format and plane composition

**Gap:** FG stride is inferred from width, foreground position is restricted and alpha/format handling is incomplete.

**Work:** consume D02's selected plane and actual descriptors; use byte stride, format components and foreground position. Implement required local/global alpha and color-key behavior with verified rounding/premultiplication. Use R01 only for genuinely common pixel operations.

**Done when:** padded-stride, both-buffer, positioned-overlay, alpha-endpoint and partial-alpha fixtures pass; the native DIB preserves pixels already present in the selected planes. D01 determines whether this fixes any particular icon.

**Depends on:** D02, R01; D01 supplies native regression cases. **Locations/evidence:** `Imx51IpuRenderer`, RM DP fields and matched guest programming.

### D04 — Publish coherent host frames

**Gap:** the host renderer reads changing guest RAM and descriptors without an evident consistent publication boundary.

**Work:** audit writers/readers and introduce a frame-publication contract covering selected descriptors and pixel data. Coordinate with guest execution and EmulationFreeze without holding the freeze lock across sleeps or waits. Preserve hardware-visible buffer selection separately from host UI presentation.

**Done when:** a deliberately concurrent draw/flip capture yields a defined frame boundary, not mixed descriptors and rows; restore and shutdown remain deadlock-free; native captures and presentation consume the same published frame.

**Depends on:** D02, D03. **Locations/evidence:** IPU renderer, FrameRenderer/CanvasPresenter and hibernation freeze contract.

## Z160 2D/vector completeness

### V01 — Harden the Z160 command walker and submission state

**Gap:** packed geometry/config counts, persistent cursors and command-window state need full boundary/transition validation.

**Work:** apply checked memory access to VGV3 and geometry payloads; validate packing and count arithmetic; verify CALL/JUMP/CONTINUE/ABORT and mark budgets. Model documented reset/mode effects. Coordinate completion/count/IRQ behavior with C09 while retaining a separate Z160 decoder.

**Done when:** split submissions, packed-lane tails, mark pauses, malformed streams and reset/restore at a half-written funnel all behave predictably; no packet consumes a following header as geometry.

**Depends on:** F03, C02; C09 for integrated IRQ acceptance. **Locations/evidence:** `imx51_gpu2d.cpp`, command engine and Z160 stream definitions.

### V02 — Implement Z160 blend-program semantics

**Gap:** blend operations/operands and pass routing are limited; image-paint is gated to captured programs.

**Work:** inventory missing blend operations, then implement their actual instruction/operand/pass semantics, alpha handling and destination-format behavior. Replace whole-program matching where the semantics can be represented directly.

**Done when:** each supported blend operation works across independently varied operands, alpha extremes and pass routing; unsupported programs cannot execute an approximate SRC_OVER silently; D01's relevant icon fixtures pass.

**Depends on:** V01, R01, D01 for symptom prioritization. **Locations/evidence:** `imx51_gpu2d_blend.h`, rasterizer and image-paint consumers.

### V03 — Complete required GRADW and paint sampling

**Gap:** GRADW instruction support and gradient/image/stroke integration differ; several address/format modes are missing.

**Work:** audit register producers and every consumer, correct stale inert claims, then implement required missing instructions, registers, wrap modes and sampling rules. Connect supported paint semantics to fills and strokes consistently where the hardware permits them.

**Done when:** instruction fixtures and linear/radial/image paint cases match references; unused versus consumed registers are classified correctly; bilinear and premultiplication cases agree across their legitimate consumers.

**Depends on:** V01, V02, R01. **Locations/evidence:** GRADW sampler, VG fill, image paint, command-engine register storage and guest paint emitters.

### V04 — Correct vector coverage, curves and strokes

**Gap:** curve flattening caps and fixed faceting can diverge from hardware, especially for small icons and text.

**Work:** establish reference coverage/tolerance rules and test thin/large curves, joins, caps, winding, transforms, tile boundaries and fractional coordinates. Replace arbitrary limits with documented precision or an explicitly validated error bound; implement required missing curve actions.

**Done when:** geometry stress fixtures do not truncate or distort silently; documented coverage tolerances hold at edges; small native glyph/icon crops compare against a valid oracle. More subdivisions alone are not proof of correctness.

**Depends on:** V01, V02; V03 for painted strokes. **Locations/evidence:** GPU2D rasterizer/stroker and guest path emitters.

## Integration and performance

### Q01 — Maintain a graphics save/restore equivalence matrix

**Gap:** current serialization tests cannot establish equivalence for newly modeled GPU/IPU state.

**Work:** add checkpoint cases for command-window latches, retained vector geometry, shader partitions, context shadow memory, GMEM, completion/IRQ state and IPU buffers as their owners are implemented. Compare continuous execution against same-build save/resume semantically.

**Done when:** each state-owning task has a passing checkpoint fixture; restored derived caches and IRQs are recomputed correctly; comparison does not depend on unordered-map serialization order.

**Depends on:** F03, F04 and each corresponding feature. **Schedule:** starts with M1 and expands continuously.

### Q02 — Validate native navigation and shared-device regressions

**Gap:** crossing one fatal boundary does not establish usable or accurate graphics.

**Work:** run the F01 corpus through cold and same-build resumed paths; compare memory effects and native-resolution visual checkpoints. Include representative MediaQ/SED1356 and LCD scanout fixtures when shared memory/pixel/presentation code changes. Capture each new unsupported operation for a separately scoped task.

**Done when:** native home/settings/navigation checkpoints have explicit pass/fail evidence, icon regressions are localized, required map layers/interaction match available references, and shared consumers retain their prior results. Without hardware imagery, label results as consistency validation, not hardware equivalence.

**Depends on:** completed feature milestones; F01/F03 provide the baseline. **Schedule:** regression subset after each relevant change; full run at milestone boundaries.

### P01 — Optimize measured CPU rendering bottlenecks

**Gap:** software rendering may repeatedly translate pixels, recompute coverage or copy whole surfaces.

**Work:** profile representative replay by stage, then optimize the dominant verified hotspot using bounded row access, batching, dirty regions or equivalent techniques. Keep timing instrumentation separate from claims about guest progress.

**Done when:** measurable time/memory improvement accompanies identical state/write sets and approved image differences; malformed/boundary cases retain checked access. No optimization is accepted solely because it looks faster.

**Depends on:** F03, Q02 coverage for the affected path. **Scope:** one measured hotspot per change.

### P02 — Add coherent shader/resource caches

**Gap:** caching without write/alias/restore invalidation would introduce stale command or texture data.

**Work:** define cache keys, CPU/GPU write observation, alias tracking and invalidation. Cache only representations whose lifetime is proven. Never eagerly cache a whole self-modifying submission as immutable.

**Done when:** CPU writes, MEM_WRITE, context switches, aliases and restore all invalidate/update the correct entries; cached and uncached replay agree; profiling shows a net benefit.

**Depends on:** relevant R tasks, C05–C07, D04, Q01/Q02 and a P01 profile.

### P03 — Add an optional accelerated host renderer

**Gap:** no host shader backend exists; this is a performance opportunity after a correctness reference exists.

**Work:** select the backend from host compatibility requirements and measured workload costs. Translate the validated shader/state representation; preserve guest resource visibility, readback, aliasing and completion order. Keep the software path as the differential oracle.

**Done when:** representative native replays match the reference, readback and fences are truthful, host resources are recreated after restore, and a supported fallback remains available. Host API success is not guest GPU completion.

**Depends on:** M4, D04, P02 and Q01/Q02. **Priority:** last; not a prerequisite for fixing command correctness or icons.

## Recommended immediate queue

1. C01 — separate and bound packet decoding, using existing runs and focused fixtures.
2. C02 — introduce checked GPU memory transfers while preserving supported behavior.
3. C03 — correct ring/IB framing, including vendor tail-wrap behavior; capture missing packet context only as needed.
4. C05 — implement the verified MEM_WRITE operation and compare its exact memory effects.
5. C08 — establish correct retirement and timestamp ordering for those effects.

D01 can use the existing screenshot workflow immediately and add plane-level probes only if needed to localize missing icons. Use matching executables for snapshot validation throughout. There is no F01–F04 infrastructure phase before these implementation tasks.
