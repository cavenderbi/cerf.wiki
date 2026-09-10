> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/rx_state_review_signals.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Bounded VMCU receive accumulator state review — 2026-09-07

Reviewed actual diff against e6404888 in `tmp/ilp_worktrees/rx-state` and surrounding full peer/UART save paths. Scope is retaining the existing tx_frame_ accumulator, not introducing preemption or new framing FSM state. No tracked edits.

Verdict: **no blocking findings**.

- Save appends uint32 length then exactly that many bytes after diagnostic state. Restore reads in identical position/order and resizes the destination before reading, replacing stale contents even when saved length is zero.
- Public TX path bounds accumulator to 8192, safely representable as uint32. Restore rejects larger lengths before allocation; exactly 8192 remains valid. StateReader handles zero-byte transfers and marks short reads failed through its existing contract.
- FreescaleUartBase Save/Restore forwards to attached UART2 endpoint. Peer resolves/attaches during OnReady. The accumulator is JIT-only state, covered by hibernation CPU pause; no worker synchronization is required.
- No output, ACK, reset, or synthetic state change occurs during Restore. Existing link/sequence/diagnostic ordering and behavior remain unchanged.
- Added comment cites fixed-ROM IPCMP retained receive state; exact guest .text provenance already established. It does not claim that the guest specifies CERF's file format. Removed transient-buffer comment was contradictory to machine-state continuity. Same-build-only snapshot contract requires no version migration.
- Source has 493 lines, within repository 500-line cap.

Reviewed harness source and logs, not rerun. Baseline: 388 fresh and 398 dirty continuation failures. Fixed: all 796 prefix/restore/suffix cases pass, both fresh and dirty target paths; 8192-byte maximum round-trip passes. Harness checks dispatched packets, ACK count and final serialized state. It uses in-memory StateReader/Writer substitutes, so this is parser/serialization-order verification, not native file-I/O or whole-device hibernation validation.

Optional validation improvement: craft stored length 8193 with no following bytes and require the runtime-error guard before resize/read. This exercises the one new failure branch. No correctness issue found in that branch by inspection.

Separate limits remain as documented in stream_state_contract.md: UART RX FIFO snapshot omission is not repaired by this change; existing single/double delimiter, overflow resync and preemption limitations are not expanded or hidden here.
