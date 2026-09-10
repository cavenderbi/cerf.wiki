> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/depth_capture_tests/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Depth capture validation

Uncommitted tests for codex/gpu-depth-capture. Run `run.cmd` from this directory; it uses MSVC14.44 x86 and includes the actual production Raster::Triangle source from the depth-capture worktree.

Validated exact environment opt-in, unchanged0x7E fatal for both enabled/disabled cases, raw float32 negative-zero and NaN payload preservation, absent register entries and window bounds, complete pixel-program dump and end marker, and unchanged register inputs. No GPU memory service is supplied; an extra guest memory translation/access would fail service resolution.

`sample.log` is synthetic harness output, not a guest workload capture. Tests were compiled with /W4 /WX.
