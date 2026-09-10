> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/gps_probe_reconciliation.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# GPS/ILP probe reconciliation — 2026-09-08

Reviewed E:/Probes/GpsIlp/RUN_31111056/FINDINGS.txt and track.csv against branch sync2-ilp-signals, HEAD 8c9c688e. This is a semantic/code review; no production changes or probe-media writes were made.

## Changes needed in the branch

1. Correct 105 signal widths in ford_sync2_ilp_signal_tables.h and remove duplicate IDs 0x00000010, 0x0100004F and 0x01000050. There are 355 entries but 352 unique signals. The audit reads each referenced descriptor directly from the original SyncGen2.bcf, verifies it against the earlier raw descriptor ledger, and computes width as (raw >> 26) + 1. Full differences: probe_branch_width_audit.json. BCF SHA256 74f5105b36f4791ee23e1306429e3c3ad5e56df5159f0ec58925ecd0364acb8c. Duplicate entries are unreachable through IndexOf and can be revisited by cyclic iteration; they must not have separate subscription/value state.
2. Correct storage and serialization together with those widths. Signals 0x0200009B and 0x02000217 require 64 bits, currently declared as 3 and 1. reported_, ReportedValue/SetReportedValue, indication/read packing and snapshot writing currently use uint32. Merely correcting the table would make the existing shifts exceed the value width. Preserve all eight bytes end to end; do not assign unverified meanings/defaults to these fields.
3. Correct the GPS debug preset's time fields: SID 0x11 is hour, 0x0F is minute, 0x0E is second. The preset documented as 20:20 UTC currently sends 20:00:20. For 20:20:00 use 0x11=20, 0x0F=20, 0x0E=0.
4. Replace the generic Tracking preset interpretation with named raw fields. The existing heading raw 180 means approximately 1.8 degrees, not 180 degrees. Altitude raw 0 converts to -20460 output units. Those values are accepted by the guest but should not be mistaken for a sensible location preset. Select physical preset values only after the units are resolved; speed and altitude units remain unproved here.
5. Use the corrected guest-output layouts below for capture decoding and comparisons. Feed raw SIDs through ILP; do not substitute a DataManager output structure into a Cid-28 signal payload. The guest owns conversion/publication. PRNDLSt Park=0/Reverse=1/Drive=3 is useful downstream evidence, not yet a numeric mapping for its upstream ILP signal. Likewise, fixed zero-filled DataManager buffers do not establish an upstream zero value.

## GPSData.Time: unknown counter resolved

VNIGeneralSvc.dll C15980E0 constructs this 8-byte type-3 record:

| Offset | Field | Raw source |
|---|---|---|
| 0 | uint8 hour | SID 0x11; valid 0..23, invalid sentinel 24 |
| 1 | uint8 minute | SID 0x0F; valid 0..59, invalid sentinel 60 |
| 2 | uint8 second | SID 0x0E; valid 0..59, invalid sentinel 60 |
| 3 | Unwritten stack padding | No signal; ignore |
| 4 | uint32 sample timestamp | Last accepted ILP queue record's word at offset 16 |

Literal C15982F0 points to the guest log format '[GPS_Time]: %ul ms %u hrs %u mins %u secs'. It confirms byte order and timestamp intent. All 415 complete captured Time records satisfy the hour/minute/second ranges. First is 11:49:04, last 12:01:56; padding happens to remain DE. A numeric interpretation of all four leading bytes incorporates that padding.

The CSV has initial successful name-resolution rows with missing type/length/payload. I count 415 complete payload records for each GPS field, rather than 417 complete four-field samples. Initial resolution success must be counted separately from value reads.

## GPSData.Tracking: corrected field layout and raw mapping

VNIGeneralSvc.dll C1598504 builds the record; C1598BC8 registers its ten source signals. Literal C1598B74 names the fields P, V, H, Hdg, MSL, A/I, CDir, Spd, Dim and satellite count. Dedicated warning strings explicitly identify PDOP, VDOP, HDOP, heading, MSL altitude, actual/inferred position, compass direction, dimension and satellites.

