> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_suite_decode_20260906/report.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Broad rendering return: faceness packing and cursor evidence

Source: `tmp/physical_probes_20260906_render_return/RUN_20260906_174030_00`, FACE groups B022_00–B030_00, cases0–45. No production changes, no USB writes. Reproducers: `tmp/analyze_faceness_suite_20260906.py` and `tmp/analyze_faceness_suite_decode_20260906.py`. Machine-readable evidence: `tmp/faceness_suite_analysis_20260906.json` and `tmp/faceness_suite_decode_20260906/{packing,draws,tails}.json`.

The new evidence supports the previously measured packing and per-tile consumer rewind. It does not establish arbitrary reset placement, flush granularity, or cache coherence, and does not turn allocation snapshots into execution traces.

## Checks and results

* All34 eligible face-producing, non-clipped cases match the prior geometric model exactly. This includes every boundary case30–45 and variable-split cases9/10. Clipped cases are deliberately excluded because clipping can change emitted primitive count; culling-disabled cases are excluded because the driver leaves old face storage in place.
* The model is a contiguous LSB-first bitstream: helper bit, first draw's triangle bits, two helper bits, second draw's triangle bits, final helper bit. No per-draw word alignment is present. Each helper bit equals the front-face winding flag in these captures. Nondegenerate application bits match signed triangle area with the requested winding. Degenerate application bits match back-cull enabled in the measured repeated/collinear cases. These are empirical rules, not a general hardware definition.
* All34 prefixes match through their entire length; unused bits through the first32bytes are zero. Long-marker cases span74bits. Cases6/8/11 and31/33/35/37/39/41/43/45 contain words `4DB65A6C 65A6DB2C 000000DB`; split99 case9 contains `4DB65A6C 65A6DB23 000000DB`; split3 case10 contains `36D969B0 65A6DB2D 000000DB`. These differences are exactly predicted by moving the two inter-draw helper bits, not corruption.
* Every face capture is the full28672-byte allocation. Cases30–33 at736×512 are byte-identical to corresponding cases34–37 at768×512,38–41 at800×512,42–45 at1024×512, including stale allocation tails. A width-dependent faceness packing layout is therefore unsupported by these measurements. Nonzero stale data starts at word8 in these captures; zero prefix padding does not imply clearing the whole allocation.
* All10,044 packets in184 nonempty used-range files decode exactly, with no partial or type1 packet. After-first and submitted overlap, so this is a framing check, not an execution count. All46 tile full allocations are byte-identical submitted→finished.

## Explicit command/cursor evidence

`B027_00/PROBE.TXT` lines387 onward defines case30 and FILE_MAP mappings; case31 follows in the same file. `draws.json` retains byte offsets and operand decoding for every BIN draw.

The submitted tile stream for the long93/117 split contains:

|Draw vertex count|Selector|RESET|FETCH|Bin offset|
|---|---:|---:|---:|---:|
|3 helper|1|1|1|0|
|93 application|2|0|1|0|
|3 helper|1|0|1|0|
|3 helper|1|0|1|0|
|117 application|2|0|1|96|
|3 helper|1|0|1|0|

Unflagged selector0 helpers also surround this sequence and must not be confused with face-consuming helpers. The second application bin offset becomes100 for split99 and4 for split3. The face stream nevertheless remains contiguous at the helper-adjusted bit position. Therefore the explicit BIN offset is not a face-bit cursor; implementing that conflation would fail this corpus.

Candidate primary finalization suffixes are decoded only from the independently known prior used boundary through changed bytes. Cases30/31 show FACENESS_FLUSH event28 followed later by12 tile IB calls; case34 shows12;38/42 show16. Repeated tile IBs contain the same initial RESET+FETCH helper, supporting consumer rewind for each tile replay. As in the previous return, the first helper's own participation and exact reset timing remain inseparable in this workload. The driver has no separately varied reset instruction here.

Cases9/10 have no submitted→finished allocation differences, as can happen when identical finalization commands overwrite retained bytes. This cannot show that no flush or replay occurred. Full allocation tail commands are only candidates: retained, unsubmitted, or CPU-stale data is possible. CPU invalidation remains unverified even after glFinish.

Target field names and event values are independently defined by NXP headers: [VGT and event enums](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L289-L297), [register definitions](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h), [offset definitions](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_offset.h). Those sources provide encodings, not complete cursor semantics. Original guest helper emission and prior evidence are recorded in `tmp/faceness_results2_20260906/commands/report.md`.

