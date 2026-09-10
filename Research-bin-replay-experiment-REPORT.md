> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/bin_replay_experiment/REPORT.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# BIN replay experiment

Branch: codex/gpu-bin-replay-experiment, stacked directly on codex/gpu-depth16-constant-range (3f0e8089). Implementation and tests remain uncommitted. Root checkout and previous deliverables untouched.

Enable only with CERF_GPU_BIN_EXPERIMENT=1. Default behavior is unchanged. This is a falsifiable experiment, not established full hardware support.

## Model and boundaries

RESET rewinds an experimental read cursor to zero without erasing memory. It executes on every packet replay. FETCH and nonzero faceness selectors still reject, as do face production and unmeasured face modifiers at draw entry, including C2D dispatch. Consequently this run cannot establish consumer cursor progression: there is no admitted consuming path yet. Cold boots only; save/restore rejects while enabled rather than introducing an incompatible or incomplete snapshot format.

Ordinary BIN triangle visibility tests inclusive X/Y overlap of three quantized per-vertex bytes against current bin bounds. Per-draw byte offset remains independent of face state. This hypothesis is restricted to guard fields zero and byte high bits equal to one, as measured in the physical fixtures. Other combinations halt. Vertex memory exports in BIN replay reject before memory application. Helpers execute their vertex shader and validate its outputs before taking the degenerate shortcut. All BIN bytes are admitted before rasterizing the packet.

Primary and guest evidence: ../gpu_source_expansion_20260906/ghidra/RESOLVE_REPLAY.md; ../gpu_source_expansion_20260906/RESET_PROOF.md; cached Mesa fd2_gmem.c:609–630; original guest librenderboy 0x41CD160C and 0x41CD665C; NXP VGT_CURRENT_BIN_ID_MIN/MAX.

## Falsification already obtained

The initial proposed third-axis comparison was contradicted by physical data: visible triangles carry high-bit code one while captured tile guard fields are zero. It was removed before runtime testing. This was a code/data contradiction, not a recorded failing hardware run. See ../bin_replay_experiment_tests/REPORT.md.

## Validation so far

- Actual visibility header, MSVC Win32 /W4 /WX: 16 physical-data checks pass, including stale-bin/right-edge correlation. These validate the measured triplets, not every triangle/tile association or full pixels.
- Actual Draw/Shader/Memory integration: 32 repeated RESET-only helpers rewind the experimental cursor and preserve all mapped test RAM. Negative FETCH, selector, face state, missing state, reserved bits, extent, invalid address, and snapshots tests pass. Ordinary BIN dispatch and last-byte preflight rejection pass. Synthetic constant-position shader in this test does not constitute a Navigation visual test.
- Existing physical audit rerun: eight RESET-only cases with prior nonzero face memory show no changed bytes; 34 application face prefixes match the prior bit-one alignment model. Cache-observation caveats remain as documented in RESET_PROOF.md.
- Review closed two early-return/partial-render gaps before final build.

Tests are under ../bin_replay_experiment_tests and ../bin_replay_integration_tests, outside the worktree. Build logs are ../bin_replay_build.log (full build setup failure), ../bin_replay_msbuild.log (diagnostic width warning), and ../bin_replay_msbuild2.log (corrected renderer target).

Runtime uses separate copies of cerf.json, SEC, NAND and SD from the prior diagnostic profile. No provisioning, registry, USB, guest event, NavPlugin, or baseline-media changes are part of this experiment. Navigation runtime and visual outcome are recorded below when available.

Build succeeded: experimental cerf.exe SHA256 B5CADA346C3F65CACFD145038EEB4A38E4CBCCBC8E25EFA84E9D333C20FB6F27. Launcher: run.ps1, verifies this hash and starts the required wrapper with a unique log and 180-second default timeout. No tests committed.

## First runtime result

The first cold boot halted at t+77.587824s on packet 0x9227E6EC: `GPU draw experimental BIN replay memory exports`. The packet is a three-index helper, RESET=0, BIN base 0x90846050 and bounds zero. Thus this is earlier than the original RESET-marked Navigation failure, not proof that the Navigation draw was fixed. First-run screenshot: first_halt.png; log: navigation_20260906_212418.log; crash archive alongside it.

The experimental interpreter reported memory exports when evaluating a helper whose old path returned before running the shader. This establishes a newly exposed semantic question, not by itself that the physical GPU performs those writes: hardware group/prefetch culling may suppress execution differently, or shader/state interpretation could differ. Do not simply enable the writes or restore the unconditional shortcut without testing that distinction. Added behavior-neutral address/data/shader logging for a matched second cold boot.

Current diagnostic executable SHA256: 0FCFC138AB73EA6292D698042C4612FB31ED3A9D0547530C1D96F8BE0D7F40EA. Build log: ../bin_replay_msbuild3.log. Both runs use independent copies; source-profile metadata comparison remains unchanged. No user Navigation tap has been confirmed for this experiment.

## Matched export capture result

Second cold boot reproduced the same packet halt at t+84.870464s. Log: navigation_20260906_212828.log, BIN-EXPORT lines6213–6214; raw132 shader words follow. Helper=1, vertex0/index0. Interpreter export address words `64D98400 00000000 4B00D000 4B000006`, data `3F030B2E 3E679349 3EE9F8A1 00000000`.

Applying CERF's existing export descriptor interpretation yields destination0x93661000, index0, extent6, and packed byte0x4C. Conversion was performed with PowerShell, not inferred mentally. This is the same BIN base seen later in the Navigation failure, making helper export execution/suppression a concrete next investigation. It is still interpreter-derived; hardware may group-cull the helper before export. The captured shader genuinely contains export32/export33 instructions, so the issue is not merely a log label.

Result: bounded implementation built, unit/capture checks passed, two cold boots hit an earlier deliberately guarded semantic boundary. Original Navigation RESET halt and map rendering are NOT validated. No general RESET/FETCH support claim. No writes were fabricated or suppressed to get past the new guard. Tests and implementation remain uncommitted on their isolated branch/worktree. Source profile metadata unchanged after both runs.

## 2026-09-06 helper execution investigation

The user run navigation_20260906_214044.log:6171-6173 reproduces the same earlier helper halt at 72.402848 seconds, RESET=0, helper=1. It does not reach the original Navigation RESET failure. Running the VM on this helper is an experimental assumption, so its export is counterfactual evidence, not a hardware write observation.

Strongest same-chip source: NXP a1638da9 gsl_yamato.c:275-304 calls the exact 0003C004 / three-index DRAW_INDX_BIN sequence a null draw, disables faceness generation, and inserts it after a page-table update to occupy the VGT DMA request FIFO. The sequence does not configure a vertex shader or vertex fetch descriptors. This strongly supports a null helper not depending on arbitrary previously bound shader resources. It does not specify all prefetch/group-culling rules or arbitrary degenerate triangle behavior.

