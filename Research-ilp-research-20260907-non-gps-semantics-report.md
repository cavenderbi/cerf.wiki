> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/non_gps_semantics/report.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Non-GPS CSV semantics pass — 2026-09-08

## Scope and coverage

All **255 case-sensitive non-GPS datapoint names and 52,786 complete non-GPS rows** in E:/Probes/GpsIlp/RUN_31111056/track.csv were inventoried. `ledger.csv` is the compact exhaustive ledger; `ledger.json` retains observed domains, transition counts and selected transitions. Each entry carries semantic confidence. Identity, PIN and security-key payloads are redacted. The pass is exhaustive for capture classification, with deeper original-guest producer/consumer tracing for speed, gear and SYNC power mode.

**53 names returned short/scalar/string content; 202 names returned only 512 zero bytes.** Every complete record reports ok=1, but the exact older probe executable/source contract is unavailable. Discovery rows have only three columns and differ from the newer README schema. Therefore those 202 entries are **unverified zero-buffer responses**, not established registered empty structures, supported features, boolean false values or zero ILP signals. This changes FINDINGS.txt's claims about climate and PHEV data. Their meaning remains unknown. Existing content gives 38 type1 names,12 type2 names,3 non-GPS short type3 names (speed,power,key); the key is intentionally opaque.

The parent independently validated counts and camera/gear correlations in ../non_gps_capture_coverage.md/json. All observed constants remain observations, not physical-state enum proofs. E.g. Disc.Error=2 during no disc is a condition-correlated observation; LockStatus2→1 is not yet an unlock/lock mapping. Case-distinct ValetPIN/ValetPin names are retained separately without claiming aliasing.

## Original guest evidence

- VNIGeneralSvc.dll, existing tmp/fresh_extract3/fs/Windows extraction, SHA256 `f769ebe8a04feff2948ddecf52f0adb8007fb2a2b61d6c40828c7c2fcf95043f`, base C1570000. Existing tmp/ghidra_vni_proj/vni_proj opened readOnly/noanalysis; changes discarded.
- SMService.dll, same extraction directory, SHA256 `0d2a572c466eb973f96dd20699a8c736610f09e2b0eabe0b7dcaa038a70f0574`, base42C50000. Imported into private scratch sm_project/sm.gpr with bounded analysis. No original binary was modified.
- `sm_mapping.txt`: SMService42C5F828 receives EVM events and publishes named DataManager values. `sm_literal_evidence.txt` independently resolves name literals, so the following are verified forwarding paths rather than similarity-based guesses.
- `speed_gear.txt`, `gear_event.txt`, `speed_select.txt`, `gear_caller_listing.txt`, `consumers.txt`, and `power_field_literals.txt` provide fresh producer evidence. The c1597890 partial decompilation in consumers.txt is an interior fragment and must NOT be used as the complete function; use full C1597744 in speed_gear.txt.
- No forbidden Microsoft sources, probe runs, guest boots, image writes or production edits were used.

## DrivingRestrictions.VehicleSpeedSt: decoded, with padding caveat

SMService42C5F828 handles event0x80EA only if payload length>=8 and byte2==3, then DPSetValue(name,3,payload,8). Name pointer42C60570 resolves to DrivingRestrictions.VehicleSpeedSt at42C56CE0. VNIGeneralSvcC1597744 constructs that event as follows:

| Offset | Field | Evidence |
|---|---|---|
|0|uint16 speed value|Low16 of source signal; no scale conversion in this builder|
|2|uint8 validity/status|Published valid branch explicitly writes3|
|3|Unwritten stack padding|Builder writes short at local38,byte at local36,timestamp at local34; intervening byte never assigned|
|4|uint32 sample timestamp|Copied from accepted queue record word4 (record offset16)|

Diagnostic atC157B468 says Speed(Kph) and milliseconds, but does **not** prove the physical scale of the integer. Do not label10905 as10905km/h, or silently choose0.01km/h. `speed_decoded.json` verifies207 payloads,191 distinct low16 speed values,range0..10905; byte2 always3 and padding always0xC0. The first word0xC0030000 includes padding and is not a uint32 speed. Compare meaningful fields only.

The producer's status1 error branch publishes speed0,status0,timestampFFFFFFFF, but SMService rejects status!=3. Consequently the DataManager value can remain at its last accepted speed when the upstream source becomes invalid. An eight-byte DP read is not proof of current upstream validity; timestamp freshness matters.

C1587BF8 selects the listener based on configuration read by C1587A84 from IBD0 OID005800A0:

