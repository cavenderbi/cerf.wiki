> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_source_expansion_20260906/ghidra/FINDINGS.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Headless Ghidra counterpart chase — 2026-09-06

## Scope and provenance

Headless Ghidra 12.1.2, through PyGhidra 3.1.0 and JDK 21. Read-only function decompilation; no renderer implementation or guest image changes. Scripts and raw outputs are alongside this note. Decompiled variable names/types are inferred, not original source declarations.

Linux input: `references/gpu_source_expansion_20260906/libGLESv2.so.2`, SHA256 `3198838BA49B5075ABD5893B417BFB4F1DFEE8EB838B61CC483078EB9690E80B`, recovered from the hash-verified [Freescale package mirror](https://download.ossystems.com.br/bsp/freescale/source/amd-gpu-bin-mx51-11.09.01.bin). See ../PACKAGE_RECOVERY.md for archive provenance and limitations. Guest input: original extracted `tmp/fresh_extract3/fs/Windows/librenderboy.dll`, SHA256 `E10140B08F7C9A43B049F35982A22E1E87850120E6B9ACC5A1D9EABECA154949`.

Linux Ghidra image base is 0x10000: its addresses below are analysis addresses, not raw ELF symbol values. Initial address lookups missed this relocation; initial name lookups sometimes found PLT stubs. Both were followed to actual bodies before drawing conclusions. `linux_counterparts.txt` retains these stubs and their destinations. Java postscript loading failed with OSGi errors; the successful reproducible path is `decompile_headless.py`. Preserve those failure logs as tooling history, not evidence of GPU behavior.

## Matched counterparts

| Original guest address | Linux Ghidra address | Name / evidence |
|---|---|---|
| 0x41CD160C | 0x000CB950 | `rb_insert_workaround_prim`: matching packet fields and three-mode branching |
| 0x41CDC480 | 0x000D82D4 | exported `rb_context_activatetile`: matching tile alignment/allocation and resolve/insertion transitions |
| 0x41CDC614 | 0x000D8210 | exported `rb_context_endtiling`: matching resolve and mode restoration |
| 0x41CCC034 | callee named `rb_insert_wait_for_vgt_idle` | inferred name from matching workaround helper call; not independently instruction-compared here |
| 0x41CCBFD4 | callee named `rb_cmdbuffer_configureinsertionmode` | inferred from both tile APIs |
| 0x41CCE1E0 | callee named `rb_configurewindowoffsetenable` | inferred from both tile APIs |
| 0x41CCBB68 | callee named `rb_tiling_newtile` | inferred from activatetile |

Raw evidence: guest_counterparts.txt; linux_bodies.txt; linux_workaround.txt. The Linux and guest context layouts differ: do not transplant offsets or whole structures.

## Strongest new result: the rejected packet is a named workaround primitive

Linux `rb_insert_workaround_prim` and guest 0x41CD160C agree on:

- Wait helper first, then DRAW_INDX_BIN header 0xC0053400.
- Draw control 0x0003C004, with bit 8 additionally set only for helper mode 1.
- BIN offset zero, extent three, scratch address +0x50, index byte count six.
- Mode 0: extent word 3, neither flag.
- Other modes: RESET iff `(context_flags & 0xC00) == 0x400`, then set context flag 0x800; FETCH iff mode 1.

The guest uses context+0x678 and Linux context+0xA24. Consequently mode 2 with the pending-reset state produces exactly 0x80000003. This is high-confidence code-derived identification of the failing packet, corroborating prior guest disassembly. It is not evidence for a CP doorbell or global GPU reset. Bit names come independently from [NXP VGT_BIN_SIZE definition](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2274-L2292).

## Separate faceness enable and reset bookkeeping

Linux `rb_context_check_faceness` at 0x000C6D8C allocates a buffer when a device/configuration condition permits it; successful allocation sets context+0x194 to one. Disabling the feature frees an existing buffer and clears that field. The global predicates are not fully typed; do not assign product-level meaning to them yet.

Linux `rb_primitive_drawarrays` at 0x000CF698 emits the ordinary BIN extent word as `(context[0x194] << 30) | (pending_reset << 31) | count`, with the same pending-reset expression and 0x800 bookkeeping. Thus FETCH enable is independent of RESET bookkeeping. This gives a concrete driver-side explanation for RESET=1/FETCH=0; it does not prove the exact Navigation runtime configuration without tracing its corresponding guest fields.

`configure_binning_pass` at 0x000CC610 checks that same faceness-enable field, primitive eligibility, and low cull-state bits before choosing a nonzero selector. It writes the faceness base (register 0xC86) on the first setup guarded by context flag 0x400, then sets flags 0x440. Drawarrays selects workaround mode 2 when this function returns zero and mode 1 otherwise. These are direct control-flow observations; assigning all selector semantics still requires register and physical evidence.

## Storage and lifetime evidence

`rb_binning_grow_binid_buffer` at 0x000C4458 grows the primary allocation capacity and conditionally allocates faceness storage at capacity >> 3. This independently supports one-bit storage scaling, consistent with existing physical captures. It does not establish bit ordering, producer cursor rules, or helper consumption by itself. Existing physical evidence supplies those separate observations.

Old allocations are passed to `gsl_cp_freememontimestamp`, rather than freed immediately. Resource lifetime and command completion therefore matter when implementing replay and investigating stale data.

## Tile transitions

Both activatetile bodies align the tile origin down to eight, round the working dimensions to 32, and align the color/depth separation to a page before selecting a tile. These calculations describe this API's tile/GMEM allocation, not a general texture-address tiling formula. They call resolve with 0xD, change command-buffer insertion mode to 2, and enable window offsets. Endtiling resolves with 0x11, clears current tile state, and restores the context's insertion mode and window-offset condition. This separates command scheduling for tiled passes from texture memory layout.

## Implementation implications and remaining proof

High confidence: model the packet as a real workaround draw with independent faceness controls. Do not skip it by recognizing its literal value, and do not clear faceness memory merely because RESET is asserted. The prior physical no-change observations and this driver bookkeeping support that caution.

Still unresolved: precisely which hardware producer/replay cursor RESET initializes; whether it invalidates buffered faceness reads; ordering/visibility at the idle boundary; all selector and clipping interactions. The library establishes what software requests, not a full hardware semantics specification.

Next bounded chase: trace all stores clearing flags 0x400/0x800 through resolve/command-buffer replay; decompile `rb_insert_wait_for_vgt_idle` itself and compare the guest instructions; map guest faceness-enable configuration to the Navigation capture. Then use the existing physical corpus to validate any proposed state machine. Ordinary BIN visibility remains a separate unsupported path in CERF: accepting the workaround alone does not implement the missing draws.

No broad implementation changes or tests committed.