https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_yamato.c#L275-L304

Related-driver corroboration: Mesa e97ad748 fd2_draw.c:75-105 sets VGT_INDX_OFFSET before a dummy 0,0,0 indexed triangle with both culling controls, as a DMA-alignment workaround. It can therefore retain a nonzero index offset. See ../gpu_draws/index_offset_prefetch_evidence.md for the previously recorded analysis. This supports the same interpretation but is not an independent i.MX51 hardware measurement.

https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_draw.c

Register correction: PRE_FETCH_CULL_ENABLE is bit14, GRP_CULL_ENABLE bit15, NOT_EOP bit12. Tool decoding confirms 0003C004 sets both culling bits and clears NOT_EOP; its intersection with rejection mask3700 is zero. Corrected the mistaken prefetch-bit12 wording in reset_subset_audit.md. Reference: NXP yamato_registers.h:2180-2204.

https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2180-L2204

Independent physical audit (helper_capture_audit): B023 cases6-11, both full204800-byte BIN allocations, have zero submitted-to-finished changes outside application export ranges in all12 comparisons. Suspected padding52/52/52 at case6 bin0 offsets93-95 already existed before submission. It is not evidence of helper writes. Case6 first triplet49/49/4A also disagrees with the naive three-fresh-index0 invocation prediction49/49/49. However reuse/generated-index behavior, subsequent writes, and snapshot coherence prevent a universal suppression proof.

Crucially, those producer helpers have PA_SU_SC_MODE_CNTL=F0810004 (FACE_WRITE and FACE_KILL enabled), RESET=0/FETCH=0. They cannot establish no-faceness semantics directly. Primary helper offsets5DC,620,6C0,704; application offsets5F8,6DC. Evidence root: ../physical_probes_20260906_render_return/RUN_20260906_174030_00/B023_00/PROBE.TXT. Tile replay uses different state and includes FETCH, which remains outside this experiment.

Conclusion: high confidence the early halt was introduced by the experiment's decision to run the helper shader; moderately high confidence a strictly matched, faceness-disabled null helper should cull before vertex fetch/shader execution. No positive physical evidence justifies enabling its reported exports. Exact general group culling remains unknown.

Next bounded implementation: restore pre-shader culling only for the validated indexed three-identical-index BIN null form with both culling bits enabled, known disabled face controls/modifiers, selector NONE and FETCH clear. Preserve packet/DMA validation and RESET handling before culling. If FACE_KILL is set, retain rejection until that variant has a separate argument. Keep memory-export rejection on ordinary BIN draws. Tests should prove the null packet does not require a valid bound shader/vertex buffer, preserves RAM, applies RESET, and rejects unsupported state. Then rebuild and rerun cold boot before requesting another Navigation tap. This note does not claim that implementation or runtime validation has occurred; the executable/hash remain unchanged.

## Opt-in diagnostic continuation

User requested logging unknowns instead of halting. Added CERF_GPU_LOG_UNKNOWN=1 within the existing BIN experiment: the specific unmodeled BIN memory-export boundary logs GPU-INCOMPLETE and returns from the draw before applying any export or raster write. Earlier vertices on this experimental path cannot have applied exports: the same guard would already have stopped at the first export-bearing vertex. This is deliberately lossy diagnostic continuation, not hardware semantics or a renderer correctness fix. Strict mode remains the default. Packet framing, memory errors, FETCH, unsupported face state, and other unknowns still halt.

Launcher switch: run.ps1 -LogUnknown. It explicitly sets the flag on or off to prevent inherited environment state selecting the mode accidentally. Synthetic export shader integration test verifies strict rejection and diagnostic continuation with full mapped-RAM equality; all prior integration checks pass. An initial attempt to use the captured shader in the small fixture stopped at missing captured constants, so the passing test uses a synthetic two-export shader, not a full Navigation replay. Tests remain uncommitted. No runtime/visual success claimed yet.
Diagnostic continuation build succeeded. Current executable SHA256: F97DEE7AC87351F5AC8E75D69DC14B51539D95EC6D12BA8BBFC6FFA1551770B4. Build log: ../bin_replay_log_unknown_build.log.

## User continuation run 2026-09-06 21:55:40

navigation_20260906_215540.log confirms continuation beyond packet9227E6EC at72.843467s. There are71 surviving GPU-INCOMPLETE records. The log reports7255 dropped lines, so these counts are lower bounds and absence of RESET records does not establish absence of RESET execution. Repeated full shader dumps saturated logging; deduplicate those before the next evidence run.

Archived matching crash to navigation_20260906_215540.crash.log. It identifies GPU raster unsupported depth/stencil value0070079C, PC C101B9C8 / LR C101664C. Fatal call stack enters Raster::Triangle through Draw and nested IB scanning. Main log ends around97.5s and omits the actual fatal text; crash file is authoritative for the reason.

Tool decode using cached NXP yamato_registers.h:13402 RB_DEPTHCONTROL: STENCIL_ENABLE=0, Z_ENABLE=0, Z_WRITE_ENABLE=1, EARLY_Z_ENABLE=1, ZFUNC=1; BACKFACE_ENABLE and front/back stencil function fields are nonzero. Current raster.cpp:98 rejects every bit outside7E without conditioning stencil fields on STENCIL_ENABLE. Thus this failure is an overly broad state admission candidate, not evidence an active stencil operation is missing. Verify disabled-test semantics against driver state emission before changing it. This run does not prove the original RESET-marked Navigation path succeeded because logging loss removed its trace. No rendering correctness claim follows from diagnostic skips.

## Disabled stencil admission correction and logging reduction

Verified NXP RB_DEPTHCONTROL layout and retrieved pinned Mesa fd2_zsa.c (cached alongside this report): https://raw.githubusercontent.com/chaotic-cx/mesa-mirror/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_zsa.c . Lines38-70 nest front/back stencil behavior under stencil[0].enabled. This corroborates enable-bit gating; it does not itself exercise populated disabled stencil fields on i.MX51.

Raster now rejects STENCIL_ENABLE instead of all non-depth bits. Inactive stencil functions/operations and BACKFACE_ENABLE no longer reject when stencil testing is disabled. Existing Z_ENABLE gating continues to suppress depth writes even with Z_WRITE_ENABLE set. Active stencil remains unsupported. This is a state-admission correction, not diagnostic skipping of the affected triangles.

BIN export shader dumps now deduplicate by exact shader word vector per Draw service instance. Per-packet export address/data and incomplete-draw records remain. No hash collision risk; this is host diagnostic bookkeeping and experiment snapshots remain disabled. It reduces repeated shader traffic but does not guarantee no future log loss.

