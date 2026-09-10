> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/tiled_texture_delivery.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Tiled 2D texture sampling deliverable

Branch `codex/gpu-tiled-textures`, stacked directly on `codex/gpu-window-space-draws` (`2f7d2fa4`). Worktree `tmp/gpu_worktrees/tiled-textures`. Production scope: shared 2D address arithmetic and texture sampler integration. Tests and research remain uncommitted.

## Evidence

- `selector_findings.md`: ordinary 2D constructor selects the zero-selector address branch; captured hardware descriptor independently identifies 2D tiled512x512.
- `readback_research_findings.md`: exact guest CPU read/write address helper, verified against original ARM instructions.
- `renderboy_format_findings.md`: GLES caller establishes RGBA4444 high-to-low component order for captured format0/swap3. Existing texture swizzle3,2,1,0 already implements this order.

## Validation

MSVC14.44 /W4 /WX production-source fixture `tmp/texture_tests/run.cmd` in delivery worktree passes:

- 7500 original-ARM address goldens; 3000 actual Sample calls across supported 1/2/4-byte tiled elements.
- All 262144 captured 512x512 Navigation texture pixels compared against original-ARM-derived addressing and established RGBA unpacking.
- 384 nearest/bilinear, repeat/mirror/clamp comparisons against matching linear textures at texture and tile boundaries.
- Unmapped tile holes and 32-bit overflow rejected; 3D and zero pitch remain rejected.

`tmp/texture_tests/captured_sampler.png` was visually inspected and matches the independently reconstructed glyph texture. This is a texture-sampling fixture, not a native Navigation screen. No register edits or guest changes were used to claim full-draw success. Native Navigation remains blocked independently by tiled target writes and dithering.

Full MSVC14.44 Win32 dev emulator build passed (exit0). Log: `tmp/gpu_draws/tiled_textures_build.log`. Production-only commit `12b4c997` contains three files, 30 insertions and four deletions. Its parent is exactly window-space commit `2f7d2fa4`. No test files were committed.
