> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_docs_review_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Full faceness documentation review

Research only, 2026-09-06. No emulation, provisioning, media, or branch changes.

## Result

The checked public sources establish control encodings and a conceptual producer/consumer pipeline, but do not specify enough Z430 behavior for full faceness emulation. This is a bounded search result, not a claim that no private or unindexed programming manual exists.

## Sources and what they establish

1. [NXP MCIMX51RM Rev.1](https://www.nxp.jp/docs/en/reference-manual/MCIMX51RM.pdf), chapter38, printed38-1 through38-12. Inspected existing local PDF/text (`references/imx51/MCIMX51RM.pdf`, `tmp/imx51_rm.txt`, lines52272 onward). The web fetch exceeded its size limit. Section38.1 identifies AMD Z430/ATI Yamato DX. The chapter covers architecture, interfaces, clocks, reset, interrupts, and memory map. Its reset section38.6 concerns top-level/block reset, not FACENESS_RESET. No faceness text or command-level stream description found. [Chip errata Rev.5](https://www.nxp.com/docs/en/errata/IMX51CE.pdf) likewise has no faceness text; the RM addendum URL could not be retrieved, so it is not counted as inspected.

2. NXP's released target definitions, pinned Linux commit a1638da9d9fda588979360b33390cf612a256829:
   - [VGT_BIN_SIZE, lines2274–2292](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2274-L2292): 24-bit extent, six reserved bits, FETCH and RESET flags.
   - [PA_SU_FACE_DATA and SU mode, lines356–401](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L356-L401): base-address field, face write/kill and zero-area/clamped controls.
   - [Initiator, lines2180–2204](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2180-L2204) and [selector enum, lines232–240](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L232-L240): independent NONE/FETCH/BACKFACE/FRONTFACE selector.
   - [Event enum, lines289–297](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L289-L297): FACENESS_FLUSH exists.
   These cached released headers were inspected. They define fields, not stream packing, cursor behavior, or flush completion rules.

3. [NXP gsl_yamato.c, lines275–304](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_yamato.c#L275-L304): MMU workaround disables faceness generation and submits two null bin draws followed by idle wait. Both draws use an unflagged extent. This explains null-draw use but does not justify ignoring RESET. Inspected GSL context-save ranges also do not explain an internal faceness cursor.

4. Mesa's cached `references/gpu_research_20260905/mesa_freedreno_draw.h`, lines55–64, explicitly leaves investigation of A20x faceness selection as a TODO. It documents bin-position bytes separately. This is evidence about that driver's coverage, not target hardware semantics; a fresh upstream fetch failed, so no claim is made about the latest upstream implementation.

5. [Qualcomm US20150187117A1, paragraph0058](https://patents.google.com/patent/US20150187117A1/en#p-0059) describes one front/back bit per triangle and an extension to per-bin visibility streams. Its 2013 priority postdates Z430. This supports a conceptual stream model and suggests useful probe cases, but does not establish Z430 packing, entry advancement, RESET, FETCH, or FLUSH. Earlier related patent checks are recorded separately in `faceness_patents_20260906.md`.

## Remaining specification needed for full support

| Area | Unresolved target behavior |
|---|---|
| Generation | Entry per primitive versus vertex slot; lists, strips, fans, index reuse, degenerates, clipping, zero-area and clamped cases |
| Storage | Bit order/polarity, byte/word ordering, alignment, partial-word writes and padding |
| Consumption | FETCH versus cull-selector interaction; addressing and advancement across draws/bins |
| RESET | Which state changes, origin, timing relative to the dummy draw, interaction with repeated resets |
| Synchronization | What FACENESS_FLUSH drains and when memory is visible; relevant status/fence conditions |
| Save/restore | State not represented in normal registers, and context-switch reset/restore requirements |

The guest's separate face allocation at one eighth bin capacity is compatible with packed bits, but neither that ratio nor the later patent proves Z430 triangle indexing. Keep that distinction explicit.

## Implementation implication

Full support is not justified from these documents alone. The concrete missing reference is the Z430/Yamato DX programming description for VGT_BIN_SIZE, PA_SU_FACE_DATA, PA_SU_SC_MODE_CNTL, and FACENESS_FLUSH, including context-switch state. If it cannot be obtained, a controlled hardware probe must inspect actual face-buffer writes and subsequent consumption, varying RESET/FETCH and primitive cases across draw boundaries. Another ordinary Navigation screenshot/log run cannot settle bit layout or reset semantics.

The previously proposed restricted path remains a separate proof obligation: all observable face producers/consumers and state interactions must be accounted for. This review does not promote it to full support or authorize treating RESET as a general no-op.