Validation uses tmp/disabled_stencil_tests (copy of earlier real raster harness updated for the current constant-depth implementation) and existing bin_replay_integration_tests. Tests are outside the worktree and uncommitted. Build log: ../bin_replay_disabled_stencil_build.log. Baseline media unchanged. No new Navigation runtime has yet been performed for this executable.
Current executable SHA256: 979F7A43B39E289F5EE94BEF02D136B41036CD6FD7B9E072F7128220B64EC443.

## User run 2026-09-06 22:07:52

Main log navigation_20260906_220752.log and archived matching navigation_20260906_220752.crash.log. New halt at82.709984s: GPU raster unsupported blend/alpha/ROP/dither type value00001C07. Last BIN packet922916A8 has106 indices, bin base93661000 offset1A4, bounds09/09. PC C101B9C8 / LR C101664C.

Positive progression evidence: line8279 executes original packet9228F57C with RESET=1 at82.709050s; following packets9228F5AC,9228F75C,9228F8E8 execute counts6,6,18, then additional larger BIN draws. This proves traversal beyond the original RESET rejection in the diagnostic experiment; it does not prove correct RESET semantics or correct pixels. The disabled-stencil error does not recur, but there is no per-draw capture proving that exact prior state0070079C was submitted this run.

Tool decode against NXP yamato_registers.h:13474 RB_COLORCONTROL: value1C07 has ALPHA_FUNC7, alpha test disabled, blend-disable bit clear, ROP12, DITHER_MODE1, DITHER_TYPE0. Current guard masks3007 leavingC00 and accepts only20/C20, both requiring BLEND_DISABLE. Thus the newly exposed boundary is enabled blending, not a novel dither mode. Blend factors/equations in RB_BLENDCONTROL and associated target state need capture before implementation; do not infer them from COLORCONTROL.

There are277 GPU-INCOMPLETE records and522 raw shader-word lines after deduplication. Main log now includes the fatal reason and RESET trace; no dropped-line warning was found, but no final zero-drop counter exists in this log, so losslessness is not established. Latest canvas slot0 shows the Navigation controls; inspect saved image for visual state. Baseline media and renderer code unchanged during this log review.

## Blend capture build

Added behavior-neutral BLEND-DRAW capture at the existing COLORCONTROL rejection: effective RB_BLEND_CONTROL, four blend constants, target surface/format, color mask, depth and render mode, and pixel shader words. Missing registers are explicitly marked absent. No blend factors or equations have been assumed or implemented. The failing triangle still rejects before writes. Actual raster regression verifies the complete capture marker and unchanged GMEM; all existing depth regression checks pass. Tests remain uncommitted in ../disabled_stencil_tests.

Build log: ../bin_replay_blend_capture_build.log. Launcher hash updated to 065F460DC0BB72289FC47C222096E68216900A33BB7DB2323B7967585546D00E. Run the existing launcher with -LogUnknown and repeat Home then Navigation to obtain the missing effective blend state. No new runtime has been claimed; media untouched.

## User run 2026-09-06 22:13:22: different viewport path

Main log navigation_20260906_221322.log halts at63.107581s on viewport format40F, before the blend guard. No BLEND-DRAW records were emitted. Last BIN record is packet9227E4A0 with count3, base93661000, bounds09/09; it is the immediately preceding logged packet, not sufficient alone to identify the rejected raster triangle's originating packet.

Tool decode against Mesa a2xx.xml:1491-1502: 40F differs from accepted43F only by30 (Z viewport scale and offset enables cleared). XY scale/offset and vertex format controls are otherwise identical. Current whitelist rejects it. Merely adding40F to the whitelist would be wrong: xy_scale currently selects inverse_w only for exact43F, so40F would lose perspective division. Correct bounded extension must preserve XY division for40F and honor independently disabled Z scale/offset. Existing Z arithmetic already gates bits10/20 individually. Add a nonunit-W pixel equivalence test between40F and43F with unit Z scale and zero Z offset, plus Z-disabled-transform tests, before implementation.

Separate guest exception precedes the GPU halt: t62.935715 Desktop.exe Data Abort at44020F8C, RA44020F6C, navmappluginmyglobal.dll+170F8C, BVA0. At62.983240 TnlMapRenderer::Run reports a caught fatal exception. It must not be attributed to viewport rejection (which occurs later) without further evidence. This is a different workload path from the prior blend failure; no blend state was recovered. Crash archived alongside main log. No code/media changes in this review.

## VTE40F bounded implementation

Admitted40F alongside43F, B00 and30F, preserving inverse-W XY conversion for40F. Existing independent Z-enable bits control Z scale/offset reads. Reference: pinned Mesa a2xx.xml1491-1502 PA_CL_VTE_CNTL and observed navigation_20260906_221322.log viewport rejection. This does not broaden arbitrary viewport masks or clipping support.

New uncommitted harness ../viewport40f_tests copies the actual-raster regression suite and checks full GMEM equality for nonunit-W40F versus43F with identity Z transform, then changes Z scale/offset and removes their registers entirely while40F remains selected. All checks pass along with existing depth, disabled stencil, and blend capture checks. Build and git diff --check pass. Build log: ../bin_replay_viewport40f_build.log. Current launcher executable SHA256: 747F5EA21EBC06E655A3CFC4DB0E4CC515F6B591C69A94546C2887CF5BE6BB7C.

Navigation runtime remains to be validated using run.ps1 -LogUnknown. Blend capture is retained. The earlier guest null-address exception remains unexplained and was not changed by this implementation. No baseline media or provisioning changes; tests and implementation remain uncommitted in the existing experimental worktree.

## Blend capture recovered: user run 22:22:05

navigation_20260906_222205.log:8415-8445 records complete blend state and halt at89.177608s. RB_BLEND_CONTROL2201=07060706. Tool decode with Mesa a2xx.xml1430-1438 and NXP yamato_enum.h BlendOpX/CombFuncX: RGB and alpha both SRC_ALPHA(6), ONE_MINUS_SRC_ALPHA(7), ADD(0), force bits0. Thus the blend equation is source*source_alpha + destination*(1-source_alpha), independently for RGB and alpha. Target2001=202, surface2000=100, mask2104=F, mode2208=4; these select the existing RGB565 GMEM target path with swap1 and pitch256. Colorcontrol1C07 has dither mode1. No constant blend factor is selected; observed blend constants are00000000/00000000/00000000/000000FF and need not be interpreted to implement this blend mode.

Depthcontrol2200=0070079C confirms the formerly rejected inactive-stencil state now reaches the later blend guard. RESET-marked packet9228F57C is recorded at89.176405s. No viewport rejection occurs in this run; actual40F use is not directly captured by these diagnostics. Earlier navigation_20260906_221929.log ends with orderly teardown around136.4s and contains no BLEND-DRAW/fatal match from the reviewed search; do not equate that exit with map correctness.

