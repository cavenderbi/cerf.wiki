> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/bin_replay_experiment/MIP_LAYOUT.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Same-chip packed mip layout evidence — 2026-09-06

## Scope and confidence

High confidence, code-derived: the captured tiled uncompressed 32x32 two-byte texture uses a separate level-zero page and a single packed tail page for levels 1–5. This conclusion comes from the i.MX51 Linux userspace driver, not an assumption that Xenos and Yamato are interchangeable. This is not a physical memory capture or proof of all texture layouts.

Primary binary: https://download.ossystems.com.br/bsp/freescale/source/amd-gpu-bin-mx51-11.09.01.bin
Extracted binary: references/gpu_source_expansion_20260906/libGLESv2.so.2
SHA256: 3198838BA49B5075ABD5893B417BFB4F1DFEE8EB838B61CC483078EB9690E80B
Addresses below are Ghidra addresses with image base 0x10000. Subtract 0x10000 for ELF symbol values.

## Decisive source locations

- rb_texture2d_tile 0x000DF398: selects rb_init_tile_info(width,height,1,bytes_per_pixel,0x41,layout) when mipmapping is enabled for an uncompressed texture. Artifact mip_resident.txt.
- rb_init_tile_info 0x000E7AA8: uncompressed tile width/height granularity32, tail threshold16, allocation minimum4096 bytes. Per-level layout records advance0x30 bytes. First tail level is layout[0x95]; packed membership is layout[0x96]. Artifact mip_init.txt.
- rb_mathfn_pow2dim 0x000C8E7C: returns next power-of-two size, not logarithm. Artifact mip_pow2.txt.
- rb_untile_texture 0x000E6E4C: adds per-level X/Y origins to coordinates before tiled-address function0x000E5CA0, and adds level allocation offset before that address function. Artifact mip_alloc.txt.
- rb_texture_make_resident 0x000DD780: if packed membership bit0 is clear, image+0x294 gets GPU allocation base(image+0x26C) plus level1 offset(image+0x44). Artifact mip_resident.txt.
- rb_patch_sampler 0x000C9624: loads image+0x294 and writes descriptor word5 high20 bits from that address; writes PACKED_MIPS from image+0x290. Artifact mip_patch.txt.

The descriptor field naming is corroborated by Mesa A2xx XML: SQ_TEX word5 PACKED_MIPS bit11 and MIP_ADDRESS bits12–31:
https://gitlab.freedesktop.org/mesa/mesa/-/blob/main/src/freedreno/registers/adreno/a2xx.xml
Local cache references/gpu_research_20260905/mesa_a2xx.xml lines1865–1866. Cached Mesa fd2_texture.c does not set PACKED_MIPS, and is not used to establish packed layout.

## Relevant decompiled passages

Initializer first marks a tail when the smaller current dimension is <=16 and packing is allowed (flags&4 clear). It saves the first tail level, then computes r=current_level-first_tail_level:

    if ((int)uVar13 < 3) {
      iStack_8c = 0;
      uStack_70 = 0x10 >> (uVar13 & 0xff);
    } else {
      if ((int)uVar5 < (int)uVar4) uVar5 = uVar4;
      iStack_8c = (int)uVar5 >> (uVar13 - 2 & 0xff);
      uStack_70 = 0;
    }
    if (bVar1) {
      puVar11[0xe] += iStack_8c;
      puVar11[0xf] += uStack_70;
    } else {
      puVar11[0xe] += uStack_70;
      puVar11[0xf] += iStack_8c;
    }

For a square texture bVar1 is false. uVar5/uVar4 are rounded dimensions of the first tail level. The per-level pitch stays32 after entering the packed tail.

Sampler pointer assembly:

    uVar14 = *(uint *)(iVar16 + 0x294);
    *(uint *)(pbVar15 + 0x14) = *(uint *)(pbVar15 + 0x14) & 0xfff | uVar14 & 0xfffff000;

## Tool-evaluated captured case

Descriptor: 80404802 9085080A 0003E01F 00A80400 00000140 90851A00
Base address=90850000; explicit mip address=90851000. Always honor the explicit mip address; do not assume contiguous allocation in the renderer.

| Level | Dimensions | Address origin | X,Y origin before tiling | Pitch |
|---|---|---|---|---|
| 0 |32x32|base pointer|0,0|32|
| 1 |16x16|mip pointer|16,0|32|
| 2 |8x8|mip pointer|8,0|32|
| 3 |4x4|mip pointer|4,0|32|
| 4 |2x2|mip pointer|0,8|32|
| 5 |1x1|mip pointer|0,4|32|

Python tool evaluation used r=level-1, (16>>r,0) for r<3, otherwise (0,16>>(r-2)). This matches the decompiled initializer after specializing its explicit inputs to the captured square uncompressed case. The sampler must apply per-level wrapping/clamping and bilinear neighbors in logical level coordinates before adding these packing origins.

## Limits

This establishes storage addressing for this shape and format class. It does not establish hardware LOD precision, trilinear rounding, anisotropy, compressed tails, nonsquare packing, or helper-lane derivative behavior. No renderer files or guest media were modified during this audit. Ghidra text is retained as uncommitted research artifacts.

## RGBA packed mip extension — 2026-09-07

Navigation capture navigation_20260907_105926.log:32358–32372 identifies mip format rejection at 118.136826 seconds. Descriptor `81004802 93E79806 000FE07F 00A80D10 000001C0 93E89A00`, instruction `10001001 1FFFF688 00000002`. Tool decode: 128x128, pitch128, format6, identity RGBA swizzle, max mip7, packed2D, bilinear spatial/trilinear mip filters. Gradients present. NXP yamato_enum.h explicitly names format6 FMT_8_8_8_8 (same pinned source used elsewhere); this is not another shader opcode.

Source-derived extension: rb_texture2d_tile 0xDF398 passes uncompressed bytes-per-texel to rb_init_tile_info 0xE7AA8. In uncompressed initialization `param_6[3] = param_4`, alignment mask is ~31, minimum side32, tail threshold16. `uStack_3c = uVar13 * 0x400`, clamped to minimum0x1000; allocation rounds `bytes * aligned_height * aligned_width` to this granularity. For four-byte texels the granularity remains4096. Square packed origins depend on mip dimensions, not byte size. Existing CERF allocation loop and tiled-address helper both already include bytes-per-texel, so no alternate layout is required for RGBA.

Relevant visible decompiled passages are retained in mip_init.txt and mip_resident.txt; exact primary package URL/hash and Ghidra addresses are above. Tiled texel permutation additionally derives from Ford SYNC2 librenderboy.dll 0x41CE3A1C–0x41CE3ABC and is implemented by Imx51Gpu3dTiledAddress with byte-dependent macro/micro terms. Existing four-byte non-mip sampling uses the same helper; new tests must exercise that physical path with nonuniform RGBA values.

Tool-computed 128 RGBA levels1..7 offsets relative to explicit mip pointer: 0,4000,5000,5000,5000,5000,5000 (hex); pitches64,32,32,32,32,32,32. Tail levels3..7 origins16/0,8/0,4/0,0/8,0/4. 512 RGBA offsets1..9: 0,40000,50000,54000,55000,55000,55000,55000,55000. These are deliberately different from two-byte chains; base and mip descriptors remain independent pointers.

Implementation on codex/gpu-rgba-mips (parent ad6c1bfd) allows mip format6 alongside10 only. Other format/layout/LOD restrictions remain unchanged. Confidence is high in this driver-derived square layout; hardware-specific LOD quantization remains the prior limitation. Physical Navigation rerun remains necessary to establish the next visible result, independent of unit tests.
