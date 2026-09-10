> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/resolve_offset_tests/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Linear resolve destination offset regression

Run `run.cmd` here. Tests remain uncommitted and compile the actual renderer from `tmp/gpu_worktrees/bin-replay-experiment`.

2026-09-07: passed 262,171 assertions with MSVC C++20 /W4 /WX.

Captured destination configuration: RGB565, base 0x93693000, pitch 800 pixels, COPY_DEST_OFFSET.x 768, copy bounds 256 x 128. The synthetic source varies by both column and row, and a large covering triangle plus the captured bounds resolves the complete rectangle. Two scenarios use destination offset.y 0 and 3.

The expected destination is built as a linear image with row stride 800 and a 768-pixel base displacement. The harness compares the complete 256-KiB mapped allocation, including every untouched padding pixel; explicitly checks x=0,31,32,255 on rows=0,1,127; checks unchanged GMEM; and confirms an insufficient mapped destination rejects before any destination or GMEM writes.

This verifies CERF address calculation and failure atomicity. It does not independently prove the hardware register interpretation, which requires the captured guest driver / register evidence recorded by the parent task.