Enough state is available for a bounded real blending implementation without another user capture: unpack the existing target pixel in logical channel order, apply measured factors/equation before dither/packing, honor color masks, preserve transactional writes, and test transparent/opaque/mid-alpha over distinct destination colors and swap modes. Retain rejection for other blend equations/factors until implemented. Need separate validation of hardware blend precision; do not claim bit-exact hardware rounding from this capture. No code or media changed during review.

## Captured RGB565 alpha blending implemented

Bounded admission: blend enabled, copy ROP, alpha test/fog/alpha-to-mask disabled, existing dither modes, exact RB_BLEND_CONTROL07060706. Other blend factors/equations continue to produce BLEND-DRAW capture and reject. Target restricted to RGB565, non-resolve; unsupported target/resolve rejects before raster writes. Destination pixel components are unpacked in storage order after the source channel swap, blended using source alpha and its complement, then passed through existing dither/quantization and channel masks. RGB565 has no stored alpha channel. Existing per-triangle transactional color/depth write queues remain intact. No hardware bit-exact blend precision claim: arithmetic uses float and existing approximate dither.

Uncommitted tests in ../alpha_blend_tests include transparent/half/opaque red over blue with both supported swaps, depth preservation, green-only channel mask, opaque dither equivalence, and unsupported blend target rejection. The prior raster/depth/viewport suite is also included. The larger test fixture's full-GMEM reference arrays required an8MB test executable stack; this is test-only and does not change CERF stack settings. Build log: ../bin_replay_alpha_blend_build.log. Launcher SHA256 updated to D0846BD231D6594ACA41BCB6372B9B9807AD4658A37651E70DED7E6F61B98B54. No Navigation runtime validation yet; baseline images and provisioning untouched. Implementation remains on the existing experimental worktree, uncommitted.

## User run 22:28:47: texture-filter boundary

navigation_20260906_222847.log halts at90.146026s: GPU texture unsupported filter slot0 value1FFFF688. Matching crash archived as navigation_20260906_222847.crash.log. Last logged BIN packet922916A8/count106 matches the earlier blend-rejected packet. The shader word1FFFF688 also matches the earlier captured pixel shader word7. This confirms progression past blend-state admission into fragment texture sampling; it does not prove that this triangle completed or produced blended pixels.

Tool decode gives instruction MAG/MIN/MIP selectors all3, which Mesa instr-a2xx.h names USE_FETCH_CONST. Thus1FFFF688 is not itself a concrete unsupported filter mode. Effective modes come from slot0 descriptor word3 (register4803). Current Sample rejects mag>1, mag!=min, or mip!=2. The runtime log does not capture4803, so cannot distinguish mixed min/mag, mipmapping, or another descriptor selection. Next diagnostic must capture all6 descriptor words, all3 instruction words and resolved mag/min/mip values at this boundary; do not select a filter arbitrarily. Existing nearest and bilinear paths require identical min/mag and disabled mip filtering. RESET-marked packet9228F57C is present at90.145069s. No code/media changes during log review.

## Texture filter diagnostic build

Added TEXTURE-FILTER records before unsupported filter rejection: resolved mag/min/mip, all six descriptor words, all three instruction words, slot/MMU and dimensions/format/tiling. Enabled by existing CERF_RENDER_DIAGNOSTICS. No filtering or continuation semantics changed. The existing launcher already enables this capture.

Actual texture Sample test in ../texture_filter_capture_tests supplies USE_FETCH_CONST with mixed mag/min and verifies resolved1/0/2 and complete descriptor output, stopping before texture memory access. All inherited raster/blend/viewport tests pass. Tests remain uncommitted. Full build initially caught a missing explicit Windows API include; corrected build log ../bin_replay_texture_capture_build3.log succeeds. git diff --check passes. Current launcher executable SHA256: 4DFCF70A01AFEC6B5178EC48E6F1401DE2B63977875703E417536107054024DA. No new runtime validation or baseline-media changes.

## User run22:34:49: complete sampler state

navigation_20260906_223449.log:8415-8427 halts99.922231s. Effective mag1/min1/mip1, format10, tiled32x32 pitch32. Instruction10001021 1FFFF688 00000002. Descriptor80404802 9085080A 0003E01F 00A80400 00000140 90851A00. Archived matching crash alongside log.

Pinned Mesa a2xx.xml sq_tex_filter identifies1 as bilinear; MIP1 requests filtering across mip levels rather than BASEMAP2. Tool decode of state4/5 gives MIP_MIN0, MIP_MAX5, PACKED_MIPS1. Format10 is FMT_8_8 (a2xx.xml44), independently unsupported by current Sample whitelist6/4/2/15. Therefore at least two gaps are now evidenced: two-component8-bit format/swizzle handling and packed tiled mip-chain addressing/filtering. Effective mag=min, so mixed min/mag is ruled out for this capture. Do not just change mip1 to basemap: that would conceal mip selection/LOD/packing work. Implement format decoding and mip address model with sampling/LOD integration and boundary tests; exact physical format interpretation remains governed by descriptor swizzle. Current failure precedes texture reads and proves no successful sampled/blended pixel for this draw. Code/media unchanged during this review.

## Packed luminance-alpha mip deliverable

Branch codex/gpu-texture-mips commit582ecb5f, stacked on codex/gpu-bin-replay-experiment checkpointc8498ba4. Existing worktree directory retained so launcher and disposable media paths remain stable. No tests or media committed.

Implemented FMT_8_8 normalized two-byte decoding and captured L,L,L,A swizzle. Added bounded packed mip support for the actual32x32 tiled/pitch32 descriptor, min/max0..5, bilinear min/mag and linear mip filtering, explicit mip page from descriptor. Same-chip driver evidence and exact decompiled passages are in MIP_LAYOUT.md. Sampler tests cover2048 linear/tiled texels, all six levels, fractional levels, clamp to maxLOD, and missing-gradient rejection.

Raster supplies finite-difference gradients from aligned2x2 interpolated helper pixels. Shader swizzles those gradients with texture coordinates; any register ALU/fetch write invalidates them conservatively. Thus direct interpolant coordinates used by captured shader are supported; transformed/dependent texture coordinates remain unsupported for implicit-LOD sampling. Invalid helper interpolation marks gradients unavailable, without rejecting unrelated solid/base-level draws. LOD uses GLES derivative footprint/log2, not hardware-calibrated bit-exact derivative/LOD quantization. Other mip shapes/formats/layouts remain rejected.

