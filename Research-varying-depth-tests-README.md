> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/varying_depth_tests/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Varying depth regression

Uncommitted standalone harness includes the actual active worktree raster, shader, memory, and texture implementation. Build: run.cmd (MSVC14.44, Win32, C++20, /W4 /WX).

Passed 2026-09-07: 18,752 pixel checks covering analytical screen-linear depth, unequal W (no second perspective correction), all eight comparisons with depth write on/off, constant endpoints and quarter depth, clipped varying fan versus analytical/unclipped reference, and zero-mask KILLE suppressing color/depth writes.

Clip fixture uses intersections exactly aligned with the renderer's 1/16-pixel XY grid. This tests interpolation correctness in the implemented model; it does not prove hardware interpolation precision. A nonaligned intersection shifts the quantized plane and is not expected to equal the unquantized analytic plane within one depth16 unit.

constant_regression: original tmp/depth16_constant_tests copied and retargeted, obsolete nonconstant rejection removed. Passed all 65,536 depth16 values, upper endpoint, excluded bytes, 24 comparison and 24 precision outcomes, snapshot roundtrip, write masks and transactional unsupported state rejection. Original tests untouched.
