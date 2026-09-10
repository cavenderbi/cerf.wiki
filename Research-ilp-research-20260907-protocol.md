> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/protocol.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# ILP protocol research — 2026-09-07

Scope: read-only main-worktree VMCU audit and guest reverse engineering. No tracked changes, branch changes, image writes, guest events, registry edits, USB probes, or forbidden source references. Read CLAUDE.md and investigation/style rules. Main source was read with git show main:cerf/boards/ford_sync2/ford_sync2_vmcu_peer.{cpp,h} because checkout was unrelated.

## Provenance / reproducibility

- Existing guest binary `D:/Repositories/cerf/tmp/verify_r5/ipc_ilprot.dll`; SHA256 `84A61B09DDF1BA6430814766E0B5BA57BFF7234256F1F13F7EDFACCF6A70EBCE`, identical to `tmp/fresh_extract2/fs/Windows/ipc_ilprot.dll`. Existing project `tmp/verify_r5/proj/v5ilp.gpr`, program `/ipc_ilprot.dll`; reused, not re-extracted.
- `tmp/kernel_region_extracted/fs/Windows/ipc_ilprot.dll` SHA256 `0D1F7B45575461833AD9E4E66421194837D383CB1C99A84F86789B8A815023C1` differs. Do not silently combine addresses/claims across these files. Exact bundle-to-extracted-file provenance remains to be joined with extraction manifests before shipping citations.
- Existing `tmp/verify_r5/ilp_dump.txt` provided C08DE3A4, C08DCFEC, C08D9A10 and other bodies.
- Fresh Ghidra 12.1.2 readOnly/noanalysis outputs in this directory: `protocol_decomp.txt`, `protocol_builders.txt`, `protocol_data.txt`. Scripts in `protocol_scripts/`. `DecompMany` tries createFunction only for absent functions, but readOnly prevents project persistence. All successfully used ILP entries already existed.
- Headless required auto-approved sandbox escalation for normal Ghidra script cache; redirecting APPDATA/LOCALAPPDATA/USERPROFILE let project open but Java script loader failed. Successful command form: analyzeHeadless.bat D:/Repositories/cerf/tmp/verify_r5/proj v5ilp -process ipc_ilprot.dll -readOnly -noanalysis -scriptPath D:/Repositories/cerf/tmp/ilp_research_20260907/protocol_scripts -postScript DecompMany.java OUTPUT ADDRESSES.
- Source URLs: none used for this subtask; evidence is extracted guest binaries, not web assertions. Do not invent a URL for guest code.
- Separate existing `tmp/ghidra_proj/ipc_analysis.gpr`, `/ipc.dll` opened readOnly, but main's C093B890/C093BE18/C093C574 addresses were absent. `tmp/ipc_exports.txt` has DriverEntry C02494F8, so a different address space/version may be involved. `transport_decomp.txt` records NO FUNCTION, not confirmation. Do not reinterpret those addresses without verifying module identity/base.

Confidence: **verified-high** = explicit executable producer/consumer decompilation; **implementation fact** = inspected CERF source only; **hypothesis** = plausible but not proved; **unresolved** = further evidence required.

## Protocol ledger

| Item | Verified behavior | Evidence / confidence |
|---|---|---|
| Channel | DriverEntry opens IPC channel with first byte 0x1c and queue field 0x40. Main chooses Cid 28. | C08D7D00; verified-high for guest fields, 28↔0x1c conversion is tool-derived. |
| TID | 16-bit little-endian bytes 2..3 independent of transport sequence. Generator returns low 16 bits of Ordinal1491(ctx+0x18,1); initial ctx field cleared in DriverEntry. | C08DCCD0, C08DD274, C08DCFEC; verified-high. Exact external ordinal name not independently resolved here. |
| Completion dispatch | 0x82, 0x85, 0x86 require payload length exactly 4. 0x84 requires at least 6. Match TID against outstanding slot+0x34, stride 0x1c, status copied to slot+0x48; event signaled. Max 0x40 slots. | C08DC334, C08D9468, C08D9A10; verified-high. |
| SetSignalsAssoc | Type2, byte1 zero, TID16, count16, then repeated SID32 little-endian plus value bytes determined from signal metadata. Batches fit at most 0x3f payload bytes. Set caller requires completion status zero. | C08DD274, C08DD9A0; verified-high. Does not establish whether physical signals latch or echo. |
| GetSignalsAssoc | Type4, byte1 zero, TID16, count16, then repeated SID32. Builder budgets expected return bytes even though request serializes only IDs. Reply uses same SID/value packing. | C08DCFEC, C08DCCF0, C08DE3A4; verified-high. |
| Empty Get reply | Wakes pending event but requested count mismatch causes return 0xC0000030. It is not equivalent to a successful signal default. Main header comment already acknowledges failure + VNIAudioSvc caller skip; cpp comment alone is less explicit. | C08DE3A4 ending comparison against local_1b68; verified-high. |
| Filter request | Type5 length 0x1a; SID32 at +4, mapped filter mode byte at +8, parameter words start +10. Raw guest filter enum maps 0→wire1,2→14,3→2,4→3,5→4,6→8,7→9,8→5,9→10,10→13,11→12,12→11; other modes→0. Flag 0x4000 can force wire0; flag0x8000 triggers registration after successful filter. | C08D9A10; verified-high layout/mapping, enum names/units unresolved. |
| Filter completion | Status0 or0x40 accepted. | C08D9A10; verified-high. |
| Notification registration | Type6 length10: [06][mode][TID16][count16=1][SID32]. mode0 when raw filter kind masked by0xffff3fff is0, otherwise5. Chooses original or alternate SID from filter +0x10/+0x14. | C08D9468; verified-high layout, mode naming unresolved. |
| Registration completion | Only status0 accepted. Main BuildIlpComplete comment incorrectly groups C08D9468 with C08D9A10 as accepting0/64; actual transmitted status0 is valid. | C08D9468; verified-high. |
| Indication | Type0x0a dispatched only when length>10; status byte1, TID16 +2,count16+4, records +6. Accepted statuses0,0x20,0x88,0x81,0x82. Internal status maps respectively2,0,1,2,2. | C08DC334/C08DD3FC; verified-high mapping, semantic labels unresolved. |
| SID | Four LE bytes; top byte indexes association context. Mask0x00800000 chooses composite handling; composite path uses low0x007fffff as identifier then reverses eight wire bytes into local CAN-like frame data. | C08DCDC0/C08DD3FC/C08DC204; verified-high mechanics. Do not infer each composite's CAN identity purely from naming. |
| Scalar width | Metadata high six bits store width-minus-one; byte count=((meta>>10)+8)>>3, bounded1..8. Scalars are assembled low-byte-first into zeroed 64-bit storage. Signedness/physical conversion belongs downstream. | C08DCE54/C08DD274; verified-high storage semantics. |
| Scalar notification association | Match SID and, unless VMCUSingleFilter enabled, incoming TID equals filter record+0x34. Same SID alone is insufficient. | C08DB2BC; verified-high. |
| Composite routing | C08DC204 normalizes frame identifier, finds association, checks context-enabled mask and descriptor byte+9 bit8 clear, then routes existing vs new handling to C08DB548/C08DB63C. | C08DC204; verified-high gates, deeper change/timer semantics unresolved. |
| Additional response | Type0xc2 length10 carries status, SID32+4 and association16+8; lookup uses C08D8EC0 and calls C08DAD28 with1 only for status0. Main handles inbound request types only2/4/5/6. | C08DC334; verified-high structure, originating request and exact purpose unresolved. |

