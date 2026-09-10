> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/depth_guest_trace_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC2 guest depth trace — 2026-09-06

Read-only guest-ROM reverse engineering; no production changes. IDA tools were not callable in this session; evidence is Capstone decoding of original ARM PE bytes using existing `tmp/gpu_draws/rb_inspect.py`. Addresses are preferred-image VAs, not relocated runtime addresses.

Binary identity from prior extraction evidence: `tmp/fresh_extract3/fs/Windows/librenderboy.dll`, SHA256 `e10140b08f7c9a43b049f35982a22e1e87850120e6b9acc5a1d9eabeca154949`; `libGLESv2.dll`, SHA256 `81670fefd3cb2e09498b133e7731028c053a38019aae8b0131fe80cd7719876d`.

## Clear path: direct Z430 guest evidence

**High confidence:** exported `rb_primitive_clear` begins at `0x41CD2178`. If context+0xD4 depth surface is nonnull, its clear mask includes bit value2, and cached context+0x338 depth-control has bit value4 (write enable), instructions `0x41CD2370–2394` assign **0x7E** to r5. Instructions `0x41CD2440–2448` emit SET_CONSTANT `0xC0012D00`, destination `0x40200`, then r5. This is the actual guest library emitting RB_DEPTHCONTROL=0x7E for a clear, stronger evidence than resemblance to Mesa. It still does not prove that this particular runtime draw came from this function without capture correspondence.

Stencil-clear mask value4 additionally ORs 0x8701 only when depth-surface format index is0xD (`0x41CD2398–23BC`). The observed0x7E does not request stencil clear.

**Important difference from the Mesa example:** the guest emits **ZSCALE=clear-depth float and ZOFFSET=0**, at `0x41CD2628–2648`, destination0x40113 (registers0x2113/14). `rb_clear_depth` at0x41CD9320 stores its float argument bits directly in context+0x2C4. VTE is0x43F (`0x41CD25DC–25F8`). Do not implement a special-case ZSCALE0 clear based on a related driver's example. The clear geometry/export Z must be captured; a constant1 is plausible but remains unverified.

Other identifying state: scissor to surface dimensions unless restricted (`0x41CD251C–2578`); color mask is zero unless requested color clear and color target exists (`0x41CD23C0–23E0`, emitted0x41CD2678–2690); draw packet0xC0032200 with initiator0x30008, address from global object+0x38, count6 (`0x41CD26A8–26E0`).

Annotated original disassembly: `tmp/depth_guest_disasm_20260906.txt`.

## Format and system allocation

`libGLESv2!glRenderbufferStorage` at0x41BEE700 maps:

| GL format | Library surface index | Hardware DEPTH_INFO bit0 | Storage bytes/element |
|---|---:|---:|---:|
| DEPTH_COMPONENT16=0x81A5 | 0xB | 0 | 2 |
| DEPTH_COMPONENT24_OES=0x81A6 | 0xC | 1 | 4 |
| DEPTH24_STENCIL8_OES=0x88F0 | 0xD | 1 | 4 |

GL mapping is exact branch evidence at0x41BEE784–86C. It calls `rb_surface_alloc` via0x41BF8BEC / IAT0x41BFC1C0 at0x41BEE8C4 with sample count1. `rb_surface_alloc` calls helper0x41CDA5A4; that rounds width and height up to multiples32 (`0x41CDA5F0–5FC`), maps format through byte jump table0x41CDA61C, and stores bytes/element at surface+0x24. Table entries for indices0xB,0xC,0xD select2,4,4 respectively. It stores rounded width at+0x18, rounded height+0x1C, depth+0x20; alloc size is their product times bytes/element (`0x41CDA700–724`). This establishes allocation extents and element sizes, **not depth pixel swizzle**.

`rb_context_setrendertargets` uses its r2 depth surface. At0x41CDB510–538, no depth surface or format0/0xB gives bit0=0; other depth formats give bit0=1, ORed with context+0x1EC. This cached depth attachment is emitted at0x41CDB568–56C adjacent to surface pitch and color info. Existing complete evidence: `tmp/gpu_draws/rb_target_disasm.txt`.

GL symbolic enum definitions verified against primary Khronos headers:
- https://raw.githubusercontent.com/KhronosGroup/OpenGL-Registry/main/api/GLES2/gl2.h
- https://raw.githubusercontent.com/KhronosGroup/OpenGL-Registry/main/api/GLES2/gl2ext.h

New caller/allocation disassembly: `tmp/depth_gles_disasm_20260906.txt`, `tmp/depth_alloc_disasm_20260906.txt`.

## Render-time pitch and depth base construction

