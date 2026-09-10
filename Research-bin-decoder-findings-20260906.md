> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/bin_decoder_findings_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# DRAW_INDX_BIN rejection investigation

Run: tmp/render_deterioration_20260906/render_20260906_114809.log,
fatal at89.432333 seconds. No production code changed during this investigation.

## Established decoder defect

CERF Imx51Gpu3dDraw::Draw reads operand3 as size and rejects size&0xFF000000
(cerf/socs/imx51/imx51_gpu3d_draw.cpp:175 on codex/gpu-depth16). NXP's
VGT_BIN_SIZE has a24-bit NUM_WORDS field, six reserved bits, bit30 FACENESS_FETCH,
and bit31 FACENESS_RESET. Thus0x80000003 is count3, reset1, fetch0, reserved0.
This is a valid field encoding, not intrinsically a giant or malformed size.

Primary definition:
https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2274-L2292

The actual SYNC2 librenderboy helper0x41CD160C constructs this exact value.
Its packet shape is C0053400 /0 /0003C004 /0 /80000003 /scratch+50 /6.
The scratch initialization sets those index bytes to zero. Full original ARM
evidence and caveats: tmp/bin_guest_20260906.md and its disassembly artifacts.
This strongly favors deliberate command flags over corrupt framing/memory.

## Why masking the high bit is insufficient

CERF validates/maps bin data but discards the returned span; it does not consume
bin records to implement prefetched visibility/faceness. It does not model the
RESET/FETCH transition. Its existing all-equal-index dummy detection occurs only
after the invalid blanket flag rejection and bin memory access.

The ordinary guest draw emitters also construct RESET/FETCH, so this cannot be
handled as a universally ignorable marker. VGT_DRAW_INITIATOR faceness selectors
are independently defined as NONE/FETCH/BACKFACE/FRONTFACE. Current CERF rejects
nonzero selectors, but that alone does not establish all flag side effects are
irrelevant. Do not change guest completion or fabricate a successful draw.

NXP's own MMU workaround emits null DRAW_INDX_BIN draws:
https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_yamato.c#L281-L304
That example uses unflagged size3; it corroborates dummy packet structure, not
the exact semantics of the flagged guest variant.

## Remaining runtime evidence

The current fatal records operand3 only. Capture packet address/header/all raw
operands, bin-base offset, draw initiator, current bin bounds, raster controls,
and the validated index bytes to establish whether this is the zero-index helper
or ordinary geometry. Record existing host state only where possible; avoid
additional unbounded translations/reads while reporting failure.

Do not multiply NUM_WORDS by4 based on the name: the guest uses index extent6
for three16-bit indices. Bin offsets advance by batch vertex count rounded4,
consistent with existing one-byte-per-vertex output. Exact extent/culling semantics
must follow the emitted path, not the generic name.

## Implementation and validation order

1. Decode count, reserved bits, FETCH and RESET separately; retain flags.
2. Confirm the failing runtime packet against the helper signature and identify
   the required faceness-state effect before executing flagged variants.
3. Keep actual geometry and dummy transitions distinct; account for bin contents,
   bin bounds, faceness selector, and supported raster state. If full software
   processing can replace a hardware culling optimization, prove output and
   shader-side-effect equivalence for that supported path before using it.
4. Tests: flagged/unflagged helper variants, reserved-bit rejection, truncated
   operands, index/bin extents, nondegenerate draws with equal low count, and
   sequences crossing RESET/FETCH transitions. Keep tests uncommitted.
5. Cold Navigation acceptance with retained logs/captures. A different halt alone
   does not prove all preceding geometry was correct.
