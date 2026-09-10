> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_implementation_20260905/delivery.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# GPU implementation delivery

Ponytail 4.9.0 (`ponytail@ponytail`) was installed and verified enabled. Its instructions were explicitly read and used by the parent and implementation agents in this session; automatic lifecycle activation in a restarted app is separate.

The original checkout remains on `sync2-watchdog-pet`. Each implementation deliverable has an isolated worktree and branch. Test sources, probes and results stay uncommitted under `tmp`.

| Deliverable | Branch | Worktree | Commit |
|---|---|---|---|
| C01: shared bounded packet decoding | `codex/gpu-c01-pm4-decoder` | `D:/Repositories/cerf/tmp/gpu_worktrees/c01` | `b93b522d` |
| C02: checked GPU memory access | `codex/gpu-c02-memory-access` | `D:/Repositories/cerf/tmp/gpu_worktrees/c02` | `6e60d2b1` |
| C03: ring geometry and indirect traversal | `codex/gpu-c03-ring-traversal` | `D:/Repositories/cerf/tmp/gpu_worktrees/c03-delivery` | `a9c27896` |
| C05: real aligned MEM_WRITE | `codex/gpu-c05-mem-write` | `D:/Repositories/cerf/tmp/gpu_worktrees/c05` | `d305fe2b` |

C01 and C02 branch from the original baseline independently. C03 includes C01 and the conflict-resolved C02 dependency (`a29ca75d`). C05 stacks on C03. The final C05 branch therefore contains all four GPU deliverables; do not cherry-pick both versions of C02.

The build worktree `D:/Repositories/cerf/tmp/gpu_worktrees/c03` now holds `codex/gpu-validation`, keeping the existing native media dependencies separate from deliverable branches.

## Validation

- C01: production decoder assertions, MSVC 14.44 `/W4 /WX`; production GPU translation unit compiles with the same warning policy. Uncommitted commands: `c01/tmp/c01_tests/run.cmd`, `compile_gpu.cmd`.
- C01 independent review: scanner/handler fixture covers short commands, forbidden header flags, register writes, failed-work cursor/timestamp behavior. `D:/Repositories/cerf/tmp/gpu_research_20260905/run_c01_service_checks.cmd`.
- C02: actual production memory/GPU/state translation units in an isolated fixture. Covers top-address region registration and lookup, read-only/adjacent/aliased spans, overflow, byte order, state round-trip, strided/in-place C2D copy and 8888-to-565 golden values. Run `run.cmd` from `c02/tmp/c02_tests` using Windows cmd.exe.
- C03: actual production GPU/memory/state fixture covers ring geometry, repeated publications, pending tail-NOP save/restore, live nested IB mutation/consumption, invalid spans/depths and failure retirement. Run `run.cmd` from `c05/tmp/c03_tests` (integrated) or `c03/tmp/c03_tests` (original task fixture).
- C05: actual production-source tests cover minimum/maximum payload counts, exact 23-word guest payload, read-only/source/destination boundaries, alias overlap, nonzero destination low bits, failed-work retirement, later IB visibility and RAM/GPU state round-trip. Run `run.cmd` from `c05/tmp/c05_tests`. The integrated C03 and C05 suites passed after dependency rebase.
- Full original-checkout emulator build passed. A 110-second cold run of that baseline reached an SD-card fault, not the reported GPU command: it did not open the configured SD/USB images because that checkout lacks their configuration parser. This is not a graphics regression and was not corrected by changing guest inputs.
- Native validation baseline is reconstructed from unchanged existing `sync2-usb-navigation` (`d912e7ee`) and watchdog (`86fd5741`) branches, merge `3a33d35a`. The clean integrated emulator build passed (`build_final.log`). Paired native cold runs completed with the result below; native save/resume is not yet validated. Unit and compile checks alone do not establish native navigation completion.

## Media protection

`media_manifest.json` records original and disposable-copy SHA256 values. Copies were verified before execution. The emulator validation device points only at the disposable directory `D:/Repositories/cerf/tmp/gpu_implementation_20260905/media`. Configuration bytes, NAND, SEC, SD, USB media and snapshot were copied without provisioning changes.

The supplied snapshot contains zeroes at `0x9227E000`, so it cannot serve as a capture of the later rejected command. The read-only inspection is recorded in `read_snapshot.py` and `snapshot_ib_9227e000.bin`.

## Supported scope

These changes do not implement a shader/rasterizer pipeline or correct IPU composition. Existing C2D rendering remains an approximation. GPU MMU translation, predication/TYPE1, destination low-bit variants of MEM_WRITE, and MEM_WRITE overlap with its own command packet are explicitly unsupported. The latter cases are not assigned guessed Xenos semantics. Current and later independent IBs continue to fetch live memory.