The target setter calls helper0x41CD9EF8 with destination **context+0xD8** (`0x41CDB288–2A0`). Helper r6 is that destination. Thus its writes at+0x104/+0x110/+0x114 become context+0x1DC/+0x1E8/+0x1EC: pitch, color base, depth base used by the emitted attachment registers.

On its ordinary binned path, helper takes color/depth bytes per element from the surfaces+0x24 (`0x41CD9FD0–9FE8`) and sample count from surface+0x10 (`0x41CD9FF4`). Candidate bin width r7 and height sl are multiples32; width granularity may increase under a hardware capability bit (`0x41CDA010–030`). It budgets color and depth footprints together, then records chosen width into destination+0x104 (`0x41CDA240`). Color base comes from global+0x1C (`0x41CDA06C–074`). Depth base is the same base plus color footprint rounded up to4096 (`0x41CDA110–134`, `0x41CDA258–280`). This explains separate depth/color attachments sharing one capacity budget.

**Confidence high for dataflow, medium for naming as GMEM until correlated with capture:** runtime capture must record actual0x2000–2002 register values and command bin offsets. The helper is selecting render-bin footprints, not necessarily the full system allocation's pitch. Applying the full texture's tiled address function directly to GMEM is not established by this evidence.

## Precision status and next evidence

The guest conclusively distinguishes16-bit and24/8 storage. It passes clear depth as a float to viewport state; it does not software-pack that clear to integer depth in this path. Consequently integer conversion rounding/comparison precision remains a hardware question.

For first failing draw capture: attachment registers, raw vertex positions/export Z/W, VTE, Z scale/offset, scissor, color mask, shaders and bin origins, plus depth-control and active copy controls. Match the specific clear signature above. That can establish which allocation path applies without guessing.

For physical probing: compare color outcomes of overlapping constant-depth triangles at adjacent float values for LESS/EQUAL/LEQUAL, distinguish geometry-vs-clear initialized depth, and query/report actual GL depth/stencil bits and requested attachment format. Those results identify quantization; color readback alone cannot recover physical depth swizzle. A system depth resolve/readback or known driver memory-copy path must separately establish byte layout and stencil placement.

No claim here that color tiling equals depth tiling, that GMEM uses system-resource swizzle, or that exact precision is already resolved.

## Bounded follow-up: backing preservation and read access

Additional original disassembly: `tmp/depth_store_disasm_20260906.txt`. Scope was existing clear-helper calls, target binding, and exported surface lock; no broad binary scan.

1. Target binding explicitly registers a **second GMEM shadow** for the depth surface. At `0x41CDB6E0–778`, r7 is the depth surface, fields include its backing memory descriptor at+0x28, stride in bytes from rounded width times bytes/element times sample count, bits/element from bytes/element shifted3, and final stack argument1. The call `0x41CE5DCC` resolves through IAT0x41CEC098 to imported **gsl_context_bind_gmem_shadow**. The analogous color call uses final argument0 at0x41CDB6B8–6DC. This establishes actual guest use of shared GMEM with separately backed color/depth shadows; preserving only a host float depth array cannot satisfy this path.

2. The clear routine's depth-preservation call `0x41CD232C -> 0x41CD78D0` selects context depth surface+0xD4 and depth base+0x1EC (`0x41CD78E8–78F8`), builds a region via0x41CD5A38, and invokes0x41CD5B00 (`0x41CD795C–7998`). That constructs source/destination descriptors carrying element size, format, pitch, address, and rectangles, then calls generic draw-copy0x41CCADC4 at0x41CD5CB0. In that function, `0x41CCAF98–AFDC` emits surface/color attachment state and `0x41CCAFE0–AFF8` explicitly disables depth testing. This is direct evidence that a depth-preservation operation can reinterpret attachment bytes through a color-style path. Exact transfer direction and format permutation should be verified with captured packets before implementation.

3. `rb_surface_lock` checks whether its surface is the bound color **or depth** surface (`0x41CDBA3C–74`), synchronizes through0x41CD7894 and0x41CCC088, then allocates a CPU buffer sized rounded width * bytes/element * height. For a non-write-only lock it calls imported **gsl_memory_read**, thunk0x41CE5DDC/IAT0x41CEC094 (`0x41CDBAA4–BAE4`). There is no depth-specific pixel conversion in this exported lock body. This offers a concrete possible physical probe route: obtain the actual depth surface handle, synchronize through its own driver, lock/read its backing bytes, and correlate controlled depth clears with returned words. It does **not** establish how to obtain the GLES internal handle safely or guarantee that an arbitrary lock mode returns linearized depth pixels.

No packed24/8 shift/mask was found in these bounded paths. Precision and stencil-bit placement remain unresolved by this follow-up. A native probe that only uses GLES color readback remains sufficient for comparison quantization; recovering packed bytes requires the additional verified surface-handle/read path above.
