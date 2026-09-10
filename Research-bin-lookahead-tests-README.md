> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/bin_lookahead_tests/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Bounded IB lookahead tests

Run extract.py with Python, then run.cmd. Extraction copies the actual production ScanIb method verbatim into a test wrapper; the decoder is the production packet decoder. Surrounding services are instrumented doubles, and any unintended future command dispatch asserts.

Checks exact opt-in, capture lengths7/255/256/257/300 and 256word cap, marker/address values, current packet after preceding type2 packets, short valid DRAW_INDX_BIN payload, truncated invalid packet, unflagged packet, nested child-only capture with depth and extent. ReadSpan and DecodePacket counts remain unchanged. Compiles /W4 /WX. Tests intentionally uncommitted; not hardware faceness validation.
