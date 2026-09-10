> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/depth_stencil_research_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Depth/stencil blocker research — 2026-09-06

## Conclusions

**High confidence:** `RB_DEPTHCONTROL=0x7E` is valid depth state: stencil disabled, depth enabled, depth writes enabled, early depth enabled, comparison ALWAYS. NXP's own i.MX AMD GPU Yamato 2.2 register definitions establish the fields; this does not depend on assuming Xbox/Radeon equivalence. The NXP enum assigns ALWAYS=7.

**Medium confidence:** the failing draw is a depth clear. Mesa's a2xx `clear_state` emits exactly these four fields, hence exactly 0x7E, when clearing depth. Ordinary always-pass depth-writing geometry can use the same state, so the value alone cannot prove a clear. Inspect the captured draw's color mask, vertices, viewport Z scale/offset, attachment, and copy controls before implementation.

**High confidence, code-derived:** removing CERF's guard would silently lose depth semantics. The renderer currently keeps only screen X/Y and inverse W; drops position Z; returns immediately when the color mask is zero; has no depth attachment access/test/write; and its resolve path accepts only a narrow color copy. These are actual implementation dependencies, not merely a missing enum case.

## Exact primary sources

- [NXP Yamato register definitions, pinned a1638da9](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L13402-L13439): RB_DEPTHCONTROL bitfields. Bits0/1/2/3 = stencil/Z/write/early-Z, bits4–6 comparison, bit7 backface, remaining bits stencil functions and operations.
- [NXP enums, same revision](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L1519-L1568): DepthFormatX is 0=16-bit, 1=24/8; comparison functions NEVER, LESS, EQUAL, LEQUAL, GREATER, NOTEQUAL, GEQUAL, ALWAYS. Stencil KEEP/ZERO/REPLACE/INCR_CLAMP/DECR_CLAMP/INVERT/INCR_WRAP/DECR_WRAP.
- [NXP depth attachment and stencil masks](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L13212-L13248): RB_DEPTH_INFO bit0 format, bits12–31 base; stencil ref, compare mask, write mask are 8-bit fields. No independent depth LINEAR bit is defined here. Do not invent one from RB_COLOR_INFO.
- [NXP copy control](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L13543-L13563): depth-clear enable and four-bit clear mask; [RB_DEPTH_CLEAR](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L13650-L13661) is an unexpanded 32-bit value.
- [Mesa fd2_draw.c, pinned e97ad748](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_draw.c#255): lines255–259 emit exact0x7E for depth clear. Lines478–482 pack depth16 or depth24-high/stencil8-low. Lines537–633 distinguish a20x viewport-based clear (ZSCALE=0, ZOFFSET=clear depth) from later a2xx copy-clear controls. **This generation distinction must be retained; later-chip clear handling is not automatically Z430 behavior.** Downloaded read-only source: `D:/Repositories/cerf/tmp/depth_fd2_draw.c`.
- [Mesa fd2_gmem.c, same revision](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_gmem.c#475): lines475–540 set shared surface pitch and separate depth base; fast clears reinterpret color/depth storage. Lines70–112 and188 show depth/stencil can be stored via color-like GMEM copy. This supports byte-addressed shared storage, not an unrelated host float array detached from GPU memory.
- [NXP context save/restore](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L664): build_gmem2sys_cmds and build_sys2gmem_cmds preserve color/depth/stencil bytes using GMEM copying. Register ranges at599–610 save depth attachment/control/clear state.
- [Mesa a2xx register database](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/registers/adreno/a2xx.xml#1352): Z viewport registers0x2113/0x2114; VTE bit4/5 enables Z scale/offset and bit9 selects Z format. This corroborates NXP, but shader/export precision and storage tiling require separate validation.

NXP and Mesa sources above were inspected from existing SHA-pinned repository reference copies (manifest `tmp/gpu_research_20260905/sources.json`); fd2_draw.c was fetched from the pinned primary repository for this investigation. Web raw NXP fetch failed, but the previously downloaded source is available locally.

## CERF source gaps and bounded work

Current source: `tmp/gpu_worktrees/render-diagnostics/cerf/socs/imx51/imx51_gpu3d_raster.cpp` (diagnostic branch).

1. At69 unconditional nonzero-depth rejection. Replace only after implementing enabled operations; distinguish ignored disabled-field values from active unsupported features.
2. At119 Point lacks Z (assignment137); implement viewport/window-depth transformation respecting VTE bits. Depth interpolation uses screen-space barycentrics of post-divide depth, not the perspective-correct weights subsequently used for varyings. Validate known clear Z and nonunit-W triangles.
3. At161 color_mask==0 early return prevents depth-only draws. Gate on all enabled writes/tests; avoid requiring a color export when shader/color state legally omits one. Shader kill must suppress depth writes in the supported path; do not treat EARLY_Z as permission to commit before a killed fragment without establishing hardware semantics.
4. Add packed depth16/depth24+stencil8 access via existing translated memory/shared GMEM bytes, checked pitch/base/extents and untouched stencil preservation. **Unresolved:** crash attachment type/address and actual depth tiled layout. RB_DEPTH_INFO lacks color's linear bit; cannot simply reuse color's flags or assume a detached linear array.
5. Introduce compare functions and depth-write mask behavior. For0x7E comparison always passes, but writes remain externally observable to subsequent draws. Exact quantization rounding near equality remains unproven; use focused hardware tests, document provisional precision if necessary.
6. Clear support must follow the actual guest path. A normal full-screen constant-Z draw needs normal coverage and depth writes; copy-clear requires RB_COPY_CONTROL/RB_DEPTH_CLEAR semantics separately. Do not special-case0x7E as unconditional full-target clear.
7. Preserve depth bytes across subsequent draws, context save/restore, GMEM color reinterpretation and resolves. CERF's current single GMEM color binding/pitch guard will reject legal reinterpretations; change only once an observed path requires it, with byte-preservation tests.
8. Stencil is **not required by0x7E**. Implement front/back comparison/masks/ops only when subsequent workload evidence requires them; preserve stencil byte during depth-only writes now.

## Evidence to capture next

For the first depth draw and a short command history: RB_DEPTHCONTROL0x2200, DEPTH_INFO0x2002, SURFACE_INFO0x2000, COLOR_INFO0x2001, COLOR_MASK0x2104, MODECONTROL0x2208, VTE0x2206, ZSCALE/OFFSET0x2113/14, copy controls0x2318–1D, stencil refs, raster/clip/scissor; vertex position exports and shader identity; resolved attachment mapping. This distinguishes clear vs geometry, GMEM vs system backing, format, enabled Z transform, and read/write footprint. Do not mutate completion/fence behavior.

## Recommended milestone and validation

First reproduce the captured0x7E draw in a native renderer harness, implement its proven depth attachment path and constant-Z/depth-only writes, then test subsequent LESS/LEQUAL draws against those bytes. Acceptance: clear writes exact expected depth/stencil-preserving bytes within scissors; overlapping triangles pass/fail independent of submission order under LESS; write-disable leaves depth unchanged; killed fragments do not update depth; shared-memory resolve and save/restore retain bytes; unsupported layout/controls still halt before partial updates. Keep tests uncommitted in persistent root tmp storage. Follow with cold Navigation run through the previously failing page transition and paired visual captures. A non-crashing run alone is not rendering correctness.
