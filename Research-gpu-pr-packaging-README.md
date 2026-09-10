> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_pr_packaging/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Clean GPU review chain

Fork base: cavenderbi/cerf/main2312557a. Original diagnostic stack retained at43d496cf. No origin branch or either main branch changed.

1. https://github.com/cavenderbi/cerf/pull/1 — d8ddb769 command/memory/context foundation, base main.
2. https://github.com/cavenderbi/cerf/pull/2 — e24db79a shader/indexed draw/raster/logicalGMEM foundation, base PR1 branch.
3. https://github.com/cavenderbi/cerf/pull/3 — a59311eb tiled resources/mips/depth/blend/resolve, base PR2 branch.
4. https://github.com/cavenderbi/cerf/pull/4 —18ad5e62 clipping/predicate equality, base PR3 branch.

Every published PR has exactly one new commit relative to its base. Retarget each dependent PR to fork main after its prerequisite merges. Do not merge dependent PRs into prerequisite branches by mistake. No merges performed here.

Excluded: entire USB integration merge/history, native probe tools/supervisors, host/IPU/2D rendering diagnostics, depth/BIN/shader/texture/resolve/clip captures, BIN experiment header/environment controls and log-and-skip replay. Preserved ordinary fatal validation and verified BIN extent/FETCH/RESET decoding. Production BIN FETCH/RESET remains unsupported, so the cleaned PRs do not claim the experimental Navigation reachability.

Packaging changes: explicit state-format19 for context fields and20 for draw/GMEM fields, avoiding collision with existing local13..18 snapshots; trailing whitespace cleanup; documentation removes diagnostic invocation/probe instructions and keeps approximation/evidence limits. No broad runtime behavior additions.

Builds: ../gpu_pr01_build.log, gpu_pr02_build.log, gpu_pr03_build.log, gpu_pr04_build.log all successful. Final clipping source timestamps explicitly refreshed to defeat Copy-Item preserving older source timestamps; final log confirms raster compilation. Test copies/logs under tests/ preserve originals outside git. Foundation packet/context/MEM_WRITE/memory/C2D; shader/draw/rasterGMEM; mip pipeline/mip512/resolve; clipping/predicate248/pipeline all pass. Historical optional selectors harness failed linkage against changed service composition and is not counted. Only assertions requiring intentionally removed diagnostic text were removed from copied tests.

Published-file audit confirms no probe/debug/USB/watchdog/experiment files. All new GPU source files lack LOG/env diagnostic paths. Existing EmulatedMemory fatal validation records remain. Snapshot version changes intentionally invalidate incompatible older states. Original worktrees, baseline media, and diagnostic launcher untouched.

Fifth review-stack PR published as GitHub PR#6: https://github.com/cavenderbi/cerf/pull/6 . Branch codex/gpu-pr-05-navigation-rendering, commitd527ee14, basecodex/gpu-pr-04-clipping-predicates. Four files96+/27-. Firstfour unchanged. Diagnostic development branch remains separate. Clean PR5 build and five retargeted harnesses passed; copies/results at pr5_tests. No probes/tests/debuglogging in diff. PRbody distinguishes diagnostic stable-map observation from strict production acceptance.
