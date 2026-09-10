> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/readback_research_findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# librenderboy CPU tiled read/write research

Research binary: `tmp/fresh_extract3/fs/Windows/librenderboy.dll`, original ARM instructions. Outputs ignored/uncommitted. No production changes.

## Concrete CPU tile address routine found

`rb_surface_read` (`0x41CDBBD0`) calls `0x41CE4D90` at `0x41CDBCD0` on the surface's backing texture path (`surface+0x48` non-null, texture+0x73C bit0 set). That helper loops over pixels for a nonzero descriptor word0, calling `0x41CE393C` and reading the returned pointer. For two-byte elements: call `0x41CE5098`, `LDRH [r0]` at `0x41CE509C`, `STRH [sb],#2` at `0x41CE50A8`.

The paired upload helper `0x41CE3AC4` calls the SAME address routine and writes the returned pointer. Two-byte case: call `0x41CE3D2C`; `LDRH [sl],#2` at `0x41CE3D30`; `STRH [r0]` at `0x41CE3D3C`. `0x41CE4A5C` selects this helper at `0x41CE4C2C` when descriptor word0 is nonzero. Parent independently traced `rb_texture_loadimage -> 0x41CE0EC0 -> 0x41CE01A8 -> 0x41CE4A5C`.

This is executable guest evidence for a CPU tile address transformation, stronger than inferring it from related chips or render-bin documentation.

## Address helper parameter provenance

`0x41CE393C` saves nine registers (36 bytes), so its stack loads at +0x24 onward are original entry arguments5 onward:

| Input | Readback caller source | Interpretation/evidence |
|---|---|---|
| r0 | descriptor+8 | selects two address branches; zero branch translated below |
| r1 | descriptor+4 | only used by nonzero-r0 branch |
| r2 | descriptor/mip+0x14 + sliceStride*slice + backing base | address base; helper consumes it shifted right3 before final permutation |
| r3 | descriptor/mip+0x2C | pitch in elements (row indexing shifts right5) |
| stack0 | descriptor/mip+0x1C | only nonzero-r0 branch uses this dimension |
| stack4 | constant2 in 2-byte loop | bytes per element; sibling loops pass1,3,4,6,8,12,16 |
| stack8 | x + descriptor/mip+0x38 | x coordinate, caller increments per element |
| stack12 | y + descriptor/mip+0x3C | y coordinate, caller increments per row |
| stack16 | z + descriptor/mip+0x40 | nonzero-r0 branch only |

Do not conflate caller `0x41CE4A5C` r0=0 with address helper r0=0: the latter comes from descriptor+8. The zero branch is consistent with 2D addressing; descriptor construction still needs tracing to prove workload mode.

## Verified zero-selector formula

`readback_research_verify.py::address(base,pitch,bpp,x,y)` is a direct arithmetic transcription of `0x41CE3A1C–0x41CE3ABC`, not production code. The formula supports only this branch; nonzero selector is not translated. It uses 32-element macro coordinates plus element-size-dependent micro addressing and final address-bit redistribution. Preserve arithmetic base handling until base alignment assumptions are proven; do not simply assume `base + address(0,...)` for arbitrary pointers.

Tests ran the ORIGINAL ARM machine code in Unicorn, with the same register/stack arguments, and compared the transcription:

- 7,500 deterministic randomized cases passed, bytes/element1,2,4,8,16, pitches32,64,128,512,800, three bases including0x93BDC000, coordinates through512 rows.
- Two-byte element address uniqueness and alignment passed for32x32,64x64,512x512,800x480. All addresses were within allocation rounded up to4096 bytes.
- Exact dense-area bound is WRONG for some sizes:32x32 has max element address3070 and800x480 has769022.512x512 is dense with max524286. This was observed and the allocation assertion corrected accordingly, not hidden.
- Row0 two-byte samples: x0..7 map0,2,...14; x8..15 map64,66,...78; x32 maps1024.

Unicorn installed only into ignored `tmp/gpu_research_20260905/python_deps`. Test script and disassembly are uncommitted probes.

## Format2 readback establishes nibble order

`rb_surface_read` loads **surface+0x14** at `0x41CDBCE8`; compares with2 at `0x41CDBCF8`; branches to `0x41CDBF38`. Inner loop at `0x41CDBF4C–0x41CDBF8C` loads a16-bit element, writes nibble bits12..15 to output byte0, bits8..11 to byte1, bits4..7 to byte2, bits0..3 to byte3, replicating each nibble (`n | n<<4`). Equivalent logical RGBA4444 if the destination four-byte output is RGBA; the neighboring RGB565 conversion writes red-high5 to byte0 and low5 to byte2, supporting that identification.

Parent independently found the render-target surface-format index2 emits hardware color format0 and swap3. Thus the same index ties the captured Navigation target to this nibble conversion; this does not establish swap3 semantics for every other hardware format.

## Misleading export corrected

`rb_texture_get2dimage` at `0x41CE117C` is only `ADD r0,r0,#4; BX lr`. It returns an embedded descriptor, not pixels and not a readback operation. The useful CPU conversion was reached through `rb_surface_read`.

Ghidra decompilation could not load its OSGi script; conclusions here use Capstone disassembly and original-code execution, not failed pseudocode output.
