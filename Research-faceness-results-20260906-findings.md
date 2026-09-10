> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_results_20260906/findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Physical SYNC2 faceness findings - 2026-09-06

This report analyzes the returned faceness_20260906_145031_00 run. It does not change CERF graphics behavior. The 182 returned files from both probes were archived and hash-verified under D:/Repositories/cerf/tmp/physical_probes_20260906_return; USB originals were preserved.

## What the run establishes

1. The original AMD Z430 driver completed 18 controlled cases. Each used two application draw calls, clockwise/counterclockwise front-face selection, and culling disabled/front/back. The test exercised triangle lists, strips, and GLES fans. Captured commands show the driver converted the fans into triangle lists, so native hardware fan assembly was not tested.
2. All 36 nonempty command captures decode exactly to packet boundaries: 1,948 complete packets. These are bounded snapshots of current command buffers, not a complete historical submission trace. See commands/report.md, commands/packets.json and commands/decoded.txt.
3. Physical case 3 includes the same reset form and PA_SU_SC_MODE_CNTL=00890000 seen at the Navigation halt:

```
9228E46C C0053400 00000000 0003C004 00000000 80000003 90C87050 00000006
```

Only allocation addresses differ from Navigation. This is strong direct evidence that the rejected RESET packet is legitimate native-driver output. It does not establish the exact state transition or authorize skipping the command. Navigation's following ordinary draws had FETCH clear in its bounded emulator capture; the physical probe's ordinary tile draws set FETCH. The workloads therefore share the reset form, not necessarily the complete following sequence.

4. The driver supplied a distinct 28,672-byte face allocation at GPU address 90C88000. This matches PA_SU_FACE_DATA in the primary command captures. All 54 face files are full, untruncated CPU views of that allocation. Every finished capture equals the following readback capture. Every submitted capture equals the previous case's finished result (initially zero). Thus the pre-glFinish capture is too early for the current work; unchanged early bytes are not evidence that no face write occurred.
5. No-cull cases preserve the preceding face bytes. Their primary state has FACE_KILL enabled and FACE_WRITE disabled. Culling cases enable both and change the bytes. No-cull tile draws can still set BIN_SIZE.FACENESS_FETCH with selector NONE: the fields cannot be collapsed into one flag.

## Color validation

faceness_contact_sheet.png contains all 18 physical readbacks, shown top-down. Red is front-facing, green is back-facing, blue is clear. validate_colors.py independently assembles triangles from the captured float32 input vertices, projects them, applies winding and culling, and compares colors.

All 4,649,980 pixels more than approximately one pixel from triangle edges match. Lists and strips also match on every boundary pixel. Four fan cases differ from the simple inclusive-edge reference at 460 diagonal pixels each; these are shared-edge coverage ownership differences, outside the interior test. This is evidence of correct controlled facing/culling, not a claim to have validated exact subpixel rasterization rules. Results: geometry_validation.json. No CERF-versus-hardware rendering comparison was performed in this analysis.

## Packed-face model

For the twelve face-producing cases, the captured primary command sequence is:

helper triangle, application draw A, helper triangle, helper triangle, application draw B, helper triangle.

An LSB-first bit per assembled triangle, including the four helper triangles, exactly fits all bytes of the twelve resulting allocations. The sequence occupies seven bits for lists, eight for strips, and nine for expanded fans. This includes an observed byte-boundary crossing. Nonzero-area application entries have 1 for front and 0 for back under the selected winding. Degenerate application triangles retain an entry; removing them would misalign the subsequent stream in this model.

| Input topology | CCW/front cull | CCW/back cull | CW/front cull | CW/back cull |
|---|---:|---:|---:|---:|
| List | 00000002 | 00000022 | 0000005D | 0000007D |
| Strip | 00000000 | 00000020 | 000000DF | 000000FF |
| GLES fan, expanded to lists | 00000006 | 000000A6 | 00000159 | 000001F9 |

Values are the first little-endian dword in hexadecimal; the rest of each allocation is zero in this run. check_packing_model.py and commands/fit_bits.py independently reproduce the observed data. The model was derived from these samples and checked against them; it is not an independent holdout validation of a complete hardware model.

