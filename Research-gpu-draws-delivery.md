> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/delivery.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Native GPU draw implementation — work in progress

## Physical-readback follow-up

`codex/gpu-window-space-draws` adds commit `2f7d2fa4` directly atop `codex/gpu-color-formats` (`1d2cf25a`). It enables normal color draws using VTE=0xB00 with unit W and clipping disabled, reusing the existing XY viewport-bypass path. NXP gsl_drawctxt.c build_sys2gmem_cmds, lines960–989, explicitly emits this VTE state with mode4. Unsupported clipping and nonunit W remain explicit failures.

Uncommitted production-source tests in `tmp/gpu_worktrees/window-space/tmp/raster_tests` compile with MSVC14.44 /W4 /WX. Tests exercise viewport-register bypass, affine interpolation, window offset, rejected nonunit W/nonfinite/clipping/coordinate-range inputs without target writes, 384000 exact captured-texture pixels through the actual pixel shader, and 32768 GMEM pixels through save/restore and offset resolve. `window_space_color.png` shows the synthetic quad before the intentional resolve overlay; it is not a native guest screenshot.

The physical observations and probe limitations are recorded in `physical_20260905_173854/findings.md`. This milestone does not resolve the separate captured Navigation VTE30F/tiled-target/swap3/dither blockers.

Full MSVC14.44 Release/Win32 dev emulator build completed successfully for this milestone; log: `window_space_build.log`. No native navigation screenshot comparison was performed for this commit.

History update: the GPU task branches now share one stack rooted at `main`. `codex/gpu-validation` and `codex/gpu-draw-integration` point to the color-formats stage, without watchdog or USB/media ancestry. The commit IDs in the original table below are historical and retained only for evidence traceability; use current branch tips for implementation work. The root checkout and original device images are preserved.

| Deliverable | Branch | Commit |
|---|---|---|
| Context constant/register shadow load and restore | codex/gpu-context-shadow | d2652467 |
| Captured A2XX shader instruction execution | codex/gpu-shader-execution | d17f0d4e |
| Triangle rasterization and texture sampling | codex/gpu-raster-output | 38ea510f, 2d8cf200 |
| Instruction images and native indexed draw frontend | codex/gpu-draw-frontend | 3693f3c3 |

These implement bounded real operations, not a complete GPU. Unsupported modes halt explicitly. The legacy four-vertex full-surface blit remains separately routed; replacing it is still necessary for general draw correctness.

## Evidence obtained

- Production-source context tests: load/shadow of register, ALU and texture banks; context A/B/A; force mismatch; disable and re-enable; malformed/range failures; peripheral save/restore preserves all three banks. MSVC 14.44 /W4 /WX passed.
- Actual captured navigation vertex shader (132 words) executed for all six indexed vertices. Position exports match an independent matrix calculation; memory exports retain actual descriptor and bin coordinates. See shader_checks.log and native_vertex_golden.json.
- Actual captured pixel shader (12 words) with actual captured texture, synthetic quad geometry, real interpolation/sampler/output pipeline reproduces all 384,000 independently expected pixels. This demonstrates pipeline pixel correctness for that fixture, not native navigation completion. See raster worktree tmp/raster_tests/captured_texture_raster.png.
- Native prepass has FACE_KILL_ENABLE, actual vertex memory exports, and GMEM state incompatible with ordinary full-screen raster. Pinned Mesa fd2_emit_state_binning deliberately sets this register to suppress rasterization; NXP variant header agrees on the bit. The implementation executes vertex shaders and memory exports before suppressing fragment work.
- Bin export packing uses Mesa's one-byte-per-vertex bin format and bin register component fields. Exact hardware rounding at sub-byte thresholds remains uncertain; tests cover documented bin ranges and captured coordinates, not hardware pixel-perfect equivalence.
- Full integrated emulator build passed after fixing Windows min/max macro collisions. Native cold validation is in progress.

## Main primary references

- https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c (context shadow ranges, shader load/store/backpatch, GMEM save/restore command sequences)
- https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_emit.c (fd2_emit_state_binning)
- https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/ir2/instr-a2xx.h (instruction fields)
- https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_gmem.c (binning and resolve emission)

Tests and capture probes remain uncommitted. No guest return values, provisioning, registry, USB descriptors or guest events have been changed to affect rendering.
