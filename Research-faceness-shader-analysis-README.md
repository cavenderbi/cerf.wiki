> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_shader_analysis/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Captured binning shader: bounded replay

The uncommitted helper.cpp harness includes actual production shader/memory/texture code from the face-culling worktree. Register writes and the 108-word VS come from case 0 then case 1 submitted primary captures, stopping before the first case 1 BIN helper draw. No guest or emulator source was modified.

Live helper indices are 0,0,0. The active vertex allocation was not captured, so this replay explicitly supplies a **synthetic fixed vertex (0,0,0,1)**. Generated invocation index r2.x varies through 0,1,2 while fetched index r0.x stays zero. This is not a physical shader-output capture.

Result: the production interpreter accepts the captured shader. All three position exports are (0,0,0,1). Memory-export address component y changes through 0,1,2; memory-export data is unchanged. For this input, generated invocation index affects bin storage position, not exported triangle position. This weakens the hypothesis that generated index alone makes the helper nondegenerate, but does not prove equivalence for all missing inputs or interpreter correctness.

Remaining gap: helper face entries differ from ordinary zero-area application triangles. Resolve PA_SU zero-area/clamped-faceness settings, clipping/export behavior and command semantics before adding a face cursor or skipping RESET/FETCH. No inferred cursor or helper semantic was implemented from this experiment.

Reproduce: run run.cmd in this folder. Generator is ../faceness_results2_20260906/generate_shader_harness.py; helper.cpp additionally includes production imx51_gpu3d_tiling.cpp to satisfy the texture sampler dependency. replay.txt records output.

A further structural decode is stronger than the synthetic replay: instruction 12 is a vertex fetch into R3 indexed by R0.x, and instruction 35 exports position 62 as MAX(R3,R3). The intervening ALU instructions do not write R3. Generated R2 is used by the memory-export address instructions. Within this captured program and the existing decoder, position does not depend on R2; equal vertex indices produce equal position exports. The physical accuracy of exceptional/zero-area faceness handling remains unresolved.
