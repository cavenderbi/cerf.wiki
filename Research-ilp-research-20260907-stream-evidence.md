> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/stream_evidence.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# IPCMP stream state evidence — 2026-09-07

Source identity: matching `tmp/fresh_extract2/fs/Windows/IPCMP.dll`, base C0E20000, SHA256 `9F2875681D50C637FB10ECED818ACB18C34B59B6BD9AF6AAD6C8C81BCD9CC8AF`. Full guest bodies: `ipcmp_decomp.txt` C0E229B0 / C0E22C40 and `ipcmp_all.txt` C0E2213C / C0E22780. Matching source firmware and section equivalence are in `provenance.md` and `transport_evidence.md`. All claims below are verified guest code behavior unless explicitly marked inference or limitation. No tracked edits, image writes, fresh extraction, or new external references.

## RX state and storage

| Label | Guest storage | Meaning |
|---|---|---|
| F | context byte+0x14 | Delimiter; zero in current main model; guest allows configured alternative |
| R | context byte+0x15 | Resume marker, configured0xD1 by matching ipc C09394F8 |
| P | context word+0x80 | Pending delimiter; returned by C0E229B0 to its UART caller |
| E | context word+0x7c | Ignore non-delimiter bytes after decoder/allocation failure |
| A | context pointer+0x84 | Active receive frame |
| S | context pointer+0x88 | Suspended receive frame, single level |
| L | frame word+0x30 | Literal bytes remaining in current RLE token |
| Z | frame word+0x34 | Implicit zeros to append after remaining literals |
| Counters | frame+0x24/+0x28/+0x2c | Used byte counts in header/data/trailer storage |

These are persistent across per-byte callbacks. Suspending preserves the whole frame object: partial decoded bytes, L, Z, segment pointers/capacities/counters. A raw-fragment implementation can retain equivalent information but must distinguish R as literal from R as resume.

## Exact RX transition order, C0E229B0

The callback takes (context, byte, boundaryEvent). The UART supplies ordinary received bytes with boundaryEvent0 and a separate callback(0xFF,1) for the condition described below. Testing byte values without this event loses part of the protocol.

1. If P is clear and boundaryEvent is nonzero: ignore the callback, keep all state.
2. If P is set: clear P first.
   - If byte==F **or** boundaryEvent!=0: dispatch A if A exists, then clear A; S is unchanged. If A does not exist, return immediately. The consumed delimiter does not set P again.
   - Otherwise, if A exists: assign S=A and clear A. Then process this same non-delimiter byte through step4. If A was absent, leave S unchanged and continue step4.
3. With P clear, for an ordinary byte==F: clear E.
   - If A is absent **or** S is absent, set P and return.
   - If both A and S exist, dispatch A immediately, clear A, leave S, and leave P clear.
4. Ordinary non-delimiter processing:
   - If E is set: ignore the byte, including R.
   - If A is absent and byte==R: restore A=S, clear S, and return **without treating R as RLE data**. If S was absent this is a harmless no-op.
   - If A is absent and byte!=R: allocate a new frame A. Allocation failure sets E. The same byte is then its first RLE token.
   - If A exists, R has no special stream meaning. When L>0 it is an ordinary literal byte; when L==0 it is an invalid RLE header.
   - Decode RLE as described below.

Dispatch queues a C0E22780 checksum validation job. Candidate dispatch is not successful upper delivery. C0E22780 rejects invalid size/checksum and strips the nominal3-byte checksum/pad trailer on success. C0E229B0 does not itself compare checksums.

### RLE state updates

With L>0: append byte, decrement L. If it reaches zero, append Z zero bytes and clear Z.

With L==0:

- Headers1..CF set L=H-1,Z=1.
- D0 sets L=207,Z=0.
- D3..DF set L=0,Z=H&15 and immediately append those zeros.
- E0..FE set L=H&31,Z=2; append zeros immediately only when L==0.
- D1,D2,FF in header position clear used counts/L/Z and set E.

