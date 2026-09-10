> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/renderboy_format_findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC2 librenderboy format evidence

Binary: `tmp/fresh_extract3/fs/Windows/librenderboy.dll`, SHA256 `e10140b08f7c9a43b049f35982a22e1e87850120e6b9acc5a1d9eabeca154949`.
Addresses below are preferred-image virtual addresses. Research only; no production changes or commits.

## Render target format and swap: direct guest evidence

`rb_context_setrendertargets` at `0x41CDB17C`, specifically `0x41CDB4B0–0x41CDB504`, indexes two tables with the surface field at offset `0x14`. Table `0x41CCAA94` supplies color format; `0x41CCAACC` supplies swap. Instructions at `0x41CDB4F8–0x41CDB500` combine `format | (linear << 6) | (swap << 9) | base`. `0x41CDB540–0x41CDB56C` emits these cached values in a SET_CONSTANT packet. Complete annotated disassembly: `rb_target_disasm.txt`.

| Surface format index | GPU format | GPU swap |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 2 | 1 |
| 2 | 0 | 3 |
| 3 | 0 | 1 |
| 4 | 1 | 3 |
| 5 | 1 | 1 |
| 6 | 5 | 0 |
| 7 | 5 | 0 |
| 8 | 5 | 1 |
| 9 | 9 | 0 |
| 10 | 9 | 0 |
| 11 | 4 | 0 |
| 12 | 5 | 0 |
| 13 | 5 | 0 |

Captured Navigation target `0x93C88600` has GPU format0 and swap3, exactly the pair selected for surface format index2. This establishes an intentional supported driver choice, not corrupt state. It does not alone prove the general permutation of swap3 for every format.

`rb_surface_read` at `0x41CDBF4C–0x41CDBF90` expands a 16-bit pixel into four bytes by taking nibbles at shifts12,8,4,0 respectively and replicating each nibble into both halves of its destination byte. The readback investigation traces this branch to the same surface format index2. This provides a concrete packed representation for this specific format/swap combination; channel names still require establishing the output API convention.

`rb_surface_map_texture2d` at `0x41CDAA30` reads the texture descriptor format at offset8, masks to its low byte at `0x41CDAAA0`, and calls the conversion routine `0x41CDA93C`. Its byte jump table maps input4 to surface index2 (`0x41CDA97C`). Do not conflate this library texture-format enum with the GPU fetch-format enum.

## Channel convention closed through GLES caller

`libGLESv2.dll!glReadPixels` (`0x41BEE180`) reads the same surface+0x14 index at `0x41BEE29C`. Jump table `0x41BEE2C8` sends index2 to `0x41BEE2FC`, selecting `0x1908` (GL_RGBA) and `0x8033` (GL_UNSIGNED_SHORT_4_4_4_4). It accepts the alternate RGBA/UNSIGNED_BYTE pair at `0x41BEE3A0–0x41BEE3AC`. The native-pair comparison produces stack argument0, zero for byte conversion, at `0x41BEE390–0x41BEE3F0`. Call `0x41BEE3F4` goes through thunk `0x41BF88CC`, IAT `0x41BFC0F8`, imported `librenderboy.dll!rb_surface_read`. That routine reads this argument at `0x41CDBC24` and takes its expansion path when zero (`0x41CDBCD8–0x41CDBCE8`). Thus destination bytes are R,G,B,A; the earlier provisional channel convention is now established for surface index2/GPU format0/swap3.

Constants verified against primary Khronos header: https://raw.githubusercontent.com/KhronosGroup/OpenGL-Registry/main/api/GLES2/gl2.h (GL_RGBA, GL_UNSIGNED_BYTE, GL_UNSIGNED_SHORT_4_4_4_4). Caller disassembly: `gles_readpixels_disasm.txt`. `verify_rgba4444.py` executes the original unpack loop in Unicorn for all 65536 packed values and confirms the nibble expansion exactly. No generalization to other swap3 hardware formats is asserted.

GLES binary SHA256: `81670fefd3cb2e09498b133e7731028c053a38019aae8b0131fe80cd7719876d`.

## Dither setter

`rb_state_enables` handles selector8 at `0x41CD8CF4–0x41CD8D14`: enabling ORs `0x1000` into cached color-control at context+`0x340`; disabling clears `0x3000`. This agrees with the primary A2xx definitions and the observed `0x1C27`. No dither matrix or quantization equation is implemented in this setter; hardware receives the control state.

## Texture upload reaches CPU conversion

`rb_texture_loadimage` calls `0x41CE0EC0` at `0x41CE2768`; that routine calls `0x41CE01A8` at `0x41CE1020`. Its non-linear copy branch calls `0x41CE4A5C` at `0x41CE04C4`, while another branch performs row copies. The paired readback/address-helper investigation is recorded separately in `readback_research*` artifacts.

These facts narrow the task from choosing a plausible related-chip layout to reproducing the exact guest driver's address arithmetic and validating its applicability to the captured resource descriptors.

## Offline captured-resource visual check

`rb_texture_preview.py` parses the saved memory regions in `color_ram.state` and reads the captured 512x512 two-byte texture at `0x93BDC000`. It applies the instruction-validated zero-selector address formula and the high-to-low nibble unpacking. `navigation_texture_guest_tiled.png` shows recognizable inverted glyph shapes; `navigation_texture_linear_comparison.png` shows fragmented rows from the same bytes interpreted linearly. Both were visually inspected. This supports the layout hypothesis for the captured resource but does not prove channel labels, orientation at final draw, or native screen correctness. The preview assigns the unpacked bytes to RGBA provisionally. Only eight unique pixel values exist in this resource, so it cannot validate general color conversion or dithering.

Validation of the formula independently executes the original ARM routine, rather than comparing two copies of a derived formula. All 7500 sampled cases passed. See `readback_research_findings.md` for exact bounds, selector provenance, and remaining limitations. No emulator rendering or baseline state was changed.
