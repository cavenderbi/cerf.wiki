> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/bin_capture_tests/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Bin rejection capture tests

Run `run.cmd` here with MSVC14.44 installed. The harness includes the actual production Draw and Packet translation units from the bin-capture worktree. Only services outside that bounded path are test doubles. Memory reads are recorded and unexpected bin accesses/writes/shader/raster operations fail.

Checks: exact environment opt-in; unchanged rejection and guest read order; unchanged register map; all packet operands and metadata; register boundaries/absent markers; 16-bit and 32-bit first-three index bounds at counts0..4; automatic indices/count0; earlier malformed packet and index extent retain their rejection without a diagnostic block. Compiled /W4 /WX.

These tests are intentionally uncommitted. They do not establish hardware faceness semantics or enable flagged draws.
