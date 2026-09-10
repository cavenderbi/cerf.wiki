> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/blue_gps_diagnosis.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Blue navigation map diagnosis — 2026-09-09

The current `tmp/ilp_gps_final.log:6357` records both TeleNav MM and RAW positions as `[5866667,-8321044,...]`, corresponding to 58.66667 N, 83.21044 W. The user confirmed selecting the Dearborn south-facing preset during this run. Its source values remain correct for 42.31541 N, 83.21044 W.

`check_blue_gps_invalid.py` executes the original extracted VNIGeneralSvc position routine at C1598F60 and GPS.dll conversion at 414C3B54 with synthetic queue records. With all eight fields, the result is 42.31541001001994, -83.21043999989827, status 0. Omitting either SigID 4 (latitude fractional minutes) or 6 (latitude minutes) produces latitude minutes 1000.0, status 1, and 58.66666666666667, -83.21043999989827: the logged position. Three assertions passed; module hashes and outputs are in blue_gps_invalid_result.json. Existing check_blue_gps_preset.py separately checks the actual source preset.

This identifies an invalid-latitude signature upstream of drawing. It does not prove which field is missing or out of range in the live record. No live record payload was captured and no GPU correctness claim follows from this test.

All eight subscriptions are present in the run log at lines 1168–1242, with distinct TIDs. Read-only searches of original default.hv and boot.hv locate the UTF-16 VMCUSingleFilter value name at file offsets 0x2A03E and 0xA416 respectively, followed by DWORD 1. This supports the enabled bypass; it was previously unresolved in signals.md. No registry writes were made.

Fresh read-only Ghidra output gps_queue.txt shows C15A0E70 obtains completion via GetOverlappedSignalResult and returns the record count at object+0x154. The earlier description of that helper as directly draining the shared queue is imprecise; the actual overlapped read submission/completion needs tracing. The synthetic queue harness intentionally bypasses that boundary.

Open delivery issues in current source: cyclic fallback can send one composite field; filter registration sends individual fields; batching does not itself establish atomic guest read completion. None is yet proven to explain this specific live position. No production source edits, builds, runtime launches, media writes, or commits were made for this diagnosis.
