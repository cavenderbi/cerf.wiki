> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/signals.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# ILP descriptor and stale-branch audit — 2026-09-07

Scope: fixed ford_sync_2 guest-ROM artifacts and existing CERF branch history. No extraction, execution, tracked edits, image writes, registry changes, external reference downloads, or USB probes. Source URLs: none used; local guest binaries are the primary reference. Prior notes are discovery aids, not independently verified truth.

## Evidence inventory

- `D:/Repositories/cerf/tmp/fresh_extract2/fs/Windows/SyncGen2.bcf`, SHA256 `74F5105B36F4791EE23E1306429E3C3AD5E56DF5159F0EC58925ECD0364ACB8C`. Byte-identical copies in `tmp/nk_extracted/fs/Windows` and `tmp/kernel_region_extracted/fs/Windows` verified this session.
- `tmp/verify_r5/ipc_ilprot.dll`, SHA256 `84A61B09DDF1BA6430814766E0B5BA57BFF7234256F1F13F7EDFACCF6A70EBCE`; prior decompilation `tmp/verify_r5/ilp_dump.txt`; project `tmp/verify_r5/proj/v5ilp.gpr`. Protocol agent owns project access.
- `tmp/fresh_extract3/fs/Windows/VNIGeneralSvc.dll`, SHA256 `F769EBE8A04FEFF2948DDECF52F0ADB8007FB2A2B61D6C40828C7C2FCF95043F`, PE base `0xC1570000`.
- `tmp/gpsdbg/VNIGeneralSvc.dll`, SHA256 `54029722BFBB835420FF5B0D4F1CAD21E24B501665F1010A0206465B8E71912C`, PE base `0x10000000`. Same section layout and identical first 32 instruction bytes of GPS-time function at RVA `0x280E0`; full binary equality is NOT claimed. `tmp/gpsdbg/vni_time.txt` and `vni_track.txt` are decompilations at this alternate base. For both files .text RVA `0x1000` maps file `0x200`.
- Existing prior notes: `tmp/sync2_signal_semantics.md`, `tmp/sync2_signal_map.tsv`, `tmp/bcf_full_signal_table.txt`; climate decompilations `tmp/verify_r5/vni.txt`, `feclimate.txt`. Some old prose claims runtime confirmation or photographs without available fresh corroboration; retain as prior evidence only.

## Verified descriptor structure and exhaustive audit

The BCF starts with BLBF and version 9. Its section directory gives these bodies. Reading actual bytes and applying `body + 0x18 + body[3]*4` gives:

| Signal bank | Section | Body file offset | Count at body+4 | body[3] | Descriptor start |
|---|---:|---|---:|---:|---|
| 0 | 1 | 0x6C | 43 | 8 | 0xA4 |
| 1 | 3 | 0x1E0 | 122 | 9 | 0x21C |
| 2 | 5 | 0x5E4 | 1129 | 13 | 0x630 |

Confidence high for bytes, counts, and width operation; medium for pointer-setup formula until BCF initialization code is freshly traced. Entry stride 4. Descriptor width = `(u32_le >> 26)+1`; wire bytes = `(width+7)>>3`. Exact guest consumer: `ipc_ilprot.dll 0xC08DCE54`, decompilation `ilp_dump.txt:681`: descriptor u16 at entry+2 shifted by 10, adds 8 then shifts by 3; accepts 1–8 bytes and accumulates little-endian into two initially-zero 32-bit words. Thus the ILP primitive transports raw zero-extended bits, not automatically signed integers. Signedness, physical units, and enum labels belong to each consumer and are NOT proved by width.

`all_bcf_descriptors.csv` records all 1294 entries with exact file offsets, raw words, bit/wire widths, and message indices. It deliberately leaves semantics unresolved. Low descriptor u16 masked by 0x7FFF selects a message/filter bucket: `ipc_ilprot.dll 0xC08DB2BC` uses it to select the circular list; this does NOT prove a CAN identifier or wire composite identifier.

| Commit / branch | Audited rows including head writes | Width disagreements | Conclusion |
|---|---:|---:|---|
| a01a3506 | 48 | 0 | Initial width list matches BCF |
| b4060dcb | 230 | 0 | 213 read +17 write descriptors match |
| 4649dd69 | 372 | 105 | Claimed grounding introduced unsupported widths |
| d93ac314 | 369 | 0 | Corrects all 105 mismatches and removes 3 duplicate entries |
| sync2-audio-entertainment | 369 | 0 | Same 352 read +17 write widths match |

Per-row reproducible results: `width_audit_<revision>.csv`. Merge b095dd17 imports vehicle service/widget and peer integration; it is historical context, not independent evidence.