The exact MEM_WRITE emitter was identified in fixed firmware `EA5T-14D544-BA.sec`, `librenderboy.dll`, VA `0x41CCCE5C`; header store `0x41CCCE74`. Its 23 data words are recorded in `D:/Repositories/cerf/tmp/gpu_research_20260905/mem_write_expected_data.json`, alongside fingerprinted disassembly. The reproduced native baseline packet matches all 23 expected words, targets 0x90846000, and ends at the correctly aligned next command at 0x9227E064. See mem_write_capture_validation.json and historical_baseline_cold.log:6480. This establishes a genuine unsupported MEM_WRITE in that capture; native execution of the implementation is assessed separately below.

## Input provenance correction

The first reconstructed-media baseline stopped at 18.916 seconds with Desktop Exit Failure after failing to load AppConsole.swf. Investigation found the current device NAND differs from the historical input recorded in tmp/media_consistency_validation/runtime_inputs.json. The exact historical source still exists at D:/Repositories/cerf/tmp/nav_install_experiment_20260904/nand_after_official_install.img and matches SHA256 EE8DF2487324CC572F4C6E1F45A391BA5A0ED076F5F9E4D230A3C66EBB587FCB. Subsequent paired runs use disposable copies of this image. Neither source NAND was modified; this is input reproduction, with no provisioning changes.

Final original-media verification passed for all six original files in media_manifest.json; see original_media_final_verification.json. The separate deliverable_branch_audit.json confirms clean worktrees and no committed tests across the deliverable histories.


## Native packet and MMU findings

The historical-input baseline reproduced the exact reported IB header/address and PC/LR at 107.103 seconds, recorded in historical_baseline_cold.log and historical_baseline.crash.log. Its framebuffer, historical_baseline.png, displays Navigation but retains incomplete rendering. It is baseline evidence, not a corrected-build screenshot.

The first integrated run exposed a C02 regression at 9.001 seconds: rejecting MMU configuration 1 conflated block enable with per-client translation. Pinned NXP definitions and Mesa a2xx.xml establish all client fields are BEH_NEVR in configuration 1. Corrective commit 6e60d2b1 (integrated as a9c27896/d305fe2b/ca230a3a) supports that physical-bypass configuration. Enabled configurations outside the proven mode still halt. MPU protection remains an existing approximation and is not implemented by this correction.

The corrected full build passed (build_final_corrected.log). Production-source traversal and MEM_WRITE fixtures passed again after the correction; tests remain uncommitted. The final validation source has no probe edits. Save/restore evidence currently covers production-source fixtures, not a native same-build navigation resume.

## Final native result and next milestone

The corrected clean build advances past the original MEM_WRITE to a later unsupported packet, 0xC0004B00 at 0x9227E6B8, and halts explicitly at 104.371 seconds. The guest logged two map-frame completions immediately beforehand; those messages do not prove correct pixels. See final_corrected_cold.log, final_corrected_cold.crash.log, final_corrected_runner.log and final_corrected_executable_hash.json. The baseline stopped at the original packet at 107.103 seconds. Wall-clock timings vary; the meaningful comparison is the packet address and decoder progress.

Pinned NXP gsl_pm4types.h:91 identifies opcode 0x4B as PM4_SET_BIN_BASE_OFFSET, an offset added to BIN_BASE for 3D_DRAW_INDX_BIN. Exact source: https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/api/gsl_pm4types.h#L91 . No handler was invented or skipped in this delivery.

Recommended next bounded deliverable: capture this packet's operand and corresponding indexed-bin draw consumers; implement the base-offset state, reset/save/restore and address arithmetic together with the proven consumer semantics. Acceptance requires correct effective addresses in replay, failure without retirement for invalid ranges, and native progression without bypassing a draw. This is dependent on the broader C04 render-state/command work, not a one-line no-op handler.

Visual evidence: historical_baseline.png and final_corrected_cold.png are the last periodic framebuffer captures, taken several seconds before each halt, not synchronized equivalent guest frames. Both retain missing bottom-bar icons and incomplete rendering. The baseline capture says Navigation; the corrected capture still says Insert Nav SD Card. They cannot establish a visual improvement or diagnose SD-state behavior. Use stage-matched existing screenshot CLI capture in subsequent validation; no duplicate F1-F4 infrastructure was added.

The original packet is identified and its implemented path progresses natively. Complete navigation rendering, native same-build save/resume, GPU MMU translation/MPU protection, shaders, binning/rasterization, and icon correctness remain unvalidated or unimplemented as described above. No pushes or PRs were created. Original checkout and unrelated work are preserved.
