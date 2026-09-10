> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_results_20260906/commands/report.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Physical faceness command analysis - 2026-09-06

Source: `tmp/physical_probes_20260906_return/faceness_20260906_145031_00`. Read-only analysis; no GPU emulation changes.

## Framing and capture limits

All 36 nonempty snapshots (primary + tile for each of 18 submitted phases) decode to exact packet boundaries: 1,948 packets, zero truncated packets and zero TYPE1 packets. The 72 finished/readback records are zero-used buffers; there are no binary command files for them. Captured spans are not truncated, but they remain partial current-buffer snapshots, not full submission histories. Register state is tracked only within each file. A missing tile-local face-base write is unknown inherited state, not address zero.

`decode.py` implements documented PM4 TYPE0 increment/same-register and TYPE3 count framing, plus SET_CONSTANT register mapping, from NXP released definitions as used in CERF imx51_gpu3d_packet.cpp/imx51_gpu3d.cpp. `packets.json` includes every payload and local draw state; `decoded.txt` all packets; `selected.txt` relevant state/draw packets. It never scans for opcodes inside payload or follows uncaptured pointers.

No EVENT_WRITE (0x46), INDIRECT_BUFFER (0x3F), or INDIRECT_BUFFER_PFD (0x37) packets occur in these spans. This does not establish absence from submission/finalization glue. Consequently FACENESS_FLUSH timing is unresolved.

## Per-case summary

Face writes occur in primary state C0810004/C0810000 for GL_FRONT culling, F0810004/F0810000 for GL_BACK; bit31 FACE_WRITE and bit30 FACE_KILL are set. No-cull primary state40890004/40890000 has FACE_KILL set and FACE_WRITE clear. Every primary span writes PA_SU_FACE_DATA=90C88000. The main analysis confirms this is the captured allocation.

| Case | Primary draw mode | Tile reset flags/selector | Real tile count/offset/extent/selector |
|---|---|---|---|
|0|40890004|80000003/0|3/0/3/0; 6/4/6/0|
|1|C0810004|C0000003/1|3/0/3/3; 6/4/6/3|
|2|F0810004|C0000003/1|3/0/3/2; 6/4/6/2|
|3|40890000|80000003/0|3/0/3/0; 6/4/6/0|
|4|C0810000|C0000003/1|3/0/3/3; 6/4/6/3|
|5|F0810000|C0000003/1|3/0/3/2; 6/4/6/2|
|6|40890004|80000003/0|4/0/4/0; 4/4/4/0|
|7|C0810004|C0000003/1|4/0/4/3; 4/4/4/3|
|8|F0810004|C0000003/1|4/0/4/2; 4/4/4/2|
|9|40890000|80000003/0|4/0/4/0; 4/4/4/0|
|10|C0810000|C0000003/1|4/0/4/3; 4/4/4/3|
|11|F0810000|C0000003/1|4/0/4/2; 4/4/4/2|
|12|40890004|C0000006/0|6/0/6/0; 9/8/9/0|
|13|C0810004|C0000003/1|6/0/6/3; 9/8/9/3|
|14|F0810004|C0000003/1|6/0/6/2; 9/8/9/2|
|15|40890000|C0000006/0|6/0/6/0; 9/8/9/0|
|16|C0810000|C0000003/1|6/0/6/3; 9/8/9/3|
|17|F0810000|C0000003/1|6/0/6/2; 9/8/9/2|


All 18 cases contain RESET. Twelve cull-enabled cases use RESET+FETCH with selector1 on a helper; four no-cull list/strip cases use RESET alone with selector0 on a helper; two no-cull fan cases place RESET+FETCH selector0 directly on the real first draw. All real tile draws set FETCH, including selector NONE. Selector3 accompanies GL_FRONT culling, selector2 GL_BACK. This shows selector NONE is not a blanket promise of no BIN_SIZE FETCH activity.

The captured GLES fan has already been converted by the guest to triangle-list packets: primary counts6 and9, primitive4; strip stays hardware primitive6 with counts4 and4. This run cannot establish native hardware triangle-fan assembly. BIN offsets0/4 (lists and strips) and0/8 (expanded fans) are bin/visibility ranges, not proven faceness cursor positions.

## Navigation match

Case3 physical tile RESET at the following verified packet reproduces Navigation mode00890000 and all non-address fields. Different memory allocation addresses are expected. It is a correctly framed native-driver packet accepted by physical hardware; unsupported opcode/misaligned framing is not a credible explanation for this specific reset packet. Its state transition still must be implemented, not skipped.

```
9228E46C C0053400 00000000 0003C004 00000000 80000003 90C87050 00000006
PA_SU_SC_MODE_CNTL=00890000
```


## Packing model supported by all twelve face-producing cases

The primary order is helper BIN triangle, real draw A, helper BIN triangle, helper BIN triangle, real draw B, helper BIN triangle. Counting one bit for each assembled triangle, including each helper, produces7 list bits,8 strip bits,9 expanded-fan bits. LSB-first ordering with1=front for nonzero-area application triangles exactly reproduces every complete captured face allocation (all remaining bytes zero). `fit_bits.py` verifies this; `bit_model.json` records each predicted/observed value.

Application triangle slots: lists1,4,5; strips1,2,5,6; expanded fans1,2,5,6,7. Actual zero-area slots5(list),5(strip),5+7(fan) correlate with the jointly changed ZERO_AREA_FACE and CLAMPED_FACE controls:0 for front-cull producer mode,1 for back-cull producer mode. Inbounds degenerate geometry makes ZERO_AREA_FACE the strong explanation, but this run does not isolate that control from CLAMPED_FACE. FrontFace reverses the other application bits. The four helper slots equal the winding flag (0 forCCW,1 forCW), independent of ZERO_AREA_FACE. This establishes a strong model for these short streams, including byte-boundary crossing and degenerate advancement.

The helper bit rule is observational, not a general hardware rule. Its index/vertex address is referenced but those bytes were not physically captured. The exception could involve helper geometry, clamped behavior, or special BIN state; do not manufacture helper facing from host glFrontFace alone. Existing guest-ROM helper analysis is additional evidence, not proof of the live physical bytes.

## Remaining limits

No word boundary beyond bit8, long stream, native fan, clipping, partial-word preservation, arbitrary reset position, repeated tile replay, or independent cache invalidation was tested. The reset appears accepted and the face stream consumption yields correct controlled images, but precise cursor origin/reset timing and helper semantics still need a targeted capture or authoritative guest/hardware evidence. Current snapshots cannot prove the full end-of-frame event/fence protocol.
