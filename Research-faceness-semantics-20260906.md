> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_semantics_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Faceness semantics: evidence and remaining unknowns

Research-only, 2026-09-06. No production changes. Original guest: `tmp/fresh_extract3/fs/Windows/librenderboy.dll`; the prior analysis records SHA256 e10140b08f7c9a43b049f35982a22e1e87850120e6b9acc5a1d9eabeca154949. Additional disassembly is in `tmp/faceness_extended_disasm_20260906.txt`.

## Established primary definitions

NXP Linux commit a1638da9d9fda588979360b33390cf612a256829, `drivers/mxc/amd-gpu/include/reg/yamato/22/`:

- [yamato_registers.h lines 2274–2292](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2274-L2292): VGT_BIN_SIZE contains NUM_WORDS[23:0], reserved[29:24], FACENESS_FETCH[30], FACENESS_RESET[31]. `0x80000003` is count 3, RESET 1, FETCH 0. Field names do not document byte/word units or reset sequencing.
- [yamato_registers.h lines 2180–2204](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2180-L2204): initiator bits [9:8] are FACENESS_CULL_SELECT, independently of PRE_FETCH_CULL_ENABLE. [yamato_enum.h lines 232–240](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L232-L240) defines NONE=0, FETCH=1, BACKFACE_CULL=2, FRONTFACE_CULL=3.
- **Separate faceness buffer:** [yamato_registers.h lines 356–370](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L356-L370) defines PA_SU_FACE_DATA BASE_ADDR in bits [31:5]. [yamato_offset.h lines 53–54](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_offset.h#L53-L54) locates this at register 0x0C86; SU mode is 0x2205.
- [yamato_registers.h lines 373–401](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L373-L401): PA_SU_SC_MODE_CNTL has CLAMPED_FACENESS[28], ZERO_AREA_FACENESS[29], FACE_KILL_ENABLE[30], FACE_WRITE_ENABLE[31], in addition to ordinary face/cull controls.
- [yamato_enum.h lines 289–297](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L289-L297) identifies FACENESS_FLUSH event 28. This names a synchronization operation; it does not establish exactly which queues/cachelines it drains.

These headers were downloaded successfully and inspected locally as `tmp/faceness_yamato_{registers,enum,offset}.h`. Generic web search did not reveal prose documentation of the stream or RESET semantics. Mesa's [adreno_pm4.xml](https://chromium.googlesource.com/chromiumos/third_party/mesa/+/refs/heads/stabilize-13982.70.B-chromeos-amd/src/freedreno/registers/adreno/adreno_pm4.xml) corroborates selector/event names but adds no bitstream semantics. It must not substitute for target-specific behavior.

## New guest-derived evidence

1. **The face allocation is distinct from the bin allocation.** The growth helper at 0x41CCB9DC allocates bin buffers with size r5 (0x41CCBA30–BA7C). If the descriptor at context+0x7C is present, it allocates a different buffer with size `r5 >> 3` at 0x41CCBA94–BAE8. At 0x41CD1588–1598 the guest explicitly emits register 0x0C86 and the address from context+0x80, the address field of that second descriptor. High confidence: separate storage and an 8:1 allocation ratio. Moderate confidence inference: packed one-bit faceness entries associated with vertex/bin slots. Allocation ratio alone cannot prove primitive versus vertex indexing, bit order, or polarity.

2. **The driver tracks the reset transition across draws.** In helper 0x41CD160C, RESET is asserted only if `(context_flags & 0xC00) == 0x400`, then bit 11 is stored back into context_flags (0x41CD1660–168C). Setup earlier sets `context_flags |= 0x440` (0x41CD15E0–15E8). Ordinary draw emitters use the same conditional RESET and update (0x41CD34F0–3520 and 0x41CD2D88–2DB8). Thus a repeated unconditional reset is inconsistent with guest intent. This is evidence of guest bookkeeping for a persistent hardware transition, not proof of the hardware cursor's exact rules.

3. **FETCH has two coordinated controls.** Helper mode 1 sets VGT_BIN_SIZE.FACENESS_FETCH and initiator FACENESS_CULL_SELECT=FETCH; other helper modes leave the selector NONE. Mode 0 emits an unflagged size. A decoder must retain the two fields separately even though this helper sets them together. There is no evidence they are universally equivalent controls.

4. **Zero-area geometry is not proof of no side effects.** The driver makes three-zero-index dummy draws, but the hardware has explicit ZERO_AREA_FACENESS and FACE_WRITE_ENABLE controls. In setup 0x41CD1480–14A8 it enables FACE_KILL, conditionally enables FACE_WRITE, changes clamped/zero-area faceness, and removes ordinary front/back culling. This is consistent with writing and later using per-geometry face decisions. A dummy triangle can avoid framebuffer raster work while still changing a faceness cursor or buffer. Skipping it solely because its area is zero is not justified.

## Unknowns blocking a faithful general implementation

- RESET resets which read/write cursor(s), to what origin, and before/after which dummy vertices?
- Which entries are generated for lists, strips, fans, degenerates, and clipped primitives; relationship to bin offsets and index reuse?
- Bit ordering and front/back polarity; exact effects of CLAMPED_FACENESS and ZERO_AREA_FACENESS.
- Whether FACENESS_FETCH controls memory fetch, cursor mode, FIFO refill, or another operation, and its independence from initiator selectors.
- Visibility/bin bytes versus the separate face stream; no evidence supports interpreting both as one layout.
- FACENESS_FLUSH completion/visibility rules and any non-register cursor state required for save/restore.

## Bounded next evidence

Capture the failing packet, validated index bytes, PA_SU_FACE_DATA, PA_SU_SC_MODE_CNTL, current bin bounds, and existing draw registers. An identical-index packet establishes dummy identity only. Record surrounding state/commands up to FACENESS_FLUSH and the next nondegenerate draw to identify the producer/consumer transition.

If the ordinary target path depends on the stream, a physical-unit probe can render known alternating CW/CCW triangles with list/strip topologies, guard the separate bin and face allocations, then dump the changed bytes after a real GPU fence. Vary RESET/FETCH individually, split draws at awkward boundaries, and include degenerates. This requires safe guest-driver allocation/flush/fence access; GLES color readback alone cannot expose the raw packed stream. A color-only probe can still test equivalent culling results, but must not be presented as proving memory layout.

Keep unsupported faceness behavior explicitly rejected until this evidence or a target manual establishes it. Software recomputation may eventually replace a culling optimization for a proven subset, but first account for observable face-buffer writes and later consumers, not merely framebuffer equivalence on one dummy draw.

## Follow-up: actual captured helper and next-draw dependency

The 12:16 runtime captured in `tmp/render_deterioration_20260906/bin_capture_findings.md` confirms the helper, with selector NONE, RESET=1, FETCH=0, face-data address zero, and SU face write/kill disabled. This removes active face production/consumption from this particular draw, but not the RESET state transition.

The next-draw reset dependency is now explicit in the guest emission sequence:

- Drawarrays invokes the mode-2 helper at 0x41CD3490–34A4 when fp is zero. The helper tests context flags and writes bit 11 at 0x41CD1684–168C if it emitted RESET.
- The immediately subsequent ordinary binned packet begins at 0x41CD34BC. Its RESET test at 0x41CD34F0–3504 requires `(flags & 0xC00) == 0x400`. After the captured helper's bit-11 update this test is false, so the ordinary packet omits RESET. This is a concrete dependency, not merely naming speculation.
- Indexed draws have the same sequence: optional helper at 0x41CD2D30–2D44, ordinary packet at 0x41CD2D4C, and RESET test at 0x41CD2D88–2D9C.
- Ordinary FETCH is separately loaded from context+0x90 (0x41CD34FC and 0x41CD2D94). Therefore this helper's FETCH=0 does **not** prove the next ordinary packet also has FETCH=0.

No inspected NXP definition establishes the internal cursor effect, whether reset has read and/or write-side effects, or its relationship to the ordinary bin offset. It is not defensible to invent a cursor reset-to-zero implementation from its name, nor to move/reset it on the next ordinary draw.

For a strictly limited non-face renderer, an unresolved face transition could in principle be excluded from the supported state model if every possible producer, consumer, observable face-memory effect, and state restore involving it is rejected before execution. That is a conservative subset argument, **not verified RESET semantics**. The present capture and headers alone do not establish all those conditions, so they do not justify advertising general RESET support or simply accepting the helper.

The smallest additional evidence is **bounded, read-only lookahead in the already-submitted IB**, reporting the next complete packet(s) and intervening register writes without executing them or altering completion. Respect the current IB length, packet framing, and existing memory translation boundaries. This should expose the very next ordinary DRAW_INDX_BIN and its FETCH/selector/control values while retaining the original halt. If lookahead crosses a nested IB, record that boundary rather than blindly flattening arbitrary guest memory. Alongside it, record whether any prior face-write/fetch use occurred in the context. A known non-face next draw narrows the subset; an actual face consumer immediately establishes that stream semantics remain the next blocker.
