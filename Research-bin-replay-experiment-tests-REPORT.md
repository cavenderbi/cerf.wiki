> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/bin_replay_experiment_tests/REPORT.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# BIN visibility experiment validation

These tests remain uncommitted. They compile and invoke the actual experimental renderer header, rather than a Python mirror. Run `generate.py`, then `run.cmd` from this directory. `evidence.json` records the tested header SHA256, physical bytes, byte offsets, and candidate register writes.

## Result

The narrowed X/Y header passes all 12 physical-byte X-boundary correlation cases and all 4 visible-triangle guard-zero bounds cases, compiled with MSVC Win32 C++20 /W4 /WX. This validates the measured triplets and basic inclusive overlap, not arbitrary BIN behavior.

The first proposed three-axis interpretation conflicts with existing captures. Physical case6 contains visible triplets such as `50 51 58`: their high two bits are 1. Candidate tile minimum/maximum register writes have guard fields zero, including `0x11`, `0x19`, and `0x21`. Comparing the byte's high-two-bit value as an ordinary coordinate against that zero register field would reject these triangles. The initial twelve tests deliberately allowed the full high-axis interval and therefore could not detect this defect. Four actual guard-zero bounds tests were added; by their execution the implementation had been narrowed to X/Y and they passed. The original three-axis failure is code-derived, not represented as an executed failing test run.

The revised implementation treats high byte value 1 and zero register guard fields as an explicitly restricted captured subset. General guard semantics remain unresolved. The physical source files are untouched.

## Evidence and scope

Inputs are B023_00 case6/9/10 finished bin1 allocations under `tmp/physical_probes_20260906_render_return/RUN_20260906_174030_00`, resolved through PROBE.TXT FILE_MAP. Tested application triangles are 17,37,47,67. Case6 must admit their right-edge fragments. Stale cases9/10 retain triangle17 but lose 37/47/67, matching the independently measured image difference of three 768-pixel fragments per failing case. The stale-case expected rejection is a diagnostic consistency test, not desired final renderer behavior.

Register writes are decoded from the finished primary allocation beginning at the independently captured submitted used boundary through the last changed dword. These are candidate replay-tail commands, not a hardware execution trace. In particular, unchanged suffixes of later cases do not prove absence of submission. The bounds tests select the captured column1 and appropriate row values; they do not reconstruct all draw-to-tile execution associations.

Relevant prior analysis: `tmp/faceness_suite_decode_20260906/report.md`, `bin_image_correlation.json`, and `tmp/faceness_shader_analysis/application_findings.md`. NXP register definitions name a three-bit GUARD_BAND field, while Mesa calls it GUARD_BAND_MASK; neither supports equating it to the byte's two-bit Z coordinate. Primary Mesa source `references/gpu_research_20260905/mesa_fd2_gmem.c:609–630` establishes coarse X/Y quantization and programs constant Z=0.5 in its binning shader setup.

Not covered: arbitrary high-byte values or guard masks, clipped primitives, strips, shader export side effects, GPU translation faults, producer arithmetic precision, context/snapshot state, or actual Navigation pixels. Test success must not be reported as complete hardware semantics or full rendering validation.
