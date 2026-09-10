> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/selector_findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# librenderboy tiled-address selector provenance

Binary: `tmp/fresh_extract3/fs/Windows/librenderboy.dll`, preferred virtual addresses, unchanged original ARM code. Research artifacts only.

## Proven: zero selector is the 2D/cubemap layout branch

Layout constructor `0x41CE3440` has arguments `(width, height, depth, elementBytes, flags, outputDescriptor)`. Prologue saves 36 bytes and reserves64 bytes. Thus `LDR sl,[sp,#0x64]` at345C obtains incoming stack0 (flags); `LDR r4,[sp,#0x68]` at3498 obtains incoming stack4 (descriptor).

At `0x41CE353C–0x41CE3548` it performs `TST sl,#0x20; MOVNE r3,#1; MOVEQ r3,#0; STR r3,[r4,#8]`. **Descriptor+8 is exactly boolean flag0x20.** At34AC–34B0 descriptor+4 is boolean flag8 (separate compressed/block-layout selection). At3504 descriptor+0xC is elementBytes. At3508–352C descriptor word0 becomes tiled iff width>=8, height>=8, and flag2 clear.

Explicit 2D constructor `0x41CDEC74` calls exported `rb_texture_get2dimage` at `0x41CDEC90`. It sets depth=1 at41CDECA8/B8, sets flags1 or0x41 at41CDECB4–CCCC, and calls41CDD7B0 at41CDECDC. In the uncompressed path that wrapper loads flags from parameter-struct+0xC at41CDD87C, places them at incoming stack0 at41CDD898, and calls layout constructor41CE3440 at41CDD89C. Neither flags choice contains0x20: output descriptor+8 is0. This same path sets tile flag for512x512 uncompressed images.

Explicit 3D counterpart `0x41CDEE24` calls exported `rb_texture_get3dimage` at41CDEE40. It reads depth from image+4 at41CDEE58, selects flags0x21 or0x61 at41CDEE60–78 and invokes the same wrapper at41CDEE8C. Both contain0x20: descriptor+8 is1. Cube constructor41CDED34 selects0x11/0x51, zero selector; faces are handled separately.

Additional optimized paths independently confirm the distinction: 2D `0x41CDF24C` calls get2dimage at41CDF26C and constructor at41CDF2F8 with9/0x49; 3D `0x41CDF88C` calls get3dimage at41CDF8B0 and constructor at41CDF93C with0x29/0x69. Other linear paths select3/0x43 vs0x23/0x63, again preserving the dimension bit.

Upload at41CE01A8 passes its backing layout descriptor r4 through stack0xC to41CE4A5C at41CE04C4. That wrapper loads descriptor+8 at41CE4BE0 and passes it as stack0xC at41CE4C04 to41CE3AC4 at41CE4C2C. Existing readback research traces this to address helper41CE393C r0. The selector is not a guess based on the address expression ignoring z: it has a concrete 2D/3D constructor provenance.

## Scope

High confidence that the validated zero-selector address formula is this exact guest driver's 2D tiled pixel layout (also cube-face layout). The captured Navigation texture has already been decoded as2D; compare that hardware dimension decoding separately with pinned register definitions. This trace does not claim to have recovered the original live high-level texture object from the RAM capture. The structure offsets refer to distinct software descriptors, not raw GPU fetch words.

Disassembly: `selector_construction_disasm.txt`. No production changes, new commits, or modified baselines.

## Captured hardware descriptor cross-check

Captured words at4800..4805 are `84000002 93BDC80F 003FE1FF 010000A6 00000000 00000200`. Tool decoding gives TILED1, pitch512, dimension1. Pinned Mesa `mesa_a2xx.xml` lines1818–1819 define pitch and tiled; lines1864 and1769–1773 define dimension1 as2D. This independently matches the software constructor provenance. Swizzle decodes3,2,1,0: with the existing low-to-high raw4444 fetch, output is high-to-low RGBA, matching the now-proven GLES readback convention.
