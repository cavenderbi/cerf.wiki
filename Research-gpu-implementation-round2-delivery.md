> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_implementation_round2/delivery.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# GPU implementation, second batch

This batch continues the isolated GPU work using Ponytail and three subagents. Implementation changes are local commits on individual branches; tests, diagnostic probes, command captures and this report remain under ignored `tmp` paths. The original checkout remains on `sync2-watchdog-pet`.

## Deliverables

| Scope | Branch | Commit |
|---|---|---|
| C04a: ring TYPE0 effects and shared scratch/passive register writes | `codex/gpu-c04-register-writes` | `ab654c31` |
| Separate existing blitter and checked GPU memory responsibilities | `codex/gpu-blit-isolation` | `6b78c99e` |
| C06a: immediate scratch-register read-modify-write | `codex/gpu-c06-scratch-rmw` | `972c4b57` |
| C08a: configured scratch timestamp writeback | `codex/gpu-c08-timestamp-writeback` | `265eeccf` |

These are bounded portions of the broader C04/C06/C08 backlog, not claims that chip identity, reset, context shadowing or asynchronous synchronization are complete. Dependency cherry-picks exist in individual branches; select each deliverable commit once when integrating.

The convenient GPU-only combined branch is `codex/gpu-round2-integration`, commit `0e656c14`, worktree `D:/Repositories/cerf/tmp/gpu_worktrees/round2`. It includes the first batch too. The native validation branch is `codex/gpu-validation`, commit `93eaee84`, in the existing `c03` worktree, with the previously documented media infrastructure. GPU and checked-memory source files match between these two branches; the validation branch's historical USB/media prerequisites are kept separate from GPU deliverables.

C04a now executes ring TYPE0 packets, shares scratch state across MMIO and PM4, and rejects unmodeled packet-side control effects instead of silently storing them. The vendor ringbuffer BIST explicitly writes scratch state through TYPE0 and checks it through MMIO: [NXP ringbuffer source](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_ringbuffer.c#L1038).

C06a implements the immediate AND/OR operation on the proven scratch-register selector in both ring and IB paths. It changes the subsequent REG_TO_MEM result used to fix up a shader-base operand. Shader-base execution itself is not implemented by this change. [NXP context fixup](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L1233).

C08a retains SCRATCH_ADDR/UMSK in existing serialized register state and writes scratch0 to checked guest memory when the documented timestamp mask is enabled. Other mask/swap modes are explicitly unsupported. Native evidence independently confirms mask 1 and address 0x9237E000 in packed_capture.log:836–837. [NXP timestamp configuration and submission](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_ringbuffer.c#L527).

The new Imx51Gpu3dBlit and Imx51Gpu3dMemory services contain no new guest state. The peripheral still owns register serialization. Blit guards, byte order, memory bounds and supported pixel-copy behavior are preserved; this is not a new rendering backend.

## Validation

Focused production-source fixtures passed for register writes, RMW, timestamp ordering and save/restore. The blit/memory tests passed both before and after extraction, and the MEM_WRITE regression passed after extraction. Tests use MSVC 14.44 Win32 with `/W4 /WX`; they are uncommitted. Independent review passed for each deliverable.

All five suites passed again against final combined source `93eaee84`: see integrated_production_checks.json and integration_*.log. The full emulator build passed; see build_integrated.log. No diagnostic probes remain in the tested source or final executable.

Native cold boot reached the existing unsupported `0xC0004B00` at `0x9227E6D8`, at 105.332 seconds, without an earlier register/memory halt. See integrated_cold.log and its crash log. This passes the original MEM_WRITE boundary, but does not implement the bin draw.

A separate cold run saved state through the existing host shutdown dialog and exited cleanly at 74.725 seconds. The matching snapshot and NAND are preserved as native_saved_state.img and native_saved_nand.img. Resume used the same unchanged executable (SHA256 `679BD57D319B0236B819D357B1F1610547706252558DFCCE300D7956A744E3E6`). integrated_resume.log records “State restored” at 0.638 seconds, then the same unsupported bin command at `0x9227E6B8` at 30.753 seconds. Both paths therefore advance beyond the original MEM_WRITE failure. See native_saved_manifest.json, save_host_state.log, save_cold.log and integrated_resume.log. This validates the tested snapshot round trip; it is not exhaustive save-state coverage.

The inspected final cold/resume framebuffer captures, integrated_cold.png and integrated_resume.png, display Navigation and retain missing bottom-bar icons and incomplete rendering. They are last periodic frames, not synchronized pixel-reference comparisons. No visual-completeness claim is made.

## Command-stream evidence

The first per-word probe lost the buffer tail to logging limits. The bounded packed probe captured all 6,494 declared words (25,976 bytes), validated contiguous and completely framed by parse_capture.py. native_ib.bin and native_ib.json retain the bytes, packet inventory and hashes. packed_capture_115.log stops on the existing unsupported SET_BIN_BASE_OFFSET at 100.400 seconds; the larger timeout was selected after the prior 110-second run reached map-frame initialization just as its timeout expired.

The complete buffer contains 22 DRAW_INDX_BIN packets, 22 DRAW_INDX packets and seven IM_LOAD_IMMEDIATE packets. The first bin-base offset is 0x90846050. The captured bin packets match the vendor workaround form and are followed by real indexed draws. Matching a workaround sequence does not establish that its binning, query or shader effects may be skipped.

NXP assigns opcode 0x4B to SET_BIN_BASE_OFFSET on this variant. Later Adreno variants reuse that number, so their draw-initialization semantics are not imported. [NXP opcode definition](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/api/gsl_pm4types.h#L91). The next rendering milestone must model instruction storage and the captured indexed/bin draw path together, rather than making this packet a no-op.

## Preservation

original_media_audit.json verifies all six original media inputs plus the historical installed NAND against their recorded hashes. Runtime tests use only disposable copies. No navigation provisioning, registry values, USB descriptors, guest events or NavPlugin results were changed. No tests or probes were committed; nothing was pushed.
