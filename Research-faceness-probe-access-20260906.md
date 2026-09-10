> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_probe_access_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Own-context faceness capture mechanism

Original SYNC2 binaries inspected read-only with PE/ARM Capstone. No hooks, patches, or arbitrary raw GPU commands are needed for the initial buffer capture.

## Verified route

Create and make current the probe's EGL/GLES2 context, submit its own known geometry, then call glFinish. On the same thread resolve `libos.dll!os_tls_read`, signature `void *os_tls_read(unsigned key)`. The original wrapper at 0x41CA1B10 forwards its sole register argument unchanged to the underlying TLS getter.

`libGLESv2.dll!glFinish` preferred VA 0x41BE7BD4 loads the TLS key through a pointer literal at **glFinish+0x4C**. In the original file this literal is 0x41BFC464 (RVA 0x1C464); use the actual loaded/relocated literal, not that preferred absolute address. After `os_tls_read(key)`, the returned GL-context pointer's **+8** field is the renderboy context. Both glFinish at 0x41BE7BFC and glDrawArrays at 0x41BE6900/6934 load this field and pass it to renderboy.

The thunk glFinish+0x10968 is 0x41BF853C in the original file. Its first three dwords are E59FC004 E59CC000 E12FFF1C. Its fourth dword points to the actual IAT slot; the slot must resolve to the exported os_tls_read pointer. This avoids guessing the TLS function based solely on a code offset.

The renderboy face descriptor is at **rbcontext+0x7C**, a five-dword allocation descriptor. Word 0 is its CPU pointer, word 1 the GPU address, and word 2 the byte extent. Evidence: gsl_memory_read at 0x41C41FCC loads word 0 as its source; guest face-register emission at 0x41CD1594 loads rb+0x80 into PA_SU_FACE_DATA; kernel allocation at **0xC1018D18–8D48** uses descriptor+8 to calculate page allocation count. The descriptor occupies 0x14 bytes in the allocation copy at 0x41CCBADC–BAE8. Remaining words should be logged raw, not interpreted speculatively.

`int gsl_memory_read(const void *descriptor, void *destination, unsigned size, unsigned offset)` is directly verified from 0x41C41FCC–41C41FE8: it computes descriptor.word0+offset and calls libos!os_memcpy(destination,source,size), then returns zero. It has **no bounds checking**. Calling it is equivalent to a bounded CPU copy of the own-context allocation. `gsl_memory_cacheoperation` at 0x41C420C0 is literally `mov r0,#0; bx lr`; it performs no cache maintenance. Do not report successful invalidation from its return code.

## Identity checks

Original glFinish first 12 words:

`E52DE004 E59F3040 E5930000 EB004255 E3500000 0A00000A E59032E0 E5933000 E3130002 1A000006 E5900008 E3A0100E`

Original glDrawArrays first 10 words:

`E92D41F0 E24DD004 E1A08002 E1A07001 E1A06000 E59F3110 E5930000 EB00472D E1B04000 0A000035`

Original gsl_memory_read eight words:

`E52DE004 E590E000 E1A00001 E08E1003 EB0000DC E3A00000 E49DE004 E12FFF1E`

Original os_tls_read four words:

`E52DE004 EB0002B4 E49DE004 E12FFF1E`

Validate relevant code signatures and relocated import identity before private layout access; a module file hash alone may differ for reconstructed ROM images. Unknown variants should log incompatibility and skip private capture, not attempt guessed offsets.

## Bounds and lifetime

All private pointer reads and copies should be within SEH handling. Require nonzero, aligned context/descriptor pointers; nonzero extent; no address arithmetic overflow; cap each raw dump (for example 64 KiB), report actual extent and truncation. Copy the descriptor before and after the bounded memory read and reject a changed descriptor. Do not free, replace, zero, or write the driver's allocation. Keep the own context current and alive; perform no further draw, flush, resize, or context switch between glFinish and copying.

The renderboy allocator grows and replaces this allocation; no lifetime guarantee has been proved across subsequent driver calls. Immediate post-finish capture with stable descriptor checks avoids claiming such a guarantee. The glFinish return provides normal GPU completion for the probe's GL work, but the no-op cache helper cannot independently prove CPU cache coherence. Report raw samples and repeated consistency; never label a zero or unchanged buffer as established absence of hardware writes.

If the descriptor is empty, the normal driver has not exposed a face allocation for this workload. That is useful negative evidence; it does not authorize manufacturing a descriptor or submitting undocumented commands. Variations in culling, topology, and sufficient tiling workload should be attempted through GLES API calls only in this initial probe.

## Optional bounded current-command capture

The command context pointer is the embedded pointer at rb+4. Current command records can be inspected without interception, but they are not a historical trace of all submissions.

Initializer **0x41CCBBF4–41CCBC74** proves a common record layout: +0 CPU base; +4 CPU write cursor; +8 GPU base; +0xC GPU submission cursor; +0x10 used dwords; +0x14 capacity dwords; +0x18 inline five-word GSL descriptor. Thus descriptor host/GPU/byte extent are record+0x18/+0x1C/+0x20. It initializes the descriptor through gsl_memory_alloc, initializes both cursor pairs from descriptor addresses, and sets used to zero. Capacity is allocation size divided by four, with a reserved tail for the normal allocation size.

Allocator **0x41CCC34C–41CCC474** uses the primary record at cmdctx+8. It checks used+requested <= capacity, returns the previous CPU cursor, then increments cursor by requested*4 and used by requested. Flush **0x41CCC14C–41CCC218** submits used minus cmdctx+0x808 dwords from GPU submission cursor; **0x41CCC2A0–2DC** either advances submitted position or resets CPU/GPU cursors and used. Consequently post-finish primary used may be zero even though commands ran.

Allocator **0x41CCC47C–41CCC564** selects a secondary record at cmdctx+0x44 for mode 2, and tile records at cmdctx+0x80 + index*0x3C otherwise. The current tile index lives at cmdctx+0x800; growth at 0x41CCC500–508 limits the index to less than 32. **0x41CCC568–578** selects mode from cmdctx+4. This is separate from rb+4, which is the command-context pointer itself.

Suggested validation before copying any record: nonnegative index less than 32; overflow-safe arithmetic; copy record under SEH; nonzero/aligned CPU base; base equals descriptor host; GPU base equals descriptor GPU; used<=capacity; capacity*4<=descriptor extent; CPU cursor equals base+used*4. Bound copies by used*4 and a fixed 64 KiB ceiling, report truncation, and re-read the record to detect concurrent changes. Zero/unallocated records should be recorded without dereference. Treat command snapshots as partial current buffers, especially after finish; do not infer absent RESET/FETCH merely because an emitted/submitted buffer was recycled before sampling.
