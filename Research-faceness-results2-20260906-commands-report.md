> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_results2_20260906/commands/report.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Second physical probe: command and helper findings

Source: `tmp/physical_probes_20260906_return2/faceness2_20260906_152652_00`. Analysis only; no production edits.

## Capture validity

The 120 nonempty **used-range** command files (30 cases, two phases, primary + tile) decode to exactly 6,060 complete PM4 packets. No TYPE1 or truncated packet was encountered. The after-first snapshots overlap the submitted snapshots; these counts are observations, not unique executions. Finished/readback record used counts are zero. Full allocations are a separate evidence class: bytes can be stale, recycled or unsubmitted.

`decode.py`, `packets.json`, `decoded.txt`, and `selected.txt` contain the strict used-range decode. `tail_decode.py` compares submitted/finished full allocations and decodes candidate packets starting only at the independently known former used boundary, ending at the last changed dword's containing packet. It does not claim the candidate range is an executed submission. `tail_diffs.json` and `tail_packets_candidate.json` preserve this distinction.

All 30 tile allocations remain byte-identical through finish; every primary used prefix remains byte-identical. Twenty-six primary allocations gain/change suffix bytes after the former used boundary. Cases 8-11 have no changed allocation bytes, which can reflect rewriting identical commands; this is not evidence that they skipped rendering. All 822 candidate IB calls found within changed-boundary windows point to the independently captured tile GPU base and exactly match its used extent.

## Live helper indices are now established

All 120 scratch captures are identical. Descriptor mapping is CPU host00700000, GPU90C87000, allocation4096 bytes, entirely captured. The helper packets reference GPU90C87050 with six-byte index extent. The corresponding captured bytes at scratch offset0x50 are all zero in every phase/case: the live DMA indices are unequivocally **0,0,0**. This closes the prior uncertainty that scratch contents might differ from the ROM initializer.

It does **not** close helper facing semantics. The primary helper inherits the application's vertex-fetch state. Example: case0 primary at9227E2B4 writes fetch slot0x78 with90C8F003/00000030; the later draw changes it to90C8F033/00000060. Those GPU addresses are outside captured scratch/bin allocations. Scratch's first80 bytes contain fixed float constants, but this alone does not make them the helper's fetched vertex data. The memory backing the active fetch and any shader-generated inputs remain separate evidence. A zero-index helper is degenerate as indexed geometry, yet still contributes the previously observed facing entry. Treating all such draws as no-side-effect returns remains incorrect for a face-producing pipeline.

## Newly visible finalization sequence

Case1 is decisive byte-difference evidence. At primary former-used offset0x46C, the finished allocation contains:

```
+046C C0004600 0000001C
+0474 000005C8 00020000
+047C 0000039D 00000038
+0484 C0002600 00000000
```

These decode as FACENESS_FLUSH event28; WAIT_UNTIL with WAIT_3D_IDLECLEAN; RBBM_PM_OVERRIDE2 write; WAIT_FOR_IDLE. The sequence precedes tile consumer setup. Names/encodings come from target NXP definitions: [event enum](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L289-L297), [WAIT_UNTIL fields](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L10034-L10054), and [register offsets](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_offset.h#L380-L396).

The same candidate sequence is visible for face-producing cases whose suffix diff reaches it. The probe did not capture a CPU write that explicitly clears the face allocation: no MEM_WRITE packet occurs in these candidate suffixes. This does not exclude hardware clearing/padding as a consequence of face production or flush, nor establish its granularity.

Case1 has32 candidate INDIRECT_BUFFER_PFD calls, each `C0013700 9228E000 00000184`, with the tile extent matching the captured1552 bytes. Case0 similarly has32 calls of extent0x162, matching1416 bytes. Each candidate invocation would replay the same tile-local RESET followed by ordinary FETCH draws. Thus the observed driver organization strongly supports reset-at-replay for the face consumer, rather than a single linear read cursor across all tiles. The image results must be evaluated separately: later validation found a right-edge rendering anomaly, so this is not end-to-end correctness evidence. The allocation snapshot itself is still not a hardware execution trace. Cases with31 candidate calls have diff windows ending before unchanged trailing data; that count is not a claimed actual tile count.

No exact FIFO-drain/cacheline semantics follow from the event name. The first probe lacked any event evidence; this run now establishes the driver-side flush/wait ordering but not hidden hardware state changes.

## Implications and remaining gaps

* Strongly supported: live helper index identity; producer-to-flush-to-idle-clean-to-consumer ordering; repeated tile consumer packets; byte/word-crossing face packing and helper entries when combined with the independent face analysis.
* Still unresolved: why the helper emits its particular facing bit despite identical indices; precise active vertex/shader input behavior; whether flush zero-fills a fixed memory block, resets a producer cursor, or both; reset timing relative to its own helper entry; arbitrary reset placement; and hardware save/restore of hidden state.
* The bin captures are only65536-byte prefixes of204800-byte allocations (two descriptors in this run). Their logged truncation must remain explicit. All scratch allocations are complete. Neither physical CPU snapshots nor glFinish independently prove CPU cache-invalidation semantics.

The next implementation can model the measured producer/consumer state explicitly, but a blanket RESET no-op or an early return for every identical-index BIN draw would discard observed effects. A narrowly defined implementation should make the unresolved helper and flush behavior explicit and validate against these captures before claiming full faceness support.
