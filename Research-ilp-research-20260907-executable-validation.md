> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/executable_validation.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Executable guest validation — 2026-09-07

## Outcome

The original matching IPCMP machine code now runs in an isolated ARM harness. This independently exercises the sender, receiver and checksum validator, rather than comparing two host rewrites. No firmware identity from the user's car is required for these protocol checks. The scope is the hashed SYNC 2 guest implementation; behavior across all released versions is not inferred from one binary.

The earlier blanket framing of companion-firmware identity as a prerequisite was too broad. Frame ownership, literal/resume handling and byte reconstruction can be tested against this executable guest reference now. Exact companion idle timing remains a separate unproved behavior. These tests do not justify an arbitrary remote timer or changing the guest receiver's dispatch point.

## Executed code and harness boundaries

Source: tmp/fresh_extract2/fs/Windows/IPCMP.dll, SHA256 9f2875681d50c637fb10eced818acb18c34b59b6bd9af6aad6c8c81bcd9cc8af. Scripts assert this hash before loading its PE sections into an isolated Unicorn ARM address space. Full .text linkage to the fixed SEC was already verified in provenance.md; the Downloads ZIP's inner SEC was also hash-matched to it.

Actual guest functions executed: C0E22C40 (TX generator), C0E22594 (segment run scan), C0E22700 (advance implicit zeros), C0E229B0 (RX state machine), C0E22510 (append decoded byte), and C0E22780 (length/checksum validation).

Harness hooks supply deterministic packet queues, record completion, provide a work-item slot and capture upper delivery. RX work is drained synchronously after each byte, rather than using CE worker scheduling. No complete OS, UART hardware, interrupt controller, IPC reliability layer or physical device is run. Hooked allocation/queue/callback boundaries are explicit in the scripts. Packet storage uses the observed guest frame layout, two-byte headers and three-byte producer trailers. The harness does not prove scheduling races, memory allocation failure, full-device hibernation or physical idle duration.

The existing ignored Unicorn 2.1.4 dependency was reused from tmp/gpu_research_20260905/python_deps, read-only with Python bytecode output disabled. No installation or dependency change occurred. All new scripts/results stay ignored under this directory.

## Results

| Check | Result |
|---|---|
| Original TX: 14 payload patterns, including zero runs, literal D1/D2/FF, and 207/208-byte boundaries | pass |
| Independent RLE counter versus original TX retained literal count at eligible preemption prefixes | 1454 pass |
| Original TX with high-priority arrival at selected eligible byte positions; exact low reconstruction and high-before-low completion | 178 schedules pass |
| Original checksum validator: four trailer-storage splits, checksum corruption, unchecked pad, short header/data rejection | 58 checks pass |
| Original TX -> original RX -> original validator, ordinary/interrupted streams with final idle callback | 70 cases pass |

Replay scripts: guest_tx_boundaries.py, guest_rx_validation.py, guest_rx_stream.py. Each has a matching .log and *_result.json. Run each with C:/Users/brand/.cache/codex-runtimes/codex-primary-runtime/dependencies/python/python.exe. No external network or device is used by replay.

## What distinguishes interruption from completion

Source inspection of C0E22C40 proves that a low-priority packet polls the high queue only in the branch where frame+0x30 (literal bytes remaining) is nonzero. The measured TX state agrees with an independent count of the emitted RLE prefix at all 1454 eligible positions. The normal terminal delimiter follows completion of the encoded segments at a token boundary. A queued high packet can interrupt immediately after a literal-run header or between literal bytes, including inside a payload or checksum run.

Therefore a syntactically unfinished literal run is a concrete signal for retaining a producer-reachable interrupted prefix. This establishes a useful preservation rule; it is not equivalent to the guest RX state machine for arbitrary malformed input or timing. C0E229B0 keeps a pending delimiter and only moves/discharges state after the next byte or explicit idle callback. The executable RX cases confirm the final ordinary low packet is not delivered until the idle callback is supplied.

## Why checksum alone cannot decide completion

The original encoder can emit this complete raw packet:

    98 02 9A 00 00 01

Its encoded wire stream is:

    00 E3 98 02 9A 04 01 35 01 00

After the prefix `00 E3 98 02 9A 04`, the decoder has produced `98 02 9A 00 00` and the new token still expects three literal bytes. That is an eligible guest TX preemption point. If dispatched early, C0E22780 accepts the decoded prefix as header `98 02`, checksum `9A 00`, pad `00`, with no payload. The original validator does not check the retained literal count; stream ownership/delimiter logic is responsible for establishing when validation is meaningful.

guest_rx_validation.py executes that original validator and observes exactly this false early acceptance. Thus a checksum-valid prefix is not proof of a complete transaction. Conversely, requiring complete RLE syntax detects this particular unfinished prefix, but still does not establish the physical companion's delivery latency.

## General firmware/reference search

A first-hand owner report of a different SYNC 2 unit pairs CCPU EA5T-14D544-BA / 3.10.16180.EA.0_PRODUCT with VMCU DM5T-14D205-AG, displayed version 2.4.23:

https://community.cyanlabs.net/t/2014-edge-8-sync-2-to-3-issues/8936

This is a representative firmware lead, not a verified protocol specification, firmware dump, or independent corroboration from multiple units. An earlier post by the same author describes the same unit and is not an independent sample. The attached Interrogator XML in that thread is for the replacement SYNC 3 unit and was not treated as SYNC 2 firmware evidence.

Ford's official calibration service, https://www.motorcraftservice.com/Calibration, was opened in the browser. After selecting the US/English catalog, its Calibration Files link explicitly returned `Please log in to access the Calibration service.` No file lookup/download was possible in the unauthenticated session. No account was created, credentials entered, terms accepted, or authentication bypass attempted. No matching VMCU firmware was obtained in this pass.

## Remaining work

Use the executable guest reference to validate future stream-state changes, including invalid-input recovery and partial-state snapshots. The confirmed packet-preservation behavior should not be tied to a vehicle serial number. Keep timing claims separate: a faithful physical UART model must distinguish bytes queued by software, bytes shifted onto the line, and a receiver's idle event. The guest head receiver's configured idle rule is established in uart_contract_followup.md; the off-chip receiver threshold is not.

No production edits, guest boot, physical capture, new USB probe, NAND/SEC/SD write, or commit occurred. The root working tree also showed a pre-existing/concurrent modified extract-wince-rom submodule at final status; it was not modified by these harnesses. Existing .claude/settings.local.json remains untouched.
