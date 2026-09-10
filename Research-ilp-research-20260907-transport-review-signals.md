> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/transport_review_signals.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Independent transport diff review — signals agent

Reviewed full `ford_sync2_vmcu_peer.cpp` (482 lines) and header in `tmp/ilp_worktrees/transport`, plus diff against main, guest bodies `ipcmp_all.txt` at C0E229B0/C0E22780/C0E23130, and host harness source/results. No tracked edits.

Verdict: **no blocking findings in the bounded diff**.

- New RLE ranges and literal/zero lengths match the inspected decoder. Literal completeness is checked before vector insertion, so malformed truncated input cannot be dispatched via manufactured implicit zeros.
- Guest TX C0E23130 appends checksum low/high/zero; new full-vector decoder subtracts three trailer bytes and computes modulo-16-bit additive checksum over header+payload before routing or transport ACK. C0E22780 checks additive checksum and removes trailer according to split-buffer state; flattened nominal complete frames preserve equivalent payload. The guest does not explicitly verify the third padding byte as zero, so not adding that validation avoids an unsupported restriction.
- Valid nominal long packets no longer hit the old 64-byte decode cap. Handler lengths now describe only actual application data, excluding checksum/padding.
- Memory remains bounded at public entry: existing encoded accumulator limit 8192 bytes, maximum RLE expansion factor 15, at most 122880 decoded bytes. Largest possible byte sum 31334400 fits uint32_t. Vector capacity overhead is implementation-dependent but bounded for that fixed input bound. Deframe is private and called only with the bounded accumulator.
- No new persistent state, subscriber semantics, signal values, transport-window behavior, preemption behavior, or save/restore fields were introduced. Existing stream overflow resynchronization and single/double delimiter simplification remain outside this change.
- New source comment is a citation to precise module/addresses and fixed container. Direct SEC .text provenance was independently established in provenance.md. Source remains under 500-line cap.

Validation reviewed, not rerun: transport_fixed.log shows 24612 corpus cases / zero failures, full 63-byte ILP batch retained, normal registration retained, truncated literal and corrupted checksum both produce zero ACKs/dispatches. Harness uses both existing optimized encoder and an independent literal-run encoder; it is a meaningful nominal codec regression check, not physical-unit or guest-boot validation. The harness deliberately stubs downstream semantics, so it does not validate their behavior.

Remaining scope limitation: this is complete nominal non-preempted frame handling. It is not evidence that current peer models guest IPCMP scheduling/preemption, duplicate reliable receive suppression, or all stream-resynchronization behavior.