Any failure to append to the finite guest frame buffers similarly clears used counts/L/Z and sets E. It retains A as an allocated empty/reset frame; it does not discard S. The next delimiter clears E and follows ordinary delimiter handling. This distinction matters when a malformed high-priority frame interrupted a valid low-priority frame.

For configured F!=0, the guest maps input zero to F after delimiter/resume handling and before RLE decoding. This alternative delimiter mode was not exercised by the host fixtures; current task uses F=0. Do not extend fixed-zero fixture claims to the alternative mode without producer-side analysis.

### Literal0xD1 versus resume0xD1

- No active frame, E clear: R restores S, never allocates a fresh frame.
- Active frame with L>0: R is literal data, exactly like0xA0 or0xFF.
- Active frame with L==0: R is an invalid header, E becomes set.
- Pending delimiter with active frame then R: step2 suspends A, then step4 immediately resumes it. The sequence F,R can interrupt/resume with no intervening high packet.
- Ignore mode E: R does nothing until a delimiter clears E.

## Exact TX preemption eligibility, C0E22C40

State: active TX pointer+0x74, suspended TX pointer+0x78, high-priority flag+0x70. High-priority queue+0x9c contains Cid<0x20 packets. Low-priority queue+0x98 contains the other Cids.

When no active packet:

1. Take queued high-priority packet if available; mark high, emit F.
2. Otherwise if a suspended packet exists, restore it, mark low, emit R.
3. Otherwise take a queued low-priority packet, mark low, emit F. Return no byte if none exists.

When an active packet exists:

- If L==0 and all three segments are consumed, complete TX, clear active, emit **one** F.
- If L==0 and data remains, compute/emit the next RLE header or zero-only token. **No high-priority polling occurs in this branch.**
- If L>0 and packet is low priority, poll high queue before emitting next literal. If available, save current packet to suspended, switch to high, emit F. L/Z and all segment offsets of low packet remain unchanged.
- Otherwise emit the next literal; decrement L; when it reaches zero, skip the implicit Z zeros in source segments and clear Z.

Consequences:

- The TX can interrupt immediately **after an RLE header, before its first literal**.
- It can interrupt between any two literal bytes in a run.
- It cannot interrupt immediately before generating a new token with L==0, or while emitting a zero-only token. If high traffic arrives at that boundary, the next nonzero token header is emitted first, then preemption can happen before its first literal. If only zero runs/end remain, those finish before high selection.
- A receiver may tolerate additional interruption positions, but they are not a proof of valid output from this guest TX. Use the producer-reachable positions in regression fixtures.
- High packets never interrupt other high packets. Multiple high packets queued before low resumes are sent serially; S remains the one low frame, not a stack.

## Completion after a single final delimiter

The TX emits one trailing F. RX ordinary A-without-S + F sets P and does **not** dispatch yet. A next frame's leading F serves as the second delimiter and dispatches the preceding frame. The final quiet packet is handled by a separate UART callback, not by requiring a fictitious extra transmitted byte.

C0E2213C guest UART service:

- Ordinary RX bytes call C0E229B0(...,byte,0).
- It sets/clears register word-index0x20 bit0x1000 according to returned P.
- When register word-index0x26 bit0x1000 is asserted and the control bit is enabled, it acknowledges that condition and invokes C0E229B0(...,0xFF,1).
- Tool-converted register offsets are0x80 and0x98. This is the guest's UART idle-condition path; exact hardware idle duration/configuration is not derived in this subtask. The callback behavior is proved regardless of the timer's duration.
- With P set and A present, this event dispatches A. With P clear it is ignored.

A byte-only endpoint without an idle/boundary notification must not simply wait forever after the last F. It needs the emulated UART's corresponding completion/idle mechanism grounded in the UART specification. Guessing an arbitrary host wall-clock delay is not evidence-backed.

## Exact host-only fixtures and checked results

Fixtures are transport-only synthetic vectors. Their payload fields are byte patterns, not claims of real vehicle values. High Cid28 packets use registration-shaped bodies. Low Cid38 body includes literalD1 to expose unconditional-marker bugs. Sequence values assume an established transport context; no reliable-window state is being tested here.

