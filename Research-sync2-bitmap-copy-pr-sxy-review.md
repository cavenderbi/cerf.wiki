> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2-bitmap-copy-pr/sxy-review.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SXY input-mode and comment review

No additional active `G2D_INPUT` value beyond `0` and `2` was established for an `SXY` write.

`G2D_INPUT` is register `0x0F`; `G2D_SXY` is register `0xF2` and contains the source coordinates. These are distinct values.

## Evidence

- The retained 70-second diagnostic run contains 136 executed copy operations: 54 with `INPUT=0` and 82 with `INPUT=2`. All captured source coordinates were `(0,0)`.
- A scan of direct register-writer call sites in the shipped `libOpenVG.dll` identified nine SXY writes across seven emitter functions.
- `FUN_41c6b2fc` explicitly selects `INPUT=0` before its SXY write.
- `FUN_41c61470`, `FUN_41c6c448`, and `FUN_41c718b8` explicitly select `INPUT=2` before their SXY writes.
- The three remaining shared helpers (`FUN_41c69988`, `FUN_41c69ad4`, `FUN_41c69e04`) inherit the input state. Their bodies provide no evidence of a third mode; this is not an exhaustive proof for every caller or workload.
- Other input values occur elsewhere: `1`, `9`, `0x19`, and `0x1B`. In particular, `FUN_41c6c448` and `FUN_41c718b8` restore `0x1B` after the SXY copy. That does not make `0x1B` an observed SXY copy mode.
- SXY itself can contain nonzero coordinates: `FUN_41c6c448` emits `source_y + (source_x << 16)` from its arguments. The initial-screen trace did not exercise nonzero origins.

## Ponytail review

No unnecessary abstraction, dependency, or speculative configuration was found. The fix reuses the existing copy loop and alpha-division helper.

Comment-only cleanup preserves the existing explanations while correcting the false INPUT=2-only trigger claim and documenting the optional alpha conversion. Non-comment source text was verified unchanged. No additional input mode was enabled.
