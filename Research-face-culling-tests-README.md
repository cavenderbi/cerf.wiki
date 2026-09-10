> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/face_culling_tests/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# First implementation increment from physical faceness captures

## Ordinary front/back culling

Branch: codex/gpu-face-culling (parent codex/gpu-dither-probe-output).
Production change: accept PA_SU_SC_MODE_CNTL bits 0..2; classify the signed post-viewport triangle area before normalization and suppress the selected face. Existing viewport quantization is retained. No new persistent state is introduced.

Evidence: NXP linux-imx a1638da9 yamato_registers.h PA_SU_SC_MODE_CNTL fields; Khronos OpenGL ES 2.0 polygon rasterization/front-face specification; original physical probe input geometry and captured winding state. Sources are cited in production code. Physical input tests validate assembled triangles rather than claiming that every captured full image matches; the separate second-bin/right-edge readback discrepancy remains open.

Validation retained uncommitted in this folder: 96 culling combinations across viewport formats/windings/Y scales; 72 assembled triangles from all 18 first-run physical input cases; unsupported-mode write guards; depth16 regression including save/reload. Build log is build.log.

Explicit boundaries: no face-buffer producer, FETCH/RESET consumer, fragment gl_FrontFacing, clipping expansion, or exact near-degenerate precision implementation. This change alone does not resolve the Navigation halt. Unsupported modes still reject.

## Reusable validation runner

Branch: codex/gpu-gles2-validation; stack after culling once built.
Native ARM CE runner initializes the actual installed EGL/GLES driver, displays touch status and writes a unique run folder beside the executable. Initial external, uncommitted source adapts two pinned Khronos invalid-enum cases. They exercise API error reporting and runner bring-up, not GPU draws or rendering conformance.

Full rasterization CTS port is not ready. The real upstream compile attempt exposes missing stdint.h and modern C++/standard-library dependencies on the available 2001 CE compiler. See ../gles2_cts_port/assessment.md for exact source URLs, logs, alternative port paths and uncommitted tests.

## Helper shader follow-up

../faceness_shader_analysis contains a replay of the captured binning VS with explicit synthetic input and a structural decode. Generated vertex index influences memory-export address, while position comes from the fetched vertex. This narrows a hypothesis without guessing hardware face-buffer behavior. Continue from the zero-area/clamped-faceness and producer/consumer semantics evidence before implementing the remaining faceness paths.

Final delivery: culling commit 8cbcd59d41b8aa3c4a2bd37678dd5b6f8d026287; full Release build succeeded. Validation runner commit d0e8f328 has culling as its direct parent. Both task worktrees are clean; the original checkout and unrelated .claude/settings.local.json are unchanged. No Navigation runtime run or physical CTS run was performed for this increment.
