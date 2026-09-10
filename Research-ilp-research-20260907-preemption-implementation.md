> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/preemption_implementation.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# IPCMP interrupted-packet preservation â€” 2026-09-07

Branch: `codex/sync2-ipcmp-preemption`, based on `abd65fa7` (which includes `e6404888`). Worktree: `D:/Repositories/cerf/tmp/ilp_worktrees/preemption`. Commit: `1c7bf8ea` — `Preserve interrupted IPCMP receive packets`. Only the four source files were committed; the implementation worktree is clean. Full isolated Release/Win32 production build passed (MSBuild exit 0), producing `build/Release/Win32/cerf.exe` (8267264 bytes) at local 2026-09-07 18:36:35. Build log: `preemption_build.log`. Existing local vcpkg/YY-Thunks dependencies were used with manifest installation disabled, MSVC 14.44.35207.

## Defect and implementation

The prior production parser clears its accumulator at every delimiter. The recorded production-body baseline in `stream_baseline.log` delivers the two high-priority packets but loses the interrupted low packet, both immediately after a literal header and in the middle of its literals.

`FordSync2IpcmpStream` now owns the encoded active/suspended frames, pending interruption delimiter and overflow discard state. An unfinished literal run is retained at a delimiter; the next non-delimiter starts the high-priority frame while preserving the low prefix. D1 resumes a suspended frame only when there is no active frame. A D1 literal inside a run remains data. Multiple high packets can precede resumption. A second delimiter discards an unfinished active frame. A completed frame must still pass full RLE syntax and checksum validation before peer ACK/routing.

The decoder responsibility and its state move from the VMCU peer into one plain value member, without a service dependency, worker, timer or output queue. UART2 already forwards snapshot operations to its attached peer; the peer now forwards those calls to the stream. Both encoded buffers and both flags are serialized. Restore replaces dirty state, bounds both lengths before allocation, and rejects truncated reads or invalid flag values. Overflow discards through the next delimiter instead of treating the remainder of an oversized packet as a fresh frame.

## Primary evidence and scope

Source is the verified `EA5T-14D544-BA.sec` guest, matching IPCMP.dll SHA256 `9f2875681d50c637fb10eced818acb18c34b59b6bd9af6aad6c8c81bcd9cc8af`. Full text-to-SEC identity was established in `provenance.md` and the Downloads update's inner SEC was hash-matched. Relevant executed/decompiled addresses:

- C0E22C40: high-priority preemption is polled only while the low frame has a nonzero literal remainder; the ordinary terminal delimiter follows completed segments.
- C0E229B0: active/suspended frame ownership, pending delimiter, inactive D1 resume, RLE controls/literals and error discard.
- C0E22780 and C0E23130: checksum validation and three-byte producer trailer.

This change establishes packet preservation for the observed guest producer, **not complete equivalence to the guest receiver**. CERF still delivers syntactically complete valid frames at their first closing delimiter. Original C0E229B0 waits for the next delimiter or an idle callback when no suspended frame exists. Arbitrary malformed streams can therefore differ in ownership/recovery as well as timing; no claim of exhaustive malformed equivalence is made. `executable_validation.md` records this distinction and the checksum-valid incomplete-prefix counterexample. Neither checksum alone nor queue exhaustion is used as proof of idle. Physical companion idle timing and UART shift timing remain unresolved work.

The existing maximum encoded frame size remains 8192 bytes. The overflow test establishes the host bound and resynchronization behavior, not that the guest has an identical allocation capacity.

## Validation

`generate_preemption_corpus.py` executes the original guest ARM sender and receiver/validator with the existing isolated Unicorn harness. It creates 204 cases whose final packet sequences are checked by the guest receiver (with an explicit final idle callback in the harness), plus one host overflow case. Patterns cover short headers, zero runs, 207/208-byte literal boundaries, D1/D2/FF literals, random payloads, multiple high packets, early/middle/end eligible interruptions, corrupt/truncated frames followed by a valid frame, and the checksum-valid unfinished-prefix counterexample. These callbacks run only in isolated reference execution, not as injected events in a booted CERF guest.

`run_preemption_harness.ps1` compiles the actual `ford_sync2_ipcmp_stream.cpp` translation unit and actual `state_stream.cpp`, using MSVC x86. It also compiles the unchanged extracted production `OnGuestTx` body with recording channel callbacks. Only logging/fatal infrastructure and channel services are supplied by harness adapters; parser and file serialization are production code.

Results (`preemption_harness.log`):

- 205 packet reconstruction/order cases: pass.
- 191 valid-length request cases through peer routing: exact payload and ACK count pass. Short transport-only packets do not meet existing channel request length guards and are checked at parser level.
- 686 snapshot continuations: pass. Every byte split of selected short streams, plus strategic long/overflow splits, is saved to a real file, restored into fresh and dirty parsers, resumed, and compared for output and exact final serialized state. Reader success, byte consumption and writer commit are checked.
- Four invalid state cases: truncated header, truncated frame bytes, oversized active length and oversized suspended length all rejected.

An initial harness run routed transport-only header packets into the existing peer's intentional fatal path. The harness was corrected to run channel routing only for valid request lengths; all transport packets remain parser checks. This was not a production parser crash or evidence for changing channel length checks.

Independent review: `preemption_review_signals.md`, no blocking findings within the stated producer-reachable preservation scope.

These tests do not establish full-machine hibernation, boot behavior, IRQ timing, channel subscription correctness or physical VMCU behavior. No guest was booted. The existing UART FIFO snapshot gap remains separate from parser state.

## Repository boundaries

Only the four parser/peer source files belong to the implementation commit. All harnesses, corpus, logs, state files and reports remain under ignored `tmp`. The root checkout's existing modified extract-wince-rom submodule and `.claude/settings.local.json` are untouched. No GPU edits, image writes, physical probes, navigation changes or USB operations occurred.