| OID selector | Diagnostic network | Speed SID | Status SID | Additional quality SID |
|---|---|---|---|---|
|0/default|I-CAN|02000046|02000049|none|
|1|MS-CAN0x425|00000028|00000027|00000026|
|2|MS-CAN0x3A|00000019|0000001A|0000001B|

C15979D0 stores these parameters; C1597744 consumes them. Valid status3 permits0x80EA. The additional quality byte is used by sibling event0x4A49, not this DataManager structure. The CSV does not establish the configured selector. These SIDs are raw signal inputs; the eight-byte DataManager payload is a guest-built event.

## DrivingRestrictions.PRNDLSt: raw gear path and hysteresis

C1588688/8690 construct SID02000048 and pass it to CPRNDL constructorC159B8AC. C159B6B8 reads that signal value and queue timestamp. With zero configured hysteresis it publishes unchanged viaC159B63C as EVM0x80E9, payload `{uint32 gear,uint32 timestamp}`. With hysteresis configured, C159B76C specifically delays transitions to value1 and may preempt the delay if another value arrives. Do not require instantaneous raw-signal/DataManager synchronization.

SMService42C5F828 accepts0x80E9 length>=8 and publishes only its first word with DPSetValueDWORD. Pointer42C6056C resolves DrivingRestrictions.PRNDLSt at42C56CA8. Thus the DataManager gear number is directly related to raw SID02000048; the timestamp is retained internally but omitted from the four-byte datapoint.

Observed sequence is0→1→3→0. FINDINGS.txt supplied vehicle history labels this Park→Reverse→Drive→Park; the captured RVC association independently supports reverse1. Treat Park0/Reverse1/Drive3 as capture-condition mappings; other positions remain unmapped. Guest code proves pass-through and value1 delay, not a complete physical gear enumeration.

## SYNC.PowerMode: 10-word record, not VehiclePower.PowerMode

VNIGeneralSvcC158E970 publishes event31000(0x7918) with40 bytes from object+2F4. SMService42C5F828 forwards all40 bytes unchanged with DPSetValue(name,3,payload,40). Pointer42C60564 resolves SYNC.PowerMode at42C51A30. Diagnostic format literals identify nine fields; C158F27C computes all10.

| Offset | uint32 field | Captured value |
|---|---|---|
|0|APIM_Mode|4|
|4|CCPU_Mode|0|
|8|PowerStatus|5|
|12|VoltageError|0|
|16|TempError|0|
|20|InfotainmentPowered|1|
|24|LoadShedActive|0|
|28|Derived flag (no verified name)|0|
|32|WakeSource|12|
|36|RebootSource|8|

C158F27C computes PowerStatus from input PowerStatus bits5..7; VoltageError/TempError/InfotainmentPowered/LoadShedActive from masks10/08/04/02 hex respectively. Word7 is true iff a separate query of SID02000000 returns3 and the decoded status is in2..6. Keep it a derived predicate until its name is verified. CCPU_Mode uses the incoming PowerState; APIM_Mode is a derived mapping with special cases, not a direct raw ILP value. WakeSource is decoded inC158EC78 from state/flags/door/CD inputs. RebootSource8 is assigned when an internal flag is clear; its human enum label remains unproved.

All207 power records are identical. VehiclePower.PowerMode=7 is a separate scalar name; do not conflate that7 with APIM4/CCPU0/PowerStatus5. No capture-derived power transitions or complete enum mappings are established.

## Concrete changes justified

1. Update non-GPS field documentation/any offline capture decoder: replace VehicleSpeedSt's two-uint32 model with uint16+status+ignored-padding+timestamp. Track unique speeds independently from timestamps. Avoid exact byte equality on padding.
2. Document/register the verified raw speed/status SID alternatives and PRNDL SID02000048, retaining network-selector dependence and optional reverse hysteresis. Do not feed DP event records into ILP wire values.
3. Add SYNC.PowerMode's verified ten-word layout and named fields; keep raw signal / event / DataManager names separate. No new physical enum defaults are justified from a single constant sample.
4. Correct the capture evidence language:202 zero-buffer names have unresolved result validity. Do not initialize their corresponding emulated features to zero or claim supported/unsupported HVAC/PHEV from these replies.
5. No additional production behavioral change is established solely by this pass. Existing generic ILP storage/width fixes apply to all covered raw SIDs, whereas this CSV is mostly downstream application data. If current source has invented physical-speed scaling, full gear enums or power defaults justified by this CSV, remove those claims or replace them with explicit unresolved documentation. A controlled reference is still needed for speed scaling and power enums.
