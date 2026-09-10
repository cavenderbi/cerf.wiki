> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_reset_fix_20260909/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Navigation BIN reset fix verification — 2026-09-09

Worktree: `D:/Repositories/cerf/tmp/ilp_worktrees/gpu-faceness-reset`, branch `imx51-gpu-additions`, based on `c9ea17c5`.

The reported `tmp/ilp_gps_final.log` ends at 94.002754 s with `GPU draw unsupported bin faceness reset (value 0x0000000080000003)` as Navigation resumes the map. The root `cerf.crash.log` is an older August 20 crash and was not used as evidence of this run's GPU state. Earlier September 6 captures independently identify the same reset helper and following non-face BIN sequence; the September 9 log alone does not dump the packet's full operands.

Implementation and remaining hardware limits are documented in the worktree's `docs/gpu_bin_draws.md`. Source changes admit the reset-only non-face subset, execute bounded triangle-list XY visibility, cull before vertex processing, and reject face producers/consumers before memory or raster side effects across shader and C2D entry paths. General faceness behavior remains unsupported.

## Checks

- `generate.py` creates `frontend.cpp`, which includes the actual production Draw, Packet, Memory, Context and GPU dispatch code. Shader/raster recording adapters isolate frontend decisions. `run.cmd` passes with MSVC Win32 C++20 `/W4 /WX`.
- 32 repeated copies of the reported reset/helper form preserve all mapped RAM outside the command buffer, with zero shader/raster calls. The checks also cover 12 existing physical bin triplets, inclusive bounds, separate draw byte offsets, original generated invocation indices after culling, late unsupported bin bytes before shader work, malformed fields/index extents, face guards, export rejection and Draw snapshot continuation.
- `baseline.cmd` builds the same reproducer against the unchanged root GPU sources. The corrected baseline build succeeds and the executable exits 1 with the exact reported faceness-reset error (`baseline.log`). The initial attempt mixed headers from two source trees and did not compile; that setup error was corrected before obtaining the actual failing regression.
- `generate_pixels.py` creates `pixels.cpp`. `pixels.cmd` includes actual Draw and Raster code with a controlled shader adapter: admitted BIN pixels equal ordinary DRAW_INDX pixels, fully culled draws preserve the entire destination and invoke no shader, and the actual C2D copy passes with face controls disabled. Enabling a face writer rejects before copying. `pixels.log` records the passing run. Initial linkage omitted the tiling translation unit; adding that existing source fixed the test setup.
- An optional replay of the old `live_gpu.state` snapshot failed its reader check before executing any draw. That fixture does not contain the complete state expected by the current renderer, so it is not counted as a passing runtime or pixel test. No production snapshot changes were made to accommodate it.

Tests, generators and logs stay ignored and uncommitted. No emulator/device run, physical probe, media write or Navigation visual acceptance test was performed for this fix. Full Release build result and commit are recorded below when complete.

Completed: full production Release Win32 solution build passed (build.log, exit 0). Commit a7195245 on imx51-gpu-additions contains only the two renderer source files and docs/gpu_bin_draws.md. The root sync2-ilp-signals checkout and its pre-existing changes were preserved.
