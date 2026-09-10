> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_source_expansion_20260906/ghidra/RESOLVE_REPLAY.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Resolve/replay and VGT idle trace — 2026-09-06

Continuation of FINDINGS.md using the same original binaries and headless Ghidra projects. No emulation changes. All addresses below are Ghidra addresses; Linux uses image base 0x10000. Raw evidence is preserved in resolve_linux.txt, resolve_guest.txt, perform_guest.txt, replay_linux.txt, ib_replay.txt, and replay_guest_bodies.txt.

## VGT idle: exact match, high confidence

Linux `rb_insert_wait_for_vgt_idle` at 0x000C5610 and guest helper at 0x41CCC034 emit exactly:

```
C0035200 000005D0 00000000 00001000 00000001
```

Guest literal at 0x41CCC068 was read directly from Ghidra memory and equals C0035200. This removes the decompiler's unresolved DAT label from the comparison.

This is WAIT_REG_EQ on RBBM_STATUS, comparing zero under mask 0x1000, followed by wait parameter 1. The mask names VGT_BUSY_NO_DMA. Sources: [NXP PM4 opcode definitions](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/api/gsl_pm4types.h#L60), [register offset](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_offset.h#L382), [status register fields](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L10110). Cached Mesa `references/gpu_research_20260905/mesa_fd2_draw.c:81–99` independently emits the same wait and degenerate BIN primitive and describes a DMA-alignment workaround. That comment is corroboration, not proof of all hardware ordering guarantees.

Do not rename this a full idle/flush. The tested mask is narrower than all RBBM busy bits. Neither library helper itself writes a reset register or clears faceness memory. Exact polling interval units and cache visibility are not established here.

## Counterpart map

| Guest | Linux | Function |
|---|---|---|
| 0x41CD7838 | 0x000D5724 (call target found) | rb_resolve |
| 0x41CD7894 | 0x000D56F0 (call target found) | rb_resolve_internal |
| 0x41CD665C | 0x000D3EB4 | perform_resolve |
| 0x41CD5F14 | 0x000D3590 | resolve (copy/resolve draw construction) |
| 0x41CCC668 | 0x000C5E7C | rb_cmdbuffer_addindirectbuffers |
| 0x41CCBE90 | 0x000C637C | rb_cmdbuffer_reset |
| 0x41CCC088 | 0x000C565C | rb_cmdbuffer_issue |

Bodies for all rows except the Linux public wrappers were inspected. Guest wrappers dispatch into perform_resolve, selecting resolve arguments from context mode and reason. Internal helper names on the guest are inferred from matching control flow and calls, not exported names.

## Replay mechanism: high-confidence code-derived conclusion

The tiled branch of perform_resolve selects a bin base, loops over tiles, restores resources/render state as needed, emits tile selection/window commands, appends saved indirect buffers, then emits the tile resolve. Linux calls rb_cmdbuffer_addindirectbuffers; the matching guest call is 0x41CCC668. Guest's loop and call order are visible in perform_guest.txt, including LAB regions around the inner tile loop.

Linux rb_cmdbuffer_addindirectbuffers emits `C0013700, saved_gpu_address, saved_dword_count` for each nonempty saved buffer. Guest uses matching address/count fields and iteration without consuming those counts. Neither inspected append routine patches RESET in the saved draw packets. The Linux opcode literal is explicit; the guest literal remains a DAT label in this output, so its exact header equality is not independently claimed here.

Therefore the same recorded RESET-marked draw executes again when its containing buffer is replayed for another tile. CPU flag 0x800 means the RESET packet has been recorded for the sequence; it does not mean the GPU should ignore that packet on later executions. This is a strong argument for per-execution replay initialization and against tracking RESET as a once-per-host-frame event.

This still does not specify whether RESET changes only the faceness read cursor, also the write cursor, or buffered fetch state. Those are hardware questions, not settled by the CPU replay loop.

## Sequence lifetime and cleanup

Both perform_resolve bodies retain an entry-time test of context flag 2. Following the tiled issue/reset path, if that flag was absent OR resolve reason is 0xB, they set the BIN offset to zero and mask flags with 0xFFFFF1FF. Tool-decoded cleared mask: 0xE00, covering 0x200, 0x400, and 0x800. Guest offsets: BIN offset +0x78, flags +0x678. Linux: BIN offset +0x17C, flags +0xA24.

They subsequently clear 0x140 with mask 0xFFFFFEBF. If the earlier condition is false, the 0x400/0x800 bookkeeping is preserved. Thus command-buffer reset is not synonymous with clearing all bin/faceness sequence state. This condition is supported in both binaries; the exact semantic name of entry flag 2 is not recovered.

Combined with the earlier configure_binning_pass trace: setup sets 0x440; the first eligible recorded workaround/ordinary BIN draw tests `(flags & 0xC00) == 0x400`, emits RESET, then sets 0x800. Resolve later clears or preserves these bits according to sequence continuation. No faceness-memory zeroing is present in this bookkeeping block.

## Submission and memory retirement

Both issue bodies submit the unsent command range via gsl_cp_issueibcommands and save the returned timestamp. An asynchronous path advances the submitted address/count. The wait path waits on completion and resets immediate-buffer positions. Both reset bodies retire saved GPU allocations through gsl_cp_freememontimestamp in the normal execution path, then initialize fresh recording storage. This is software command-buffer lifecycle management, not a hardware RESET flag implementation.

Do not infer that the CPU has waited merely because rb_cmdbuffer_reset follows rb_cmdbuffer_issue. Timestamp-based retirement exists precisely to keep submitted buffers alive on the asynchronous path.

## Consequences for CERF

1. Execute faceness control on every execution of a draw, including repeated IB replay. Do not deduplicate it by IB address or packet identity.
2. Keep bin offset/visibility selection separate from faceness cursor state. Software may preserve a sequence across a resolve and replay it across tiles.
3. Honor the VGT wait's masked condition and command ordering. A synchronous renderer can satisfy it once the preceding relevant work completes; an asynchronous implementation must not signal completion early. This trace does not justify a full cache flush for the helper.
4. Preserve referenced buffer contents through completion, especially if introducing asynchronous host rendering.
5. Remaining hardware proof: identify exactly which cursors/queues RESET initializes. Existing physical captures support no wholesale faceness-memory erase; the newly proven repeated execution narrows the leading interpretation to replay initialization, but does not eliminate all producer-side effects.

The requested resolve/replay and idle traces are complete to the packet construction, sequence cleanup, submission, and allocation-retirement boundaries. Lower-level kernel timestamp implementation and physical internal-counter behavior were not traced in this pass.