Full actual raster/shader/sampler pipeline test using captured12-word pixel shader selects level2 from interpolated coordinates and produces expected RGB565 pixels. Test fixture needed white vertex-color input because actual shader multiplies color by sampled texture. Prior depth/viewport/blend regression suite also passes. Review caught and corrected an unconditional invalid-helper fatal that could affect nontextured draws. Tests uncommitted: ../format88_tests, ../mip_sampling_tests, ../mip_pipeline_tests. Full build and diff checks pass; build logs ../gpu_texture_mips_build.log and ../gpu_texture_mips_build2.log.

Current launcher SHA256: DE69631EA85FA7E6CF0B45731F489A0DB6D79A154B2BEDB5EFA7A17F18117C7F. Navigation runtime has not yet been rerun for this deliverable. Use existing run.ps1 -LogUnknown. Earlier BIN diagnostic skips remain active in that mode, so visual success cannot establish full BIN semantics. Baseline media, provisioning, registry and guest behavior untouched.

## User run23:01:27: resolve destination swap

navigation_20260906_230127.log now proceeds through many more BIN draws after RESET at152.871530s, then halts153.149169s: resolve clear/sample/format/tiling value0003C128. Matching crash archived. Latest screenshot slot2 shows Home with current-road text (The American Rd), not a completed map.

This logged value is RB_COPY_DEST_INFO(231B), despite local variable name copy and broad error text. Tool decode using Mesa a2xx.xml1582-1594: endian0, linear1, format2(RGB565), swap1, write mask15; destination dither bits zero. Current guard unconditionally rejects destination swap!=0. Downstream target_info already maps copy swap bits to normal color swap and pack code swaps R/B, suggesting a bounded resolve-swap path can reuse existing conversion. Still need verify source RB_COLOR_INFO and RB_COPY_CONTROL, since this compound guard can reject those too; logged DEST_INFO alone does not prove which other conditions pass. Next implementation should capture/control these conditions and test source-to-destination channel order and masks without blindly relaxing entire guard. Texture-filter failure does not recur, but logs alone do not establish bit-exact mip sampling or final presentation correctness. No renderer/media changes during this review.

## Resolve destination swap delivered

Branch codex/gpu-resolve-destination-swap commit3c645ecc, stacked on codex/gpu-texture-mips582ecb5f. Narrowed destination SWAP guard from zero-only to0/1. Existing resolve conversion already unpacks unswapped source color, applies destination red/blue swap and corresponding mask permutation, then packs target. Source swaps, destination modes2/3, nonzero sample/clear control, endian modes, tiled destinations, mismatched source/destination formats and other prior restrictions remain rejected.

Uncommitted test ../resolve_swap_tests compiles actual raster/memory implementation. RGB565 source with distinct R/G/B validates both swaps across all16 masks, offset destinations, unchanged source GMEM and uncovered destination pixels. Negative sample/clear, tiled destination, mismatched format and endian settings reject with destination and GMEM unchanged. MSVC /W4 /WX tests pass, full build succeeds (../gpu_resolve_swap_build.log), diff check passes. Only renderer source committed; no tests or media committed.

Updated launcher executable SHA256: E5C377EB1C4C77B3A0EE2FD5F73C28EBEE729C2CEF3338F747CFC0677D67332F. Existing run.ps1 -LogUnknown selects it. This implements destination swap admission; if another term of the compound resolve guard also fails in the actual workload, that remains to be captured separately. Navigation runtime/map presentation not yet validated for this executable. Baseline media/provisioning unchanged.

## Repeated resolve rejection23:47:03

navigation_20260906_234703.log confirms same broad rejection at93.563185s, after last BIN record923256B8. Crash archived alongside log. Existing executable hash matches launcher manifest (E5C377EB1C4C77B3A0EE2FD5F73C28EBEE729C2CEF3338F747CFC0677D67332F). Destination3C128 passes the new swap0/1 guard; its logged value does not supply COPY_CONTROL or source COLOR_INFO, so those remaining conditions cannot be diagnosed from it.

Commit954676f9 on resolve branch splits unchanged compound guard into precise reasons and logs COPY_CONTROL, source/destination info, offset, surface, destination base/pitch, depth-clear value. No additional acceptance or rendering changes. Resolve positive/negative regression checks pass. Build ../gpu_resolve_reason_build.log succeeds, diff check passes. Launcher hash updated: 1DAB6DB5EC491C1FBA7752DD48BA7C57F3355E995493603A626CFD196AD68287. Tests remain uncommitted. Next reproduction should identify the actual remaining condition directly; baseline media untouched.

## Resolve source swap identified23:50:40

navigation_20260906_235040.log and matching archived crash explicitly identify resolve source swap. COPY_CONTROL=0, source COLOR_INFO=202, DEST_INFO=3C128, offset0, surface100, destination93693000, dest pitch register19, depth clear0. Tool decode: RGB565 source swap1, destination swap1, destination pitch800 pixels. Thus destination swap is accepted; the remaining guard is source swap. No sample/clear or format conversion issue in this captured state.

Required correction: decode GMEM source storage through its R/B swap into logical color before applying destination swap and destination write masks. For source1/destination1 and full mask, the swaps cancel, preserving packed pixel channel order; applying destination swap alone would incorrectly reverse channels. Test all supported source/destination0/1 combinations, distinct channel values, masks and source preservation. Source swap2/3 remain separate unsupported modes. No renderer/media changes during this log review.

## Resolve source swap delivered

Branch codex/gpu-resolve-source-swap commit1f060a4d stacked on resolve-destination-swap954676f9. Source swap0/1 admitted; decode GMEM R/B order into logical color before existing destination swap/packing. Thus captured source1/destination1 preserves channel placement for full-mask resolve. Other guards remain. Tests in ../resolve_source_swap_tests are uncommitted: all four source/destination combinations x16 masks with distinct RGB565 channels, unchanged GMEM and uncovered pixels, destination offsets and retained negative guard coverage pass. Full build ../gpu_resolve_source_swap_build.log succeeds and diff check passes.

Launcher executable SHA256 updated: 4548F3F706CA505C97E7822A9493D5DAB82FFB259ACC68CAB2ED23FD4E66B2BB. Existing run.ps1 -LogUnknown selects the new binary. Navigation runtime not yet validated; no baseline media/provisioning changes. No tests or logs committed.

## User run23:56:36: second-tile mip boundary

navigation_20260906_235636.log:8382 executes RESET helper for bounds09/09; line9519 replays it for bounds11/11. Source-swap resolve rejection does not recur. This is evidence of progressing to another tile replay, though no explicit resolve-completion/pixel comparison exists. At88.409607s Sample halts unsupported mip layout/LOD controls, slot0 state5=93DA8A00. Last BIN packet922EA410 count90 bounds11/11. Matching crash archived.

