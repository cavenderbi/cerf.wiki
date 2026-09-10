> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/preemption_review_signals.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# IPCMP interrupted-frame preservation review — 2026-09-07

Reviewed four production files in tmp/ilp_worktrees/preemption against abd65fa7, executable_validation.md, corpus generator, native harness source/results, and the previously inspected fixed guest IPCMP bodies. No production edits; tests reviewed, not rerun.

**No blocking findings for the stated producer-reachable preservation scope.**

- Decode distinguishes an unfinished literal run before any checksum acceptance. This preserves the documented checksum-collision prefix rather than prematurely dispatching it.
- First delimiter retains a partial prefix; next nonflag moves it to suspended storage. Completion of high-priority packet clears active only. Inactive D1 restores suspended bytes, whereas D1 within an active literal run remains literal data. Successive ordinary high packets can be delivered before low resumes. Two consecutive delimiters abandon a still-partial active packet.
- Syntactically complete checksum-valid frames retain the prior immediate-delivery behavior. This deliberately does not model the original receiver's idle/double-delimiter timing, and must not be described as full guest-RX equivalence. Overflow/discard recovery is host-bounded behavior, explicitly separated from original guest capacity by the corpus generator.
- Both bounded buffers and both next-byte flags are serialized in mirrored order. Restore replaces existing contents, validates length/flag bounds, and rejects failed reads without output. No hidden pointer, pending decoded packet, worker, callback or service dependency is introduced.
- Plain stream owner is a distinct byte-protocol responsibility. Peer retains routing/ACK/UART/service state and delegates its existing UART-forwarded Save/Restore to the member; no second serialization walk is needed. No new reset coupling or PostRestore action is required.
- Each encoded buffer remains at most 8192 bytes. One Decode expands at most 15 times its active encoded size; checksum sum remains within uint32. No unbounded growth path found in Feed/Restore.
- New source comments are precise permitted guest citations. Runtime validation bounds and snapshot format are implementation policy, not invented vehicle semantics.

Validation evidence: 205 packet cases, 191 peer-routing cases, 686 actual file-backed snapshot continuations, and four rejected invalid state files, zero failures. Corpus generation executes original guest TX/RX before writing expected packets except its clearly marked host-overflow case. Snapshot checks include fresh and dirtied targets, exact state-image bytes, output sequence, and failed-Feed output emptiness. This validates packet preservation and same-build parser continuation; it does not prove physical idle timing, CE scheduling races, reliable-window semantics, or complete-device hibernation.
