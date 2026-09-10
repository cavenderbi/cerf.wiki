> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_source_expansion_20260906/reset_subset_audit.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Reset-only non-faceness subset: independent audit (2026-09-06)

Research only. Inspected `tmp/gpu_worktrees/depth16-constant-range/cerf/socs/imx51/` and the existing bin lookahead/faceness semantics notes. No production code, media, or Git changes.

## Conclusion

The current implementation does **not** enforce a closed non-faceness execution subset. Removing the RESET rejection is not yet justified by existing guards. A conservative subset can be designed, but even perfect software guards require a remaining hardware premise: RESET with fetch/production disabled changes only internal faceness state, not externally readable registers, memory, or ordinary bin processing. Names and the three following captured non-fetch draws support that premise but do not prove it.

Do not describe subset acceptance as implementation of general RESET semantics. It would be an explicitly bounded abstraction, retaining a stop at any operation that could observe the omitted state.

## Source-derived findings and concrete counterexamples

Paths below are relative to `tmp/gpu_worktrees/depth16-constant-range/cerf/socs/imx51/`.

- `imx51_gpu3d_draw.cpp:157-164`: draw control mask 0x3700 rejects selector bits 8/9 and NOT_EOP bit 12 before vertex execution. BIN FETCH and RESET are separately rejected at 180-184. This is good: both coordinated faceness controls are retained, not conflated.
- `imx51_gpu3d_draw.cpp:228`: repeated-index three-vertex BIN returns before checking PA_SU_SC_MODE_CNTL. Counterexample: unflagged BIN with identical indices and FACE_WRITE enabled currently completes without a face-write rejection. ZERO_AREA_FACENESS makes degenerate geometry an especially unsafe shortcut for proving no face effects.
- `imx51_gpu3d_raster.cpp:55`: repeated exported positions return before reading PA_SU_SC_MODE_CNTL. Counterexample: ordinary non-BIN draw with FACE_WRITE set and coincident output positions bypasses the later face-write check.
- `imx51_gpu3d_raster.cpp:64`: FACE_KILL without FACE_WRITE returns as a binning-only path. This is a deliberate existing optimization, not proof of all faceness state being irrelevant.
- `imx51_gpu3d_draw.cpp:249-250`: vertex shaders and memory exports execute before Triangle checks raster controls. Counterexample: a nondegenerate face-writing draw with bin shader exports can alter guest memory before the eventual unsupported-faceness halt. A guard placed only inside Triangle does not provide transactional rejection.
- Draws with fewer than three vertices execute vertex work without calling Triangle at all. They need draw-level validation if the contract is no faceness use before side effects.
- `imx51_gpu3d.cpp:363-368` routes control 0x00040086 directly to `Imx51Gpu3dBlit`. `imx51_gpu3d_blit.cpp:32-95` checks selected blit state but never reads register 0x2205. Counterexample: a programmed face-control value can bypass every Draw/Triangle faceness check through the C2D shortcut.
- `imx51_gpu3d_context.cpp:49` directly installs loaded context registers. Validating only WriteRegister misses restoration of 0x2205 via LOAD_CONSTANT_CONTEXT.
- `imx51_gpu3d.cpp:341-350` rejects events other than CACHE_FLUSH/CACHE_FLUSH_TS. FACENESS_FLUSH (28) therefore already stops before its completion; retain that behavior until there is a visibility proof.
- `imx51_gpu3d.cpp:51-52` permits readback of any previously written reg_file entry. `REG_TO_MEM` uses this read path. If RESET changes an externally readable VGT/PA register, plain reg-file readback would hide that change. The currently inspected code does not model reset-mutated registers.
- `imx51_gpu3d_draw.cpp:118-125` saves only shaders, partition, and bin base. No face history/cursor/unknown-state marker exists. Context loads and full emulator snapshots are separate mechanisms; neither can be assumed to restore an omitted hidden face cursor.
- `imx51_gpu3d_draw.cpp:279-282` still rejects nondegenerate BIN visibility even when FETCH/RESET are absent. Accepting the helper would expose the next independent unsupported feature; it would not by itself implement Navigation draws.

## Sufficient software conditions for a conditional subset

These conditions close software bypasses; they do not supply the missing hardware premise.

1. Validate every draw entry path before shader execution, exports, blit writes, or degenerate/zero-count early returns. Require known PA_SU_SC_MODE_CNTL and forbid FACE_WRITE. Most conservative initial boundary forbids both FACE_WRITE and FACE_KILL and the clamped/zero-area faceness modifier bits as well. If retaining the existing FACE_KILL-only binning path, give it a separate explicit equivalence argument instead of silently treating it as ordinary no-face drawing.
2. Preserve the initiator selector/NOT_EOP rejection and BIN FETCH rejection on all packets. A check only on reset-bearing helpers is insufficient: the producer/consumer might be a later draw with no RESET bit.
3. For the first bounded helper, require the captured packet form, validated DMA/index extent and three equal indices, selector NONE, fetch false, reserved bits zero, and known disabled face state. This narrows acceptance; it does not establish shader side effects are absent. The existing helper shortcut already assumes that, so the implementation must cite/validate the guest helper shader or prove the command has special dummy semantics.
4. Keep FACENESS_FLUSH and unknown events rejected. Do not manufacture a completion that could promise writes not modeled.
5. Ensure the guard sees effective registers after TYPE0, SET_CONSTANT, REG_RMW, context load, and snapshot restore. Draw-entry checking naturally covers these paths; register-write-only checks do not.
6. If acceptance introduces an 'unmodeled faceness transition seen' marker, preserve it over snapshots and context switching; clear only at a hardware reset whose semantics are modeled. Existing SOFT_RESET handling is inert, so it is not currently a justified clearance event. Old snapshots have no such provenance and cannot be certified as clean by assumption.
7. Block any newly discovered readback/state-transfer access that could expose the hidden state. Keeping all programmed registers readable is safe only after confirming RESET does not mutate them observably. Nonzero PA_SU_FACE_DATA alone is not evidence of an active producer; zero alone is not proof of no bus effect.

## Smallest remaining proof work

Establish from command-emitting driver code, target documentation, or already-collected captures whether this reset-only helper affects anything besides the face subsystem. Specifically look for software reads/saves of VGT_BIN_SIZE, VGT_BIN_BASE, VGT_BIN_OFFSET, PA_SU_FACE_DATA and any cursor/status registers following RESET, and determine whether FACENESS_FLUSH can drain writes from RESET alone. A lack of driver reads is workload evidence, not a hardware universal.

Separately determine the helper's loaded vertex shader and whether it can perform memory exports. Three identical input indices remove raster area, but do not by themselves remove vertex execution or repeated export effects. This is an independent pre-existing dummy-draw shortcut assumption worth recording rather than building a new proof on it unnoticed.

Confidence: high for listed code paths and bypasses; moderate that the captured helper can ultimately be accepted in a restricted subset; unresolved for the hardware noninterference premise. The captured 256-dword lookahead ending inside SET_CONSTANT is not a whole-context proof and cannot replace runtime guards.
