> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_source_expansion_20260906/RESET_PROOF.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# RESET/FETCH proof ledger — 2026-09-06 follow-up

Research only. Reproducer: `audit_reset_captures.py`; outputs: `reset_capture_audit.json`, `face_application_alignment.json`. Existing physical captures were read without modification. No production changes, emulator runs, USB writes or commits. The latest Navigation tap was performed by the user, not automation.

## What this pass established

### Reset-only is a real non-face tile-pass configuration

Recomputed from the second physical probe's strictly decoded used-range packet corpus: 30 cases and 432 submitted draw observations. Eight cases (0,3,12,15,18,21,24,27) have RESET-only helpers. All eight start with nonzero face allocation data; all eight preserve every captured byte from submitted to finished. All 30 finished allocations equal their later readback captures. No submitted primary-pass draw in this corpus asserts RESET.

Primary face production occurs under FACE_WRITE_ENABLE using ordinary draws and unflagged BIN helpers. RESET occurs in tile passes. This makes replay initialization the strongest driver-derived interpretation, and undermines treating VGT_BIN_SIZE.RESET as an observed prerequisite for every face producer start. It does not disprove an additional invisible write-cursor effect.

The unchanged data argues against a blanket face-allocation clear as RESET-only's externally visible effect in these cases. It is NOT a cache-coherence proof: these are CPU snapshots, and unchanged CPU bytes cannot exclude an unobserved GPU-side write. No reset transition is independently varied in these runs.

Important counterexample to conflating fields: the no-cull tile pass follows RESET-only with ordinary FETCH=1, selector=NONE draws. Navigation's bounded lookahead instead has FETCH=0, selector=NONE. The physical no-cull test therefore does not exactly reproduce Navigation's entire sequence.

Evidence: `tmp/faceness_results2_20260906/commands/packets.json`; physical allocations under `tmp/physical_probes_20260906_return2/faceness2_20260906_152652_00`. Per-case byte counts, modes and reset packet addresses are in the new JSON. The prior decode treats allocation tails separately and does not count them as executed commands.

### The leading helper slot is not optional in the measured packing

Independently compared ONLY application triangle classifications against physical face bytes in the broad suite, excluding helper bits from the comparison itself. Used the 34 non-clipped face-producing cases and their supplied float32 triangle-list vertices. Under the previously measured two intervening helper slots:

| First application bit | Application classification mismatches | Cases with zero mismatches |
|---|---:|---:|
| 0 | 632 | 0/34 |
| 1 | 0 | 34/34 |
| 2 | 623 | 0/34 |

This establishes application alignment at bit 1 for this corpus and defeats simply dropping the initial helper from the storage model. It is a packing constraint, NOT an independent execution trace of the consumer. A consumer could achieve this alignment through helper consumption or other internal sequencing. It does not uniquely prove RESET-before-helper versus an equivalent implementation with different internal bookkeeping. Degenerate classification follows the previously measured rule; clipping remains excluded. Existing image checks show separate split-dependent bin1 anomalies, so zero face-layout mismatches must not be called complete renderer correctness.

Evidence: `tmp/physical_probes_20260906_render_return/RUN_20260906_174030_00/B022_00` through `B030_00`; original filenames resolved through each PROBE.TXT FILE_MAP. New `face_application_alignment.json` retains per-case mismatch counts.

## Navigation-specific dependency

The earlier bounded lookahead already establishes three subsequent ordinary draws with RESET=0, FETCH=0, selector=NONE and unchanged face controls. See `tmp/render_deterioration_20260906/bin_lookahead_findings.md`: packets at 9228F5AC, 9228F75C, 9228F8E8. The capture covers only 256 dwords of 3238 remaining and ends inside a constant packet. It cannot establish a whole-frame absence of future face users.

Original guest emitter `librenderboy.dll` helper 41CD160C records that it emitted RESET; ordinary packet builders at 41CD34F0–3520 and 41CD2D88–2DB8 consequently omit a second RESET. Thus reset is intentionally hoisted into the helper; postponing an invented reset to the next draw would change the sequence. See `tmp/faceness_semantics_20260906.md` and `tmp/bin_guest_20260906.md` for disassembly provenance and exact addresses.

## Why accepting the bit is not an implementation milestone

The independent [code audit](Research-gpu-source-expansion-20260906-reset-subset-audit) found concrete proof gaps in the latest renderer:

* Identical-index BIN helpers return before shader execution and face-state validation. Identical indices alone do not prove absence of shader memory exports.
* Degenerate raster positions return before face-state validation; shader exports can already have written memory before a later raster rejection.
* The C2D fast path bypasses the raster guard, and restored context banks must be considered too.
* Ordinary nondegenerate BIN visibility remains explicitly rejected after vertex processing. Accepting only the reset helper would advance to another unsupported operation, not complete Navigation rendering.

Consequently no production guard was weakened. A future restricted path must validate before side effects at a common draw boundary, account for shader exports and context restoration, and preserve explicit rejection of genuinely unsupported consumers. It must also establish RESET-only's observable effect on ordinary bin state; software guards cannot prove a hardware premise.

## Remaining hypotheses, and distinguishing evidence

| Hypothesis | Status after this pass | Discriminator |
|---|---|---|
| RESET clears the face allocation | Contrary to all eight observed reset-only allocation results; cache caveat retained | Coherent before/after allocation capture around isolated reset |
| RESET initializes tile face-consumer state | Best-supported driver/capture interpretation | Repeated nonuniform face stream with reset independently toggled |
| RESET also changes producer cursor | Neither established nor excluded | Produce a prefix, reset-only, produce a suffix without base/flush changes |
| First helper can be discarded from face packing | Rejected by all 34 application-alignment comparisons | Already discriminated; no new car trip needed |
| Face offset equals ordinary bin byte offset | Contradicted by earlier split captures | Already discriminated in `faceness_suite_decode_20260906/report.md` |
| Helper-only acceptance finishes Navigation | Rejected by code inspection | Ordinary BIN visibility path must be implemented/tested too |

## Next bounded work

1. Determine helper shader memory-export behavior from existing captured instruction/fetch state, distinguishing the exact Navigation helper from the face-producing physical helpers. If the necessary shader inputs are absent, extend a behavior-neutral diagnostic capture rather than assuming a no-op.
2. Validate an ordinary BIN visibility consumer against existing fresh bin0/bin1 application exports, including split offsets and tile boundaries; retain the known quantization disagreement as explicit evidence. This work is useful regardless of RESET semantics.
3. Treat face state as producer storage plus independent replay state. The evidence justifies this separation but not arbitrary reset/flush semantics. Do not initialize an invented universal cursor merely from the flag's name.
4. Before another physical trip, exhaust captured reset/base/flush ordering and available original-driver paths. The minimal remaining hardware experiment would vary RESET/FETCH independently in one bounded batch with durable per-case output, not repeat ordinary Navigation screenshots.

No new source found in this pass settles the full internal state machine. The progress is concrete elimination of candidate behaviors and identification of the exact additional implementation dependencies, rather than a claim of complete hardware proof.