## Implications for the renderer

High confidence: preserve a contiguous face producer/consumer stream independent of per-draw bin offsets; account for face-active helpers; do not align each application's face bits to32bits; bound accesses against the mapped face allocation. Keep bit production and tile replay consumption as explicit distinct state. Reproduce the existing34 complete expected prefixes as regression fixtures before implementing a broad claim.

Moderate confidence: reset in the measured first tile helper rewinds the consumer before the measured replay sequence. Repeated identical geometry must survive70→3→70 triangle transitions. The physical run demonstrates both old tail retention and fresh short-prefix replacement, so an emulator cannot treat retained allocation size as the valid stream length.

Unresolved: producer reset trigger, exact FACENESS_FLUSH padding/visibility action, arbitrary helper degeneracy rules, RESET without FETCH, reset midstream, strips/fans/points/lines, clipping expansion, context save/restore, cache invalidation. The present capture does not isolate these controls; do not infer a universal no-op or blanket helper early return.

Parent's independent color validator reports image errors only for unclipped cases9/10, beyond x768. Their raw face prefixes still exactly match the model; this weakens face packing as the direct cause and prioritizes bin visibility export/consumption and split-dependent resource reuse. It does not prove the GPU consumed the CPU-observed prefix. All16 new boundary cases use the same93/117 long split; their success does not independently test the failing99/111 or3/207 splits at each width. No extra physical trip is required to analyze existing bin allocations next.

## Second-bin split isolation (follow-up)

Reproducer `bins.py` and outputs `bins.json`, `bin_image_correlation.json` in this directory use the entire204800-byte bin captures, not the old64KiB prefix. Bin1 has one identical finished/readback hash across cases6–11: `a64d8eab3c04` (full hash in JSON). It retains the successful initial case6's93/117 split representation. Bin0 changes for short and changed-split draws and returns exactly to its case6 hash for8/11. The unchanged bin1 stream is therefore not simply a global failure to capture any changing data.

The color files of cases8/11 are byte-identical to6. Cases9/10 differ from6 at exactly2304pixels each, comprising three768-pixel fragments: x768–799 and y448–494,576–622,832–878. These correspond exactly to source triangles37,47,67 in the seven-row geometry. Parent's independent interior-only validator counts2025 because it excludes edge pixels; both measurements agree spatially.

For a per-vertex visibility-byte interpretation, original successful case6 stores triangle37/47/67 at offsets114/144/204 of bin1. The explicit BIN offsets and source split lengths of both failing cases instead address112/142/202. The resulting triplets are:

|Triangle|Successful bytes|Failing bytes|
|---:|---|---|
|37|50 51 58|58 50 50|
|47|58 59 58|58 58 58|
|67|60 61 60|60 60 60|

The successful triplets contain one low-three-bit x-coordinate1 for the vertex crossing into the first column of bin1; the failing triplets contain only x-coordinate0. Thus a bounding-bin test would reject precisely these right-hand fragments. Triangle17 retains a crossing triplet in both failing cases and its fragment remains visible. This is a concrete address/byte/image correlation, not a complete specification of all visibility-byte bits. Do not infer the high-bit meaning from this small corpus.

The captured export shader bytes have the same SHA256 prefix896ba6cf6327 at every application draw of6–11. Both export-address descriptors are programmed for every draw. For second draws their first words progress from650BDC18/651CA418 (split93) to650BDC19/651CA419 (split99), or650BDC01/651CA401 (split3); the extent constant also changes to117,111,207 respectively. These are consistent with the consumer byte offsets96,100,4. Absence of the second descriptor or its offset update is contradicted by the captured stream. Determining whether the shader's second export instruction executes, cache state prevents visibility, or some other driver/hardware state blocks writes still requires interpretation of the captured shader/control state. No new probe is necessary to continue that analysis.

Implementation constraint: do not copy this physical anomaly into expected faceness semantics. Preserve correct per-draw byte offsets, independent allocations, and application/helper face cursor progression. The measured face prefixes remain correct for9/10. Treat these two physical color outputs as diagnostic stale-bin cases rather than unconditional golden images. A correct renderer must produce fresh visibility for both export destinations or an independently justified equivalent, and should preserve all four right-edge front-facing triangles across all three split patterns. Cache-coherence uncertainty prevents declaring that the observed CPU bytes were unquestionably the GPU's inputs, but the exact three-fragment correlation makes stale second-bin visibility a substantially stronger hypothesis than face packing, scissors, or missing generic rendering.