## Timing / state

C08D581C configuration reader defaults: IPCSendTimeout800, SetFilterRetryTimeout5000, VMCUResponseTimeout1000, VMCUSingleFilter0. Exact string literals: C08D1270 IPCSendTimeout; C08D1244 SetFilterRetryTimeout; C08D121C VMCUResponseTimeout; C08D11B4 VMCUSingleFilter. These are guest defaults, not a license to modify registry or invent a VMCU publication period. C08D7D00 stores send timeout atctx+0x738, response timeout+0x73c, filter retry timeout+0x740, single-filter+0x744. C08D9340 computes remaining deadline against tick counter and retries IPC send after event wait; response wait uses+0x73c. C08DE3A4/C08DD9A0 multiply response timeout by batch count. Exact ms interpretation follows CE APIs but import ordinal names were not independently resolved in this subtask.

Main implementation facts: ACKs transport immediately, then handles payload; increases independent ILP TX sequence modulo128; ignores inbound transport ACK frames; no retained reliable TX window or retransmission state. Outer accumulator is bounded8192, but `dec[64]` truncates decoded frames. Handler length includes checksum/trailer because OnGuestTx passes n-2 without stripping them. It neither verifies checksum nor rejects all truncated literal runs in Deframe. Save/Restore retains link state and TX sequences but not `tx_frame_`, and there is no ILP filter, value, or subscription state to restore. These are implementation limitations, not proof of observed guest breakage.

## Prioritized bounded experiments / fix candidates

1. **Transport prerequisite, no signal values:** copy/extract exact IPCMP/IPC matching bundle metadata and decompile framing/checksum + reliable RX/TX. A host-side ignored harness should test actual frame lengths, trailer exclusion, malformed literal rejection, sequence wrap and duplicate RX. Main 64-byte decode cap plus guest SetAssoc maximum63-byte payload makes truncation a realistic boundary (transport adds header/trailer), but confirm guest-generated batch and exact trailer before implementation. Do not increase arbitrary buffer sizes without end-to-end length semantics.
2. **Subscription semantics:** decode boot type5 and6 request tuples, retaining full 16-bit TIDs and mode. Compare scalar vs composite paths; show that a notification targets a real association and passes existing filter/status gates before any value injection. Then decompile C08DB548/C08DB63C and C08DAF58 for change suppression and queue behavior.
3. **Read failure vs default:** follow real callers of C08DE3A4 through ILP API, prove what happens after0xC0000030 for boot-read SIDs. Never treat empty response as zero or absent-default evidence. Main's unconditional success on Set/filter/register only confirms envelope handling; no modeled underlying behavior follows.
4. **Save/restore:** byte-split a valid frame around snapshot; compare restored RX parser stream with uninterrupted run. If the board serializer contract requires mid-frame fidelity, persist partial accumulator (and any subsequently modeled subscriptions/TX window) in a dedicated branch with version implications checked. Do not commit the harness.
5. **Cosmetic citation correction only:** main comment should distinguish type5 accepts0/64 from type6 accepts0. This is low-impact and evidence-backed, but it is not a functional ILP deliverable by itself.

No implementation recommended yet for arbitrary default signal values, enum guesses, periodic broadcasts, or UI-conditioned responses. No hardware/USB experiment concretely needed before the binary gaps above.
