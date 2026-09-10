> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/transport_evidence.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Transport evidence — matching Ford SYNC2 guest, 2026-09-07

## Identity resolved

The old `tmp/ghidra_proj/ipc_analysis.gpr` imports `tmp/kernel_region_extracted/fs/Windows/ipc.dll`, base C0240000, SHA256 `01B47D2D5C7E6DCC1A6378E71DF55D0EEB16D2E56DC779286F926D7916378223`. It is not the module at C0930000 cited by main. The earlier NO FUNCTION results were address/identity mismatch, not absence of the behavior.

Matching already-extracted binaries were imported into new ignored `transport_project/transport.gpr`, preserving the older project and original files:

| File | PE base | Whole-file SHA256 |
|---|---|---|
| tmp/fresh_extract2/fs/Windows/ipc.dll | C0930000 | 80455C2532F2B8EA95FDC7F37D97CF54F1C289548380A628E39C401ABF1AA537 |
| tmp/fresh_extract2/fs/Windows/IPCMP.dll | C0E20000 | 9F2875681D50C637FB10ECED818ACB18C34B59B6BD9AF6AAD6C8C81BCD9CC8AF |

Metadata is independently printed in `transport_identity.txt`. The signals agent's `provenance.md` / `pe_provenance.csv` proves the fresh/nk trio differs only in PE Machine byte at file offset0x44; corresponding code sections match current fixed SEC bytes. Firmware `EA5T-14D544-BA.sec`, SHA256 `E7603ABF483036A7836901C8F9656AB28E716BC39162E6B10542BE71A2E6FAFF`: ipc .text length0x10400 equals SEC bytes at0x898ED4; IPCMP .text length0x3E00 equals SEC bytes at0xA6AED4. See that agent's scan output for exact comparison evidence rather than assuming any rebase.

Existing project inventory was examined before new imports; `cerf_re` did not contain IPCMP.dll, old ipc_analysis had mismatched binary. No image extraction repeated. No tracked code or branches modified by protocol agent. New script output/project files are under tmp only. Subsequent decompilations use -readOnly -noanalysis. Normal Ghidra cache access required narrowly approved tool escalation. No web URLs used; all findings derive from hashed guest firmware. No forbidden source trees read.

## Framing and checksum — verified high confidence

Matching IPCMP C0E23130 (full body `ipcmp_decomp.txt`, also `ipcmp_all.txt`) computes 16-bit additive sum of header bytes and data bytes. It unconditionally sets the third segment length3, stores low checksum at offset0x14, high at0x15, zero pad at0x16. This applies to ACK, LINK, reliable and other data builds. Reliable data updates per-Cid sequence only on initial send; retransmissions retain sequence through transaction-state flag.

Critical guest passage:

```c
sVar8 = 0;
for each header byte: sVar8 = (ushort)byte + sVar8;
for each payload byte: sVar8 = (ushort)byte + sVar8;
*(char *)((int)piVar3 + 0x15) = (char)((ushort)sVar8 >> 8);
piVar3[6] = 3;
*(char *)(piVar3 + 5) = (char)sVar8;
*(undefined1 *)((int)piVar3 + 0x16) = 0;
```

The same producer refuses `param_6 > 0x40` for Cid below0x20. ILP Cid28 is in this class. The ILP SetAssoc builder separately limits request payload to0x3f; this is an actual guest limit, not an arbitrary host cap.

Matching IPCMP C0E22780 (`ipcmp_all.txt`, function starts at line999 in initial output) removes trailer bytes before upper delivery and computes expected sum on header+remaining payload. For an under-capacity frame, all trailer bytes are in the data segment: if auxiliary trailer count is0 it drops the final pad byte, then removes two checksum bytes low/high. Auxiliary counts2/3 handle a trailer straddling/occupying the separate trailer storage. On checksum mismatch or invalid buffered lengths it resets/recycles, with no upper receive completion. On valid sum it invokes C0E21528 with stripped header/data lengths. ACK type forces header length4/data length0.

Critical guest passage:

```c
if (iVar5 == 0) piVar10[10] = uVar8 - 1; // pad removal, actual body above in artifact
// next two byte reads form little-endian sVar3 and decrement payload count
sVar4 = 0;
// sum header piVar10[9] bytes and stripped payload piVar10[10] bytes
if (sVar4 == sVar3) {
  if ((*(byte *)piVar10[1] & 3) == 2) { uVar9 = 4; uVar7 = 0; }
  FUN_c0e21528(*param_1,iVar5,uVar9,uVar7);
  return;
}
```

These excerpts are condensed to show the facts; full unedited decompiler bodies are in the artifacts. **Do not require pad byte zero on receive**: the transmitter emits zero, but the receiver drops it without testing its value. No guest-generated unpadded frame was found. Normal encoder output always has three trailer bytes.