Critical stale implementation limitation: read-table SigIDs `0x0200009B` (file `0x89C`, raw `0xFC000023`) and `0x02000217` (file `0xE8C`, raw `0xFC000097`) require 64 bits. `reported_`, `SetReportedValue`, and serialization temporaries in stale `ford_sync2_ilp_signals.{h,cpp}` are uint32_t. Serialization shifts uint32_t by `8*b` with b>=4, which is outside C++ shift bounds. Values cannot be represented faithfully and state save also stores only 32 bits. This is code-inspected, not a runtime-tested finding. Width-table correction alone is insufficient. Six other BCF entries outside that table are also 64 bits (see CSV).

## Framing versus composite semantics

High confidence: `ipc_ilprot.dll 0xC08DD3FC` reads count at frame+4, cursor at frame+6, then each separate SigID and byte-rounded value via `0xC08DCDC0` / `0xC08DCE54`. No adjacent field bit packing occurs in ordinary association indications. Bit 0x800000 in a SigID selects a separate fixed-eight-byte path via `0xC08DC204`, so descriptor enumeration is not the complete protocol namespace.

High confidence: `0xC08DB2BC` dispatches matching SigID to nodes whose TID matches, unless context+0x744 is nonzero. The existence of bypass is verified; the stale claim that this ROM enables VMCUSingleFilter still needs fixed-image registry evidence, and does not authorize changing that setting.

High confidence for inspected alternate-base decompilation: GPS time `VNIGeneralSvc 0x100280E0` (RVA 0x280E0; corresponding original-base VA 0xC15980E0; file 0x272E0) initializes hour/minute/second to invalid 0x18/0x3C/0x3C before draining a 24-byte-record queue at object+0x110. Status field must be 2,3,4; accepted SigIDs 0x11,0x0E,0x0F supply hour, second, minute respectively. Bounds are hour<=0x17 and minute/second<=0x3B. This clears any absent field to invalid on each drain.

GPS tracking `0x10028504` (RVA 0x28504; original-base 0xC1598504; file 0x27704), `vni_track.txt`, similarly initializes sentinel values then consumes fields 0x0B..0x0D and 0x12..0x18, accepting status 2/3/4. Missing fields do not preserve previous valid state. 0x16 computes `(raw-0x7FE)*10` for raw<=0xFFC; unit unresolved here. It publishes message 0x61A9 with 0x20-byte payload. Floating-point helpers and labels must be resolved before interpreting remaining fields.

Inference: delivering a full composite in the same queue drain is necessary for validity. One indication frame is a plausible scheduling strategy, not a proved hardware requirement. Separate frames can still share a drain; a grouped frame need not be atomic against concurrent queue reads unless the transport/queue lock proves that. Do not call the stale CompositeGroup table a wire-protocol structure.

## Assumptions and state/timing audit

- Initial reported values are zero but `reporting_` is false; stale service does NOT automatically claim valid zero defaults. Correct width/membership does not establish power-on vehicle values.
- Dearborn GPS preset and fixed July 2026 timestamp are explicit simulated scenario selections in widget, not measured defaults. No evidence supports enabling them automatically.
- `SetReportedValue` always sets pending, even if unchanged; stale changed-signal naming does not imply proved change-only semantics.
- Four subscribers per SigID is an implementation limit, not a limit established from guest linked-list traversal.
- Republish every second watchdog pet and cyclic fallback are implementation policies. Consumer freshness timeout may justify requiring a freshness model, but does not prove vehicle cadence or duplicate-notification behavior.
- Saving values, report flags, pending flags, subscription TIDs, and cycle index by table position is emulator policy. Repository hibernation explicitly requires same-build round trips and rejects cross-build images; table reorder across builds is therefore not a compatibility defect. Mutable-state completeness and guest reset/disassociation semantics still require verification.
- `TakeChangedSignals` clears flags before packet construction/delivery. A complete delivery model must account for failed or deferred transmit and coherent composite snapshots, based on protocol evidence.

## Prioritized bounded next experiments

1. Freshly trace BCF descriptor pointer initialization and full eight-byte pack/unpack paths in ipc_ilprot; preserve 64 bits in any future model. Offline test using distinct high/low words, subbyte widths, and 0x800000 special IDs. Do not commit tests/probes.
2. Reproduce consumer queue-drain lock boundaries to determine whether one frame guarantees composite atomicity. Use existing general project and copy/read-only mode if in use; no ROM extraction needed.
3. Resolve fixed-image VMCUSingleFilter value read-only, then test two subscribers with distinct TIDs and composite delivery without altering registry.
4. Trace origin and uses of the two 64-bit boot-read fields; do not turn known width into invented value or string encoding.
5. Follow unsubscribe/reset paths and reliability ACK state before preserving/replaying subscriptions across emulator save/restore.
6. Consumer semantics first: connect signal to registration, use-site conversion, invalid ranges, and named publication. Then controlled host-side simulation only where expected behavior is fully derived; physical-unit evidence gaps can later use actual unit without new USB probes.

This pass is research only: no implementation was made. The user allows later evidence-driven experiments; USB probes still require concrete need and authorization.