Tool decode state5 low12=A00 (same allowed packed2D settings), mip page93DA8000. Address change alone is permitted and cannot explain this rejection. Remaining possible failing terms are tiled flag, format, dimensions/pitch, level limits/state4, mag filter or instruction LOD controls; these are not included in this failure log. Existing descriptor diagnostic is only wired to the earlier filter rejection. Next change should reuse complete descriptor diagnostics on every texture failure after descriptor load, with precise reason, to avoid another ambiguous one-word report. Do not assume this is merely another size. No code/media changes during log review.

## Shared texture rejection diagnostics

Branch codex/gpu-texture-rejection-diagnostics commitf8f725ac, stacked on source-swap1f060a4d. Moved descriptor/instruction capture to Sample's shared local failure path: all local texture rejections now emit TEXTURE-REJECT with reason/value, slot/MMU, all instruction words, all six descriptor registers or explicit absent markers, coordinate bits, available gradient bits, and resolved filter modes when descriptor word3 exists. Invalid slots avoid out-of-range descriptor queries. Failures raised inside lower-level memory services are not intercepted by this local handler.

Split mip compound guard into exact layout, format, dimensions, pitch, levels/LOD state, packing, spatial-filter and instruction-LOD reasons. Acceptance conditions unchanged. Removed duplicated filter-only dump. Existing diagnostics environment controls output.

Uncommitted ../texture_rejection_tests verifies filter capture, specific mip-dimensions reason/full descriptor, and complete capture despite missing descriptor word; inherited raster/viewport/blend checks pass. Full build ../gpu_texture_rejection_build.log and diff check pass. Launcher executable SHA256: 2D88C4153C5FEEC54DE02260360666B85B281148370FB819B23EBA5F904E21D5. Use same run.ps1 -LogUnknown for next Navigation reproduction. No sampling semantics, media, provisioning or baseline changes.

## Complete larger-mip capture2026-09-07 00:02:21

navigation_20260907_000221.log:9497-9511 rejects mip dimensions at87.943832s. Descriptor84004802 93D4D80A 003FE1FF 00A80400 00000240 93DCDA00; instruction10000001 1FFFF688 00000002. Tool decode confirms tiled512x512 FMT_8_8 pitch512, min/max mip0/9, packed tail, mag/min/mip1. Gradients are present and logged. Thus the precise gap is the bounded32x32 layout, not format, missing gradients or different filter selection.

Next extension: general square power-of-two chain layout using same-chip rb_init_tile_info: separately allocated aligned levels down to packed16x16 tail, level-specific pitch and explicit mip-base addressing. Current fixed32 pitch/origin table and LOD clamp5 must both generalize; changing size guard alone is incorrect. Complete effective state is now captured, so no further reproduction is needed to identify the requested layout. Archived matching crash. No code/media changes during review.

## Square power-of-two mip chains implemented

New stacked branch codex/gpu-square-mip-chains on texture-rejection-diagnosticsf8f725ac. Generalized FMT_8_8 square power-of-two chains >=32 with pitch=width, complete min0..log2(width) mip range, unchanged packed-tail/LOD/filter controls. Per-level pitch halves to minimum32. Each non-tail allocation is rounded4096; offsets accumulate from explicit mip pointer for levels>=1. Packed tail begins at16x16 with relative offsets derived by the existing same-chip routine. Address accumulation is64-bit with overflow rejection before tiled-address conversion. Existing32 chain retained.

Independent audit from rb_init_tile_info E7AA8 confirms512 levels1..9 offsets relative mip pointer:0,20000,28000,2A000,2B000,2B000,2B000,2B000,2B000; pitches256,128,64,32,32,32,32,32,32. Logical32 level rounds2048 to4096 bytes before tail. Tail origins16/0,8/0,4/0,0/8,0/4. Source passages mip_init.txt205-223,289-293,329/345,365-387,475-495,535-557.

Tests ../mip512_tests (uncommitted) use independently tabulated level offsets and deliberately noncontiguous base/mip regions: all ten levels, fractionalLOD including tail boundary, maxLOD clamp and previous32 texture checks pass. Existing actual raster/shader/sampler and depth/blend/viewport suite ../mip_pipeline_tests also passes. Full build ../gpu_square_mips_build.log and diff check pass. No tests or media committed.

Launcher executable SHA256 updated: 021AAF85C4D085F9F8896EE5F68A08988027EE97D75D315C65CE7256196FFB96. Navigation runtime not yet validated for this extension. Nonsquare chains, non-power-of-two/padded-pitch layouts, other mip formats and shader-modified coordinate gradients remain outside supported scope. No baseline/provisioning changes.

## Run00:09:14: clip-volume boundary

navigation_20260907_000914.log records RESET replay bounds09/09 at86.630135s,11/11 at87.025189s,19/19 at87.543789s, then clip-plane intersection at87.656335s. Texture dimension rejection does not recur; progression reaches a third distinct tile. Last BIN record922AA520 count20. Crash archived.

Raster.cpp reports vertex index0 as value00000000. Guard tests abs(x),abs(y),abs(z)>clip_limit with clipping enabled (clip register0), excluding B00 window-space; limit is1 for30F otherwise W. This is unsupported geometric clipping admission, not a zero register value. Actual vertex values are not logged at this failure, so neither which plane nor partially versus fully outside primitive is known. General clipping requires clipping primitive edges in homogeneous coordinates and correctly interpolating outputs before rasterization; cannot simply clamp positions or drop whole triangles. Source vertex evidence needed for exact workload classification; pixel verification needed for boundary artifacts. Latest saved frame shows Navigation controls and current-road text along the bottom, with the map area black. No code/media changes during review.

## Clip implementation source model (2026-09-07)

The next deliverable is stacked as codex/gpu-homogeneous-clipping on cecc6b4a. The observed guard in run00:09:14 rejects any original vertex beyond the enabled symmetric clip volume; it currently performs no edge clipping. This establishes a missing operation, without identifying which plane that workload crosses.

Primary specification: https://registry.khronos.org/OpenGL/specs/es/2.0/es_full_spec_2.0.pdf sections2.13/2.13.1, printed45-47. Clip coordinates obey -W<=X,Y,Z<=W. Clipped triangle edges form a connected polygon; new varyings use the same homogeneous edge interpolation parameter before perspective division. Download saved under references/gpu_research_20260905/es_full_spec_2.0.pdf; printed46 equations visually checked in clipping_spec.png.

For disabled perspective correction, https://registry.khronos.org/OpenGL/extensions/EXT/EXT_gpu_shader4.txt issue10 lines2139-2156 gives the screen-space interpolation fraction t'=t*W1/(t*W1+(1-t)*W2). The exact expression appears as proposed clarification; the normative requirement is screen-linear varying interpolation. This is mathematical interpolation evidence, not a claim that i.MX51 supports that extension. Existing PA_SU_SC_MODE_CNTL.PERSP_CORR_DIS behavior is the applicable CERF path. Cached source retained next to the GLES PDF.

