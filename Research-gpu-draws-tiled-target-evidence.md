> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/tiled_target_evidence.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Tiled render-target implementation evidence

This deliverable follows `codex/gpu-tiled-textures` and reuses its verified 2D pixel-address calculation. It does not establish a dither equation.

Delivered as commit `12049be1` on `codex/gpu-tiled-targets`, directly parented by `12b4c997`. Only production raster.cpp changed (23 insertions, 11 deletions). Full MSVC14.44 build passed; log `tmp/gpu_draws/tiled_targets_build.log`. No tests committed.

Validation passed: 65536 masked raster pixels against original ARM addresses; 262144 captured Navigation VS/PS/texture pixels in the explicit dither-disabled fixture; 384000 C2D pixels; 32768 GMEM pixels through save/restore/resolve; bad-address triangle atomicity. Detailed fixtures and visual evidence are under `tmp/gpu_worktrees/tiled-targets/tmp/raster_tests/`, specifically `findings.md`, `nav_findings.md`, and `nav_raster.png`. Native Navigation remains unvalidated and its original dither-enabled draw still rejects explicitly.

## Distinguishing GMEM from tiled system memory

Pinned primary source `references/gpu_research_20260905/nxp_common_gsl_yamato.c`, lines36–56, initializes RB_EDRAM_INFO from GMEM size and GPU base:

```
gmem_size = device->gmemspace.sizebytes >> 14;
while (gmem_size >>= 1) edram_value++;
rb_edram_info.f.edram_size = edram_value;
rb_edram_info.f.edram_mapping_mode = 0;
rb_edram_info.f.edram_range = device->gmemspace.gpu_base >> 14;
```

Source: https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_yamato.c#L36

The accompanying enum explicitly defines EDRAMSIZE_128KB=3. Captured Navigation EDRAM_INFO=3 and the physical device's reported GMEM GPU base0/size128KB agree. For this verified configuration the GMEM GPU aperture is [0,131072). Navigation RB_COLOR_INFO base0x93C88000 is outside that aperture. COLOR_LINEAR=0 selects a non-linear layout; it cannot by itself identify the backing memory as GMEM. Other EDRAM configurations must not silently inherit this fixed aperture.

## Applying the address calculation to render targets

`renderboy_format_findings.md` traces a texture-backed surface to render-target format/base encoding in `rb_context_setrendertargets`, and traces the same surface-format index through `glReadPixels` and `rb_surface_read`. The latter reads its backing tiled image through the CPU address helper. `readback_research_findings.md` and `selector_findings.md` prove the address formula and its 2D constructor selection. This is direct evidence from the exact SYNC2 guest driver, not an assumption that a related GPU's layout applies.

## Format0 / swap3

Surface index2 selects GPU format0/swap3. The GLES caller labels it GL_RGBA / GL_UNSIGNED_SHORT_4_4_4_4. Packed component shifts are R12/G8/B4/A0; the original readback loop has been tested for every16-bit input. This establishes component placement, including which stored nibble must be preserved by a disabled RGBA write mask. It does not establish general swap3 semantics for all formats or fractional color quantization thresholds.

## Validation boundary

Use exact four-bit representable colors and original-ARM-derived tiled addresses to validate writes and masks. Preserve existing rounding policy without claiming new evidence for ties. Preserve staged per-triangle writes so an unsupported state, bad shader, or unmapped destination does not partially alter guest memory within that triangle. This is not draw-level rollback: earlier completed triangles remain written if a later triangle fails. Test linear targets and the pre-existing GMEM/resolve/save-state behavior as regressions. Keep Navigation's dither control rejection explicit; a fixture with dither disabled is not a native Navigation completion claim.