| Offset | Output | Raw SID | Conversion/validation |
|---|---|---|---|
| 0 | float PDOP | 0x0D | raw * approximately 0.2; raw 0..29, otherwise 1000 |
| 4 | float VDOP | 0x12 | raw * approximately 0.2; raw 0..29, otherwise 1000 |
| 8 | float HDOP | 0x13 | raw * approximately 0.2; raw 0..29, otherwise 1000 |
| 12 | float heading | 0x15 | raw * approximately 0.01; raw 0..35999, otherwise 400 |
| 16 | int32 MSL altitude | 0x16 | (raw - 2046) * 10; raw 0..4092, otherwise 30000; unit unresolved |
| 20 | uint8 actual/inferred position | 0x0B | raw 0..1, otherwise 255; polarity unresolved |
| 21 | uint8 compass direction | 0x0C | raw 0..7, otherwise 255; directional enum unresolved |
| 22 | uint8 speed | 0x14 | raw 0..253, otherwise 255; unit unresolved |
| 23 | uint8 dimension | 0x17 | raw 0..2, otherwise 255; enum unresolved |
| 24 | uint8 satellites in view | 0x18 | raw 0..29, otherwise 255 |
| 25..27 | Unwritten stack padding | none | Ignore; not a timestamp or a value |
| 28 | uint32 sample timestamp | queue record | Same queue timestamp field as Time/Date/Position |

The double constants reconstructed from literal words are 0.20000000298023224 and 0.009999999776482582; output is narrowed to float. This distinction matters when exact replay is compared.

The first captured record decodes to PDOP 1.2, VDOP 3.8, HDOP 1.8, heading about 255.37, MSL 330, actual/inferred 0, compass 6, speed 0, dimension 2, satellites 5. Across complete records, the speed byte spans 0..68 and satellites 5..11. The first three floats are conclusively DOP metrics, not ground speed. The findings' pair of uint16 fields actually combines four independent uint8 values; its word at offset 24 combines satellite count with padding.

## Date and Position refinements

C1597CEC confirms Date's four words: year, month, day, sample timestamp. Raw SID 8 has base year 2010; SID 9 and SID 10 are zero-based month/day. These transformations occur inside the guest.

C1598F60 confirms Position's signed degree fields, minute floats, sample timestamp and final status word. Offset 20 is **not reserved**: 0 is the normal valid path, invalid inputs set 1, and queue-status 1 sets 2 with invalid coordinate sentinels. Offset 0 should also be decoded as signed, even though the captured latitude is positive. Hemisphere selectors are only used to negate minutes when the degree component is zero; the degree fields already encode signed position through offsets. Do not apply a second sign to an already negative degree field.

## Another useful OID recovered

C1587A84 reads one byte from IBD0 via selector 0x005800A0, DIAG_OID_VEHSPEED_NETWORK:

- 0 selects I-CAN.
- 1 selects MS-CAN message 0x425.
- 2 selects MS-CAN message 0x3A.
- Failed read or other returned value selects the I-CAN configuration; failed device open leaves the preexisting object setting unchanged.

Names are corroborated by literals C1587BD4/C1587BE4/C1587BE0/C1587BDC. This is a configuration selector, distinct from the live DrivingRestrictions.VehicleSpeedSt payload. The capture alone does not reveal its configured value.

## Evidence and limits

Fresh read-only Ghidra output: gps_probe_consumers.txt, gps_tracking_probe_consumer.txt, gps_probe_identity.txt. Literal bytes read directly from the same PE: gps_probe_literal_evidence.txt. Capture decode checks: gps_probe_decode_check.json. Guest module is tmp/fresh_extract3/fs/Windows/VNIGeneralSvc.dll, SHA256 f769ebe8a04feff2948ddecf52f0adb8007fb2a2b61d6c40828c7c2fcf95043f, matching the project metadata. The new functions were inspected, not executed in an ARM harness this pass. Earlier transport SEC linkage does not automatically prove this module's provenance; claims here are tied to this exact guest artifact.

These findings remove the need for another physical capture merely to identify Time's encoding or Tracking's fields. A new capture may help resolve speed/altitude units and enum polarity, but consumer tracing should be exhausted first. No physical probe was run and FINDINGS.txt/track.csv were preserved. No production source or GPU changes were made.