## RLE — verified high confidence

C0E22C40 TX and C0E229B0 RX agree:

| RLE header | Meaning |
|---|---|
| 1..CF | H-1 literal bytes, then one zero |
| D0 | 207 literal bytes, no implied zero |
| D3..DF | H & 15 zeros |
| E0..FE | H & 31 literal bytes, then two zeros |
| D1/D2/FF in an RLE header position | Reject/reset parser |

The encoder zero-only case caps each zero run at15 and loops; literal count is capped207. A complete encoder output cannot contain an incomplete literal token. The receive parser is streaming and maintains remaining literal/zero counts; a truncated fragment must not be independently treated as complete. Main's one-shot decoder accepts truncated literals and still routes partial data. Root's `transport_baseline.log` demonstrates that difference.

Bounded encoded accumulator8192 means a vector decoder has a finite expansion bound; the largest RLE expansion factor is15. Decoder allocation can therefore remain bounded by existing accumulation rules, without a64-byte decoded-prefix cap.

## Stream delimiter / preemption — proved, separate from bounded decoder fix

- C0E22FA8 sets delimiter ctx+0x14 and resume marker ctx+0x15.
- IPC C09394F8 DriverEntry passes delimiter0 by default, or0x7e when its configuration flags bit0 is set; passes resume marker0xd1, through OID -0xffffff to IPCMP C0E21930 then setter C0E22FA8.
- C0E22C40 can interrupt a low-priority frame when a high-priority queue item arrives: saves active TX frame at ctx+0x78, emits delimiter and high-priority frame, then emits resume marker to return to saved low-priority frame. Cid below0x20 uses high-priority queue.
- C0E229B0 retains active RX frame ctx+0x84 and suspended frame ctx+0x88. A delimiter records pending-delimiter state at ctx+0x80; a second delimiter dispatches an ordinary active frame. When active+suspended both exist, a delimiter can dispatch the active frame. Resume marker restores suspended frame when no active frame exists.
- Consequently D1 is a valid stream resume marker outside RLE token position. Do not describe it as globally malformed.
- Main currently dispatches on each delimiter and has no suspended frame. The bounded length/checksum fix should explicitly retain this known limitation rather than pretending to solve full streaming. A separate future branch needs complete interleaved guest-frame vectors and snapshot state, including both active/suspended parser states.

## Reliable sequence / acknowledgements — verified matching binary

Matching `ipc_matching.txt` provides C093B890, C093BE18, C093C574. Recovered full RX dispatcher is C093D258, in `ipc_rx_dispatch.txt`; entry prologue was verified from raw instructions in `ipc_rx_start.txt` (C093D258 mov r12,sp; C093D25C push r0/r1; C093D260 push callee-saved registers). Disassembling/creating this missed function was temporary, readOnly discarded it.

- C093B890 emits header byte0 `(Cid<<2)|2`, byte1 expected-sequence<<1, window16 at+2. It increments channel expected-sequence ctx+0x48 modulo128 only when argument3 is nonzero, which RX sets after successful data acceptance. Window is receive FIFO free space, clamped0xffff.
- C093D258 accepts reliable sequence equal to expected value; expected-minus-one modulo128 is duplicate; any other value is unexpected. Duplicate/unexpected paths do not deliver payload and re-ACK current expected sequence until a configurable error counter threshold triggers link reset. Main instead ACKs every incoming sequence+1 and dispatches duplicates. This limitation is separate from checksum/length correction.
- C093BE18 accepts ACK sequence only inside current outstanding modular interval, updates peer window from bytes2..3 and clears/schedules completion for acknowledged slots.
- C093C574 maintains transaction retry counts, compares against configured retry limit, requeues original transaction while link-state7, and eventually invokes link reset after excessive failures. Main has no peer TX window/retry storage and ignores inbound ACKs; do not claim full reliability from its incrementing TX sequence alone.

## Decision for root's bounded implementation

Evidence supports: decode complete bounded RLE payload; reject incomplete literal runs; compute/check additive checksum; exclude three-byte nominal trailer from delivered logical data; never ACK malformed/checksum-failed packets; remove64-byte decoded prefix truncation. Existing root host-only baseline logs demonstrate63-byte valid SetAssoc gets only62 logical bytes,10-byte registration gets13, truncated literal receives ACK then fatal handler path. These are concrete reproducible errors without guest image changes.

Not addressed by this bounded fix: priority interleaving/resume markers, configurable delimiters, full reliable duplicate/window/retry semantics, overflow resynchronization, or snapshotting parser buffers. No signal values/defaults/timing fabricated. The fixed firmware provenance above provides proper bundle/module/address citations for the narrow behavior.