The degenerate slots are list bit 5, strip bit 5, and expanded-fan bits 5 and 7. They change with the producer's jointly configured CLAMPED_FACENESS and ZERO_AREA_FACENESS fields. In-bounds degenerate geometry strongly supports the zero-area interpretation, but the two controls were not varied independently. The four helper slots follow the winding flag and do not follow the application's degenerate rule. Their live referenced index/vertex bytes were not included in the capture, so their behavior must not be replaced by an invented constant or blanket degenerate rule.

BIN_OFFSET/BIN_SIZE ranges remain separate from the face bit cursor. Their numerical resemblance to some triangle positions is not evidence that they index this packed face stream.

## Implications for CERF

The current source is on codex/gpu-faceness-probe, parent implementation c7546765. Relevant source locations:

- cerf/socs/imx51/imx51_gpu3d_draw.cpp:156: Draw decodes the initiator. Its current flag validation rejects face selectors.
- Same file:178: BIN extent, FETCH and RESET are decoded separately, then FETCH/RESET are rejected.
- Same file:226: a three-identical-index BIN helper returns before the normal geometry path. The physical model shows why no-raster-work cannot generally imply no faceness side effects.
- cerf/socs/imx51/imx51_gpu3d_raster.cpp:56: duplicate positions return before raster state processing; the producer needs to account for degenerate entries before this raster-only optimization.
- Same file:62: FACE_KILL without FACE_WRITE returns; FACE_WRITE and culling subsequently remain unsupported. A face-producing pass needs memory/cursor work even when it emits no color pixels.
- cerf/socs/imx51/imx51_gpu3d_draw.cpp:118 and its header: saved draw state currently covers instruction/configuration/bin-base state, with no explicit faceness cursor state.

The next implementation must separate primitive classification/face production from visible rasterization, preserve the independent fetch/reset/selector controls, and account for helper and degenerate entry advancement. The physical data now supplies concrete regression vectors for that work. It does not yet justify a complete cursor/reset model or a blanket acceptance of the failing helper.

## Remaining evidence needed for general support

- Determine the live helper inputs and special pipeline state behind its distinct face bits. Add bounded capture of referenced helper index bytes and the relevant scratch/vertex data; correlate with the already-permitted original-ROM helper construction at librenderboy 0x41CD160C and context initialization 0x41CCCE3C-0x41CCCEAC.
- Cross a 32-bit word and larger storage boundary with known alternating faces. Follow a longer stream with a shorter stream to measure trailing-bit preservation rather than assuming zero-fill or whole-word replacement.
- Capture explicit producer/consumer transitions and repeated tile replay to establish reset origin, timing, and which cursor is affected. The current snapshots omit the final submission glue and contain no FACENESS_FLUSH event. glFinish/readback agreement does not define all cache/fence behavior.
- Exercise clipping and degenerate controls independently enough to separate CLAMPED_FACENESS from ZERO_AREA_FACENESS. The current model covers only short in-bounds sequences under the captured state combinations.

A bounded next physical experiment can extend the existing own-context probe with those input captures and longer/shorter GLES geometry cases. It should preserve the current status window and USB-only output, and should not alter Navigation or submit invented low-level GPU commands. Save/restore acceptance must ultimately cover a producer-to-consumer interruption once the cursor semantics are established.

## Source evidence

Raw probe.txt and binary files under ../physical_probes_20260906_return/faceness_20260906_145031_00 are the physical observations. Probe source is under ../gpu_worktrees/faceness-probe/tools/sync2_faceness_probe at commit 75c97a9d.

Target NXP definitions were previously downloaded and verified in ../faceness_yamato_registers.h and ../faceness_yamato_enum.h:

- https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2274-L2292 (BIN size/fetch/reset fields)
- https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L356-L401 (face address and producer controls)
- https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L232-L240 (selector names)

Original-ROM reverse-engineering notes and exact preferred-image source locations are in ../faceness_probe_access_20260906.md, ../faceness_semantics_20260906.md and ../bin_guest_20260906.md. These definitions label the fields; the returned physical data supports the bounded behavioral conclusions above.
