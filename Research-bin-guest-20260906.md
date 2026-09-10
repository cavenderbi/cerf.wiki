> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/bin_guest_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Guest DRAW_INDX_BIN evidence — 2026-09-06

Read-only Capstone decoding of original `tmp/fresh_extract3/fs/Windows/librenderboy.dll`, SHA256 e10140b08f7c9a43b049f35982a22e1e87850120e6b9acc5a1d9eabeca154949. Addresses are preferred-image ARM VAs. Evidence files: `tmp/bin_guest_disasm_20260906.txt`, `tmp/bin_guest_setup_20260906.txt`, `tmp/bin_guest_context_20260906.txt`, `tmp/bin_guest_faceness_20260906.txt`.

## Exact deliberate construction of 0x80000003

Internal helper 0x41CD160C accepts context r0, output pointer r1, mode r2. r5=(mode==1) at 0x41CD1618–1624. It emits:

- Header C0053400: 0x41CD162C,1638.
- Payload0 zero: 0x41CD1634,1644.
- Initiator 0x0003C004 | (r5<<8): 0x41CD1630,163C,1640,164C.
- Bin operand zero: 0x41CD1654.
- Size/control: if mode==0, literal3 (1650–165C); otherwise `3 | (r5<<30) | (reset<<31)`, where reset=(((ctx+0x678)&0xC00)==0x400) (1660–1680).
- Index address *(ctx+0xBC)+0x50 (1690–169C).
- Index extent6 (1694,16A0).

Thus mode2 plus the tested context state intentionally emits **0x80000003**. This disproves a blanket assumption that high bits mean malformed extent. Mode1 can emit 0x40000003 or0xC0000003. The helper copies reset state to context flag bit11 at1684–168C.

Parent primary register research identifies bit30 FACENESS_FETCH and bit31 FACENESS_RESET. Guest dataflow independently establishes those bits are constructed control fields, without relying on names from related drivers.

## Zero index proof

Context initialization allocates the scratch object at 0x41CCCE3C–CE50. It emits MEM_WRITE C0173D00 at CE68–CE80, address *(ctx+0xBC). It copies48 bytes (CE7C–CE88), then32 bytes (CE8C–CE9C). At CEA0–CEAC it zeroes12 bytes at command payload offset0x50: r2=12, r1=0, r0=r4+0x20, with r4 already advanced48. Therefore helper's six-byte index read at scratch+0x50 contains three zero16-bit indices, provided the runtime scratch content has not subsequently changed. This is a degenerate triangle, not visible geometry. Capture the actual runtime indices to confirm identity; matching size/control alone is insufficient.

## Call context and ordinary draws

Both exported rb_primitive_drawarrays (0x41CD3118) and rb_primitive_drawelements (0x41CD28A0) surround ordinary draws with this helper. In drawarrays, mode0 is called33CC–33D4 before C0032200; mode1/mode2 selected34 90–34A4 immediately before ordinary binned C0053400. Additional mode1 then mode0 calls3540–355C occur when fp is nonzero. This supports an internal pipeline/faceness transition role, not application geometry. Exact hardware effect of reset/fetch still needs documentation or conservative handling.

The ordinary binned drawarray packet emission34BC–3538 contains bin operand ctx+0x78, low size/count from draw batch, upperbits `(ctx+0x90 | (reset<<1))<<30`; indexbuffer is global object+0x38 and extent=batchcount*2. After draw, ctx+0x78 advances by batchcount and rounds up to4 (3578–3594). Indexed emission2D4C–2DC0 constructs the same controls; offset advances by r8 and rounds up to4 (2DEC–2E0C).

## Units caution

Guest dataflow gives strong evidence low bin size represents one unit per processed vertex and bin start increments one unit per vertex, rounded4. This is compatible with byte-sized pervertex bin output; it does not by itself prove absolute memory-address semantics or permit changing units based solely on a NUM_WORDS register field name. DMA extent6 for three16-bit dummyindices demonstrates that NUM_WORDS nomenclature must not automatically be interpreted as32-bit words. Ordinary drawarray DMA extent=batchcount*2 corroborates bytes for the index extent.

## Bounded next step

Compare failing packet initiator, bin operand and six actual index bytes with helper signature. Preserve RESET/FETCH as decoded flags; do not flatten them into size or silently accept arbitrary flagged draws. A verified zero-bin, three-identical-index helper can be treated as a no-raster-work draw only after accounting for any faceness state transition required by later draws. Keep ordinary flagged binned draws unsupported until their faceness input/output behavior is implemented or proven irrelevant to the selected path.