Validation must cover all six clip planes, full rejection, fan edge coverage, winding, smooth and nonperspective varying interpolation, preservation of existing constant-depth behavior, and failure-before-write across all pieces of an original triangle. New vertices must not execute vertex shaders or repeat their memory exports. Mixed/nonpositive W remains separately diagnosed until its clipping path is implemented.

## Homogeneous clipping delivered

Branch codex/gpu-homogeneous-clipping commit092032c2 stacked directly on square-mip-chainscecc6b4a. Six-plane clipping now constructs the visible polygon for finite positive-W vertices, interpolates position and common exported varyings, and triangulates with preserved winding. PERSP_CORR_DIS uses the screen-linear clipping fraction. Window-space/clip-disabled handling is preserved. Original positions remain the input for the existing constant-depth validation, avoiding extra float-generated Z/W error without relaxing that check.

All clipped pieces share deferred color/depth writes and binding metadata. The public triangle operation commits only after every piece succeeds. No shader replay or fabricated memory exports are introduced. Diagnostic [CLIP-DRAW] completion logs polygon size, generated triangle count and staged writes; unsupported clipping logs original position bits and clip/VTE/raster state. DEPTH-DRAW captures original depth positions.

Uncommitted ../clipping_tests/result.log records ten passing groups: partial/full rejection on every plane, reversed winding, culling, alpha blending, smooth and screen-linear unequal-W interpolation against an unclipped scissored reference, original constant depth, clip disable, bad W/mode captures, shader rejection, multi-plane1024-pixel coverage with exactly1024 staged writes,30F equivalence, and retained uncommitted writes after a subsequent internal raster call fails. Existing ../mip_pipeline_tests, ../resolve_source_swap_tests and ../mip512_tests also pass. Full build ../gpu_clipping_build.log and diff check pass. Source460lines; only renderer/header committed.

Precision caveat: a varying fixture landing exactly on an RGB565 rounding tie showed one pixel differing by one channel LSB between clipped and unclipped host-float interpolation. The away-from-tie fixture matches exactly. This implementation is not hardware-bit-exact arithmetic proof. Nonpositive/mixed W, additional clip controls and nonconstant depth remain explicit unsupported cases.

Launcher SHA256 updated: D43E4F4915E6075405AB082B3B9FB3CAFE0CA9AD0D285905122F467EE1BF705F. Same run.ps1 -LogUnknown launches this build. No new Navigation runtime or map visual validation performed in this implementation turn; next user Home-to-Navigation run should show CLIP-DRAW completion and reveal any later unsupported path. Baseline media and provisioning unchanged; tests/logs remain outside git.

## Run01:30:57: clipping passes, scalar predicate opcode boundary

navigation_20260907_013057.log ends at80.320076s with GPU shader rejected scalar side effects (0x0000001B). Matching crash archived as navigation_20260907_013057.crash.log. GuestPC/LR C101B9C8/C101664C; last BIN packet922A9FF4 count12 bounds1A/1A.

811 CLIP-DRAW completion records,98 with positive staged-write counts. Thus geometric clipping executes and writes output in this workload; the previous clip-plane rejection does not recur. Zero-write records alone do not identify culling/scissor/depth cause. Progress now encounters shader scalar opcode27 (tool-decoded1B), mapped PRED_SETEs in cached Mesa e97ad748 instr-a2xx.h:45. CERF shader.cpp:123 blanket-rejects side-effect opcodes27..39 before scalar write-mask handling. This is a predicate-setting shader instruction boundary, not a CP packet opcode. Current log lacks full rejected instruction/program/stage/operands; exact state transition and downstream predicated execution must be verified before implementation, including zero scalar mask semantics. Opcode-name evidence alone is insufficient for all semantics.

No renderer changes during review. Latest slot30 canvas inspected; visual findings reported with this run. BIN export diagnostic skipping remains enabled, so this does not establish rendering completeness.

## Scalar PRED_SETEs delivered

Branch codex/gpu-scalar-predicate-equal commit43d496cf stacked on clipping092032c2. Opcode27 (hex1B) consumes decoded source3.W and sets predicate to equality with floating zero. Scalar result is0 when equal,1 otherwise, and updates the existing previous-scalar value. Predicate/result computation occurs even when scalar destination mask is0; register writes still honor the mask. Existing instruction predication gates the operation before side effects. Other scalar side-effect opcodes28..39 remain explicit rejections.

Evidence: same-chip NXP yamato_enum.h:850 names PRED_SETEs=27; cached Mesa ir2_nir.c:959-1028 emits unary predicates for branches and consumes the inverse scalar result for inversion/nesting. Mesa has_side_effects preserves predicate operations irrespective of live GPR outputs: https://chromium.googlesource.com/chromiumos/third_party/mesa/+/refs/heads/stabilize-13982.70.B-chromeos-amd/src/gallium/drivers/freedreno/a2xx/ir2_ra.c lines30-51,109-110 (cached references/gpu_research_20260905/mesa_ir2_ra.c). Related-architecture corroboration: https://github.com/xenia-project/xenia/blob/master/src/xenia/gpu/ucode.h lines1096-1105 specifies inverse scalar result;1267-1269 specifies previous-scalar update independent of output writes (cached xenia_ucode.h). This last detail is model-derived, not a physical i.MX51 measurement. Public ATI R400 exhibit corroborates inverse result but is an ancestor simulator, not proof of all Yamato behavior; no exhibit code copied.

Uncommitted ../pred_equal_tests/test.cpp and run.cmd pass248 scenarios, /W4 /WX: positive/negative zero, nonzero, infinities,NaN, masks0..15, swizzle/modifiers, predicate gating, previous-scalar consumption, actual Run with predicated following ALUs, and retained opcode28 rejection. Existing clipping_tests and mip_pipeline_tests pass. Full build ../gpu_pred_equal_build.log and diff check pass. Only shader.cpp committed; no media/provisioning changes.

Launcher hash updated to 526B99B87C26DB5BBC478D380E6A2F55EB178112FBAE4739DE77553AF35C84A5; same run.ps1 -LogUnknown command selects the new build. Navigation runtime remains to be rerun; no claim of completed map rendering or full predicate-stack/conditional-control support.

## 2026-09-07 opcode-family completion

Navigation log navigation_20260907_101127.log halts at t+135.615473 on vector opcode 0x19 (KILLGTv). Crash tail archived alongside the run. This is a shader discard instruction, distinct from PM4 command opcodes. New work stays on codex/gpu-shader-side-effects, leaving the four published review PRs unchanged.