`stream_fixtures.json` contains both raw logical packet bytes and their RLE bytes. `stream_model.js` is an independent small executable model of the transitions above; it is not imported or translated guest source and not a firmware execution test. Function was run through the JS tool with computed checksums and event tracing.

| Name | Logical bytes, no checksum/trailer |
|---|---|
| L | 98 02 03 11 01 00 A0 00 2A 00 01 00 D1 |
| H1 | 70 00 06 05 34 12 01 00 99 00 00 02 |
| H2 | 70 02 06 05 35 12 01 00 9A 00 00 02 |

RLE values including checksum and implicit pad:

```
Lr = 06 98 02 03 11 01 02 A0 02 2A 02 01 04 D1 4B 02
H1r = 02 70 06 06 05 34 12 01 E1 99 04 02 5D 01
H2r = 08 70 02 06 05 35 12 01 E1 9A 04 02 61 01
```

### Mid-literal interruption with two high packets

Recipe: F + first3 bytes of Lr + F + H1r + F + F + H2r + F + R + remaining Lr + F + F.

```
00 06 98 02 00 02 70 06 06 05 34 12 01 E1 99 04 02 5D 01 00
00 08 70 02 06 05 35 12 01 E1 9A 04 02 61 01 00 D1
03 11 01 02 A0 02 2A 02 01 04 D1 4B 02 00 00
```

Length52. Zero-based event indices computed by tool:5 suspend L with3 literals remaining;19 dispatch H1;35 dispatch H2;36 resume L with3 literals remaining;51 dispatch L. Upper payload order H1,H2,L, exact raw-byte equality. No active/suspended/pending/ignore state remains.

### Immediately after token header, before first literal

Recipe: F + first1 byte of Lr + F + H1r + F + F + H2r + F + R + remaining Lr + F + F. Full vector is `beforeFirstLiteral` in JSON, length52. Events:3 suspend with5 literals remaining;17 dispatch H1;33 dispatch H2;34 resume with5 literals remaining;51 dispatch L. Exact payload order H1,H2,L.

### Single trailing delimiter, delayed completion

```
00 06 98 02 03 11 01 02 A0 02 2A 02 01 04 D1 4B 02 00
```

Length18. After all bytes: zero deliveries; P=true,A present,S absent. Then either one further F or callback(0xFF,1) yields one exact L delivery and clears P/A. This is a required regression, not an optional optimization.

### Malformed high frame preserves interrupted low frame

`stream_malformed_fixtures.json` has `malformedHigh`: F + first3 Lr + F + D2 +99 +F +R +remaining Lr +F+F. D2 sets E on high frame,99 ignored; next F clears E and dispatches empty/invalid high candidate because A+S exist, then R resumes intact low. Computed events:5 suspend/invalid,7 invalid-candidate dispatch,8 resume with3 literals remaining,23 valid L dispatch. Only L is delivered.

Other malformed fixture results: initial loneD1 is no-op with no allocation; `00 01 D1 00 00` treatsD1 as an invalid header in active frame and delivers nothing. Ordinary L fixture proves D1 in a remaining-literal position survives byte-for-byte.

## Review boundaries

A stream implementation must preserve suspended content and pending-delimiter state across snapshots, or separately document/prove a quiescent-snapshot contract. It must not call logical ILP handlers or ACK a low prefix while a delimiter is waiting to distinguish completion from interruption. Malformed high input must not destroy the suspended low packet. The idle callback semantics above need a concrete UART seam before declaring final-single-delimiter behavior complete. Full reliable RX duplicate/window/retry handling remains a separate protocol layer.

Parent independently verified MCIMX51RM §59.4.5.1 (PDF page2794) and Table59-8 (PDF page2764): head RX idle requires FIFO empty and more than4/8/16/32 frame periods selected by UCR1 ICD. This evidence establishes the head UART detector only, not a physical VMCU receiver's selected threshold. CERF's current UartEndpoint exposes only instantaneous OnGuestTx bytes. Therefore production stream-state changes remain blocked on a grounded idle-event integration design; host-only fixture/model work is complete and does not justify a guessed remote idle timer.
