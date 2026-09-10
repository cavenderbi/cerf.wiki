> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/rx_state_implementation.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# VMCU partial-receive snapshot preservation — 2026-09-07

Branch `codex/sync2-vmcu-rx-state`, based on transport commit `e6404888`; worktree `D:/Repositories/cerf/tmp/ilp_worktrees/rx-state`.

## Scope and evidence

The peer's existing Save/Restore omitted `tx_frame_`. In a fresh restore, an in-progress packet prefix vanished. In an already-used peer, unrelated accumulated bytes survived restore. This violates the repository's same-build snapshot contract: partial guest-coupled RX state is mutable state, not a host console string.

The existing integration is UART2 -> FreescaleUartBase::SaveState/RestoreState -> endpoint -> peer. Guest `IPCMP.dll 0xC0E229B0` retains receive frame state between bytes; fixed firmware linkage is established in [provenance.md](Research-ilp-research-20260907-provenance). [State contract](Research-ilp-research-20260907-stream-state-contract) records the integration/lifecycle inspection. No new reset behavior or worker thread is introduced.

The fix appends the accumulator length and bytes symmetrically after existing peer/diagnostic state. Restore replaces previous contents, including clearing them for an empty snapshot, and rejects sizes above the existing 8192-byte bound before allocating. Older-build compatibility is not a requirement: CERF rejects cross-build state images. No state-image format migration is added.

## Tests

Ignored host harness `snapshot_harness.cpp` compiles unchanged production bodies for EncodeFrame, Deframe, OnGuestTx, SaveState, and RestoreState. Callback and state-byte-stream adapters isolate this peer from guest images. This proves peer state continuation, not whole-device hibernation or disk-file crash recovery.

The 397-byte stream contains three frames with payloads 10, 63, and 300 bytes, crossing RLE-token and packet boundaries. Every split point is saved, then restored into both a fresh and dirty target. Tests compare retained prefix bytes, subsequent exact packet sequence, ACK count, consumed snapshot byte count, and final serialized state against uninterrupted execution.

| Check | Before | After |
|---|---|---|
| Fresh-target split points | 388 failures | 0 |
| Dirty-target split points | 398 failures | 0 |
| All continuation cases | 786/796 failures | 796 pass |
| Maximum accumulator 8192 bytes | restored empty | exact match |
| Crafted saved length 8193 | no guard in prior format | rejected before allocation |

Logs: before (local artifact: `snapshot_baseline.log`), after (local artifact: `snapshot_fixed.log`). The oversized-size case was added after baseline reproduction and applies to the new format. Independent [review](Research-ilp-research-20260907-rx-state-review-signals) found no blocking issues. `git diff --check` passes; source is 493 lines.

Release/Win32 production build passed (MSBuild exit 0); linked cerf.exe at 2026-09-07 15:00:11 local time. Commit: `abd65fa7` on `codex/sync2-vmcu-rx-state`. Log: `rx_state_build.log`. MSVC 14.44.35207, cached vcpkg/YY-Thunks, manifest install disabled, isolated worktree outputs. No guest boot or physical-unit operation was performed.

## Stream research performed alongside this fix

[Stream evidence](Research-ilp-research-20260907-stream-evidence), JSON fixtures, and `stream_model.js` establish exact guest transitions for active/suspended packets, literal versus resume `0xD1`, multiple high-priority packets, malformed recovery, and final-single-delimiter idle completion. Host baseline (local artifact: `stream_baseline.log`) reproduces two separate remaining defects: interrupted low packets are lost (only two high packets delivered), and a single final delimiter is delivered immediately instead of awaiting the guest's delimiter/idle distinction.

The full stream parser was NOT integrated: the byte-only endpoint lacks an idle event. MCIMX51RM §59.4.5.1 (PDF 2794), Table59-8 (2764), Table59-14 (2775) were visually inspected. The head receiver requires an empty RX FIFO and more than 4/8/16/32 frame periods selected by ICD; this does not prove the off-chip VMCU threshold. No wall-clock constant, fake UART event, registry edit, or timing guess was introduced.

Next actionable research: establish a faithful sender/receiver idle-event seam, including serial frame timing and the VMCU's completion contract, before wiring pending-delimiter/preemption state. In parallel, reliable sequence/duplicate handling has separate source evidence. A UART RX-FIFO save/restore gap is recorded in the state contract; this peer-only fix does not claim to solve it.

No NAND/SEC/SD writes, navigation provisioning, USB descriptor changes, guest-event changes, NavPlugin changes, GPU work changes, or remote pushes occurred. All tests/probes and readable notes stay ignored and uncommitted.
