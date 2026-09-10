> Reference snapshot. Imported 2026-09-10 from `docs/gpu_bin_draws.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Binned draws without a face stream

Navigation submits a `DRAW_INDX_BIN` null helper with size/control `0x80000003` before replaying geometry into tiles. Bits 23:0 describe the bin extent, bit 30 requests faceness fetch, and bit 31 requests faceness reset. Treating the reset bit as unsupported prevented the map draw sequence from starting.

CERF supports the subset with no face-stream producer or consumer. It rejects `FACE_WRITE_ENABLE`, clamped/zero-area face modifiers, faceness fetch, and faceness cull selectors before shader exports or any degenerate/empty-draw return. The C2D shortcut also rejects face controls before writing pixels. Effective registers are checked at draw time, including after context loads and snapshot restores. `FACE_KILL_ENABLE` alone remains supported by the shader frontend for binning passes; it suppresses raster work without producing a face stream.

Within this subset, reset has no modeled observable effect and needs no saved cursor. This is a restricted model, **not a general implementation of hardware RESET/FETCH sequencing**. Existing physical reset-only captures preserve the observed face allocation; the exact hidden cursor behavior and cache visibility remain unresolved. Adding any face consumer or producer requires implementing and saving that state first. Faceness flush remains unsupported.

The indexed triangle-list null helper with three identical indices is culled before shader execution. NXP uses this form to occupy the VGT DMA FIFO without configuring a shader. Packet framing, index extent and alignment, bin extent and address checks still run first.

Ordinary triangle-list and triangle-strip BIN draws use inclusive overlap of the three per-vertex X/Y bin coordinates with `VGT_CURRENT_BIN_ID_MIN/MAX`. Strips advance one vertex per triangle and retain their original alternating winding even when intervening triangles are culled. Shared vertices execute if any visible triangle needs them. The supported encoding has three X bits, three Y bits, Z code 1 and zero guard masks. Other Z codes, guard masks, reversed bounds and incomplete lists remain unsupported. The entire bin range is validated before execution, and vertices used only by culled triangles do not invoke the shader. BIN replay shaders with memory exports are rejected before those exports or pixels are applied.

## Evidence

- NXP Linux `a1638da9d9fda588979360b33390cf612a256829`: [VGT_BIN_SIZE and draw initiator](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2180-L2292), [face controls](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L356-L401), and [null-draw MMU workaround](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_yamato.c#L275-L304).
- Mesa `e97ad7482b2af1f69176d4af43a26a44c70cdac8`, [fd2_gmem.c](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_gmem.c), lines 609–630: X/Y bin quantization and constant Z.
- NXP's same revision, `yamato_enum.h:202`, encodes `DI_PT_TRISTRIP=6`. Mesa's same revision, `fd2_draw.c:124–130`, forwards the primitive type with visibility enabled. Strip culling uses consecutive vertex triplets and the existing ordinary-draw winding rule; the physical list captures do not independently measure strip precision.
- Original Ford SYNC 2 `librenderboy.dll`, SHA256 `e10140b08f7c9a43b049f35982a22e1e87850120e6b9acc5a1d9eabeca154949`: helper `0x41CD160C`, reset bookkeeping `0x41CD1660–168C`, subsequent ordinary draws `0x41CD34BC–3538` and `0x41CD2D4C–2DC0`.
- Navigation capture from 2026-09-06 14:14: helper indices 0/0/0, `PA_SU_SC_MODE_CNTL=0x00890000`, face-data address zero, followed by three ordinary BIN draws with FETCH and faceness selector clear.
- Physical SYNC 2 capture `RUN_20260906_174030_00/B023_00`, cases 6/9/10: 12 bin-byte triangle/tile comparisons. These support the bounded overlap model, not a complete hardware precision or rendering-equivalence claim.

Regression checks remain outside the committed source tree. They cover the reported reset helper, the physical bin triplets, culling before shader execution, malformed fields and spans, rejection before face/export side effects, and snapshot continuation. Full Navigation rendering still requires runtime validation.