Family audits: ../gpu_opcode_completion/ALU_SOURCES.md and ../gpu_opcode_completion/CF_FETCH_SOURCES.md. Immediate implementation covers grounded predicate/discard and ordinary arithmetic families; address-producing instructions, special CONST operands, loops/calls, texture LOD and gradient queries require their complete data paths and documented encoding. Reserved encodings remain errors. Xenia provides a mathematical model, not proof of exact i.MX51 floating-point precision.

Delivered commit 057d6b2e on codex/gpu-shader-side-effects: predicate/discard families, scalar MUL_PREV2/comparisons/log clamp/reciprocal variants/sin/cos and vector MAX4/DST. Pixel discard is evaluated even with zero destination mask. Vertex kill and simultaneous predicate writes remain explicit unsupported cases. Ordinary zero-mask scalar previous-result semantics remain unchanged pending encoding qualification.

Validation: Release Win32 CERF build passed; tmp/gpu_opcode_completion/tests/result.log records 2550 passing scenarios including real raster color/depth discard checks. Tests remain uncommitted. Launcher executable.sha256 refreshed. No interactive Navigation rerun performed in this batch; physical i.MX51 precision equivalence is not established. Review PRs 1-4 unchanged.

## Navigation 20260907_103440

Run with opcode-family build halts at t+95.049042: GPU raster unsupported resolve row bounds value=00000320. This value is destination pitch 800 pixels, not an opcode. Code guard raster.cpp:337 rejects right+offset_x > target_pitch, where right is clipped source-space triangle bound and offset_x comes from RB_COPY_DEST_OFFSET. Last BIN packet 0x922BA7B4, count3. Crash archived alongside log. The existing message does not capture right, offset_x, source pitch, or resolve registers, so it cannot distinguish legitimate destination overflow from incorrect offset interpretation/window coordinate conversion. Do not remove the bound check or clamp blindly. Next evidence needed: failing triangle transformed bounds, scissor/window offsets, RB_COPY_DEST_OFFSET/PITCH/BASE and source surface; correlate with same-chip resolve helper. No new shader opcode rejection in this crash.

Resolve bounds follow-up: added failure-only bounds/register/transformed-vertex capture to diagnostic worktree, uncommitted. Release build and diff check passed; launcher hash refreshed. Same-chip NXP gsl_drawctxt.c lines787-796 calculates COPY_DEST_OFFSET as the pixel remainder after 4KiB base alignment, which need not remain within a logical row. Primary source: https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c . This is evidence that the current row-crossing guard may reject valid linear destination addresses. Need observed offset/bounds from reproduced draw before attributing this failure; existing checked WriteSpan remains necessary. Published PRs untouched.

## Navigation 20260907_104408: confirmed linear-offset guard error

Halt t+102.286515, same row-bounds rejection as prior run (later timing alone is not progress). Capture: resolve=1, source bounds0,0..256,128 source pitch256 destination pitch800 offset768,0 base93693000 source_info202 copy_info3C128. The offset plus width is1024; this is a valid linear page-relative address calculation, not proof of exceeding a destination allocation. Same-chip NXP gsl_drawctxt.c:787-800 explicitly aligns base to4096 and places pixel remainder in COPY_DEST_OFFSET.

Removed only invalid row restriction on codex/gpu-resolve-linear-offset; original source pitch and checked destination WriteSpan validation retained. Failure-only capture removed from implementation diff. Tests remain external/uncommitted. Crash archived navigation_20260907_104408.crash.log. PRs unchanged.

Delivered 19bd88f5. Release Win32 build passed. Existing resolve source/destination swap+mask suite passed; new tmp/resolve_offset_tests verifies captured RGB565 layout, every written/padding pixel, offset_y3 and checked-span rejection before writes (262171 assertions). Tests uncommitted. Launcher hash updated to built fix. User Home/Navigation interaction is required for next runtime validation; no claim this resolves all Navigation rendering gaps.

## Navigation 20260907_104938: map reported visible, varying depth reached

User reports map visible approximately half a second. This is user-observed visual progress, not a claim of complete rendering. Archived crash and last live_state image alongside log. New halt at t+93.999050: nonconstant or out-of-range depth value3F5195BA (about0.8186909, in range). Position exports differ in z/w; existing constant-depth guard is now the reached limitation. Viewport ZSCALE/ZOFFSET both3EFFFF00. Implement screen-linear transformed depth interpolation with existing depth16 quantization; clip-generated vertices must participate correctly. Physical interpolator bitprecision remains unmeasured.

Decoded captured viewport depths:0.820869747969508,0.818690898923562,0.821102967280849. All finite/inrange; confirms nonconstant branch of combined rejection. Archived live_state shows Navigation controls/current road text with blank map region, not the user-observed transient map. Khronos GLES2.0.25 section3.5.1 supplies screen-linear window depth model; exact native interpolation precision remains open.

Delivered varying-depth implementation ad6c1bfd on codex/gpu-varying-depth. Uses clipped vertices and screen-linear window depth before perspective-correct varying weights; retains exact constant-depth transformation, native-derived quantization and staged/discard ordering. Release build passed; tmp/varying_depth_tests passes18752 pixel checks plus65536-code constant regression/precision/snapshot tests. Tests uncommitted. Launcher hash updated; no new interactive run claimed. Four published PRs unchanged.

## Navigation 20260907_105926: visible map and RGBA mipchain

User screenshot preserved as navigation_20260907_105926.user.png confirms roads, labels, area fills and Navigation overlay visible. Crash archived. Halt t+118.136837 GPU texture mip format. Captured slot0 descriptor81004802 93E79806 000FE07F 00A80D10 000001C0 93E89A00: tiled128x128 pitch128 format6 RGBA8888; mag/min/mip1, gradients present. Fetch10001001 1FFFF688 00000002. Current sampler accepts format6 at base level but restricts mipchains to format10. Follow same-chip rb_init_tile_info byte-dependent allocation/tail proof before extension. Log reports5449 dropped lines, so it is not a complete execution trace, but the full texture rejection block is present.

Delivered b8d462bf on codex/gpu-rgba-mips: allows format6 using existing byte-dependent allocation/tiling and RGBA decoding. Same-chip proof recorded MIP_LAYOUT.md. Release build and prior8_8 mip regression pass; tmp/rgba_mip_tests passes1487288 component/guard checks for128/512 fullchains/filtering/bounds/padding. Allocation offsets independently specified; tiling permutation reused existing source-verified production helper, so this is not new hardware proof of permutation. Tests uncommitted. Launcher hash refreshed; published PRs unchanged. Manual Navigation repeat remains runtime acceptance step.

## Navigation 20260907_110813 stability observation

User reports stable map rendering without crash after RGBA mip fix. Log inspected while being written: no final exit status established. GPU-INCOMPLETE entries still report skipped unmodeled BIN memory-export draws under diagnostic mode, so this is visible runtime progress, not full graphics correctness or strict-mode acceptance. Preserve distinction for PR validation.
