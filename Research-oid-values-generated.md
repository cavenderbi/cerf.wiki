> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/oid_values_generated.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC2 diagnostic-OID (As-Built) whitelist

Companion to media_power_and_canio.md (local artifact: `media_power_and_canio.md`). That doc
traces the mechanism end to end; this one is the reference catalog of the
individual OID codes themselves.

## Mechanism recap

Diagnostic/As-Built OIDs (the `0x00XX00A0`-style family the guest calls
`DIAG_OID_*`) are a distinct namespace from ILP signal SigIDs
(`0x02000000`-family, see vni_signals.md (local artifact: `vni_signals.md`)). A service
DLL reads one via `inbound.dll`'s `IBD0:` stream driver
(`IBD_IOControl`, IOCTL `0x228008` -> `FUN_c0b164ec`), which checks the
OID against a whitelist baked into a **separate ROM module**,
`OIDTable.dll` (9728 bytes, sync_2 bundle), before dispatching the value
request onward. CERF answers these on the As-Built OID channel, Cid 38
(`kInboundCid`), implemented in
ford_sync2_vmcu_inbound.cpp (local artifact: `../../cerf/boards/ford_sync2/ford_sync2_vmcu_inbound.cpp`) -
`FordSync2VmcuPeer::AppendGroundedOidValue` is the single place new OIDs
get grounded.

## OIDTable.dll whitelist format

sync_2 OIDTable.dll `g_OIDTable` @ 0xC11B20C0, `g_OIDTableSize` @
0xC11B2D2C. The byte distance between the two symbols (0xC6C = 3180
bytes) divided by the record stride below gives the entry count.

Each entry is a fixed 20-byte record (verified via raw hex dump of the
first 10 entries):

| offset | size | field | meaning |
|---|---|---|---|
| 0x00 | 4 | OID | the 32-bit code (as sent by IBD_IOControl / read from IBD0:) |
| 0x04 | 4 | reserved | mostly 0; a handful of entries carry a nonzero source/group tag, not yet decoded |
| 0x08 | 4 | valueCellPtr | pointer to a small per-OID storage cell (its own live current-value slot inside OIDTable.dll, not a name string - most cells sit in a tight one-byte-apart block starting ~0xC11B2D4C) |
| 0x0C | 4 | size | value size in bytes. Cross-checked against a live capture: OID 0x0002001E has size=32 here, and a real SYNC2 unit logs `updateStringOID(): Updating OID 0x0002001E (32 bytes)` for that exact OID - confirms the field. |
| 0x10 | 4 | padding | always 0 in every entry observed |

**159 entries total** (3180 / 20). 144 of them are size=1 (single
byte, read/printed with `%02X`, matching every OID this session
grounded); the rest range from 2 to 2048 bytes.

## Confirmed OID -> semantic name mappings

Each of these was pinned down by disassembling the exact
`mov r3,#hi / orr r3,r3,#lo / str r3,[r11,#-N]` literal-load sequence
immediately preceding the guest's own IOCTL call, then matching the
following printf/NKDbgPrintfW call to its format string via reference
xref - not guessed from print order (an earlier pass in this
investigation mis-swapped STEERING_WHEEL and HW_SWC by assuming print
order matched read order; both were re-verified by direct
instruction-address-to-string-xref match before being trusted).

| OID | Name | sync_2 module / address | CERF value | Real-hardware capture |
|---|---|---|---|---|
| 0x000100A0 | DIAG_OID_STEERING_WHEEL | VNIButtonSvc.dll FUN_c1525f9c 0xc1525f2c | 0x00 | 0x00 |
| 0x000300A0 | DIAG_OID_RSEM_AVAILABILITY | VNIButtonSvc.dll FUN_c1525f9c 0xc1525fbc | 0x00 | 0x00 |
| 0x001400A0 | DIAG_OID_CLIMATE_TYPE | VNIButtonSvc.dll FUN_c1525f9c 0xc1525e94 | 0x01 | 0x01 |
| 0x003900A0 | DIAG_OID_HW_SWC | VNIButtonSvc.dll FUN_c1525f9c 0xc152604c | 0x01 | 0x01 |
| 0x002A00A0 | WERSDest1stLetter | (grounded pre-existing; VNIGeneralSvc.dll ReadDestinationCode sub_C15A7364) | 'U' | - |
| 0x002B00A0 | WERSDest2ndLetter | (grounded pre-existing; VNIGeneralSvc.dll ReadDestinationCode sub_C15A7364) | 'S' | - |

All six are implemented in
ford_sync2_vmcu_inbound.cpp (local artifact: `../../cerf/boards/ford_sync2/ford_sync2_vmcu_inbound.cpp`),
and the four button-service ones were verified end to end against a
live CERF build/run: `VNIButtonSvcHandlerThread` now logs
`DIAG_OID_CLIMATE_TYPE = 0x01`, `DIAG_OID_STEERING_WHEEL = 0x00`,
`DIAG_OID_RSEM_AVAILABILITY = 0x00`, `DIAG_OID_HW_SWC = 0x01` -
byte-for-byte matching the real unit's capture.

## Named OIDs without a confirmed numeric code (27)

These `DIAG_OID_*` identifiers were found via string search across
every sync_2 service DLL (VNIButtonSvc, VNIAudioSvc, VNISending,
VNIRadioSvc, VNILib, VNIBEVSvc, VNIClimateSvc, aqSDK, canio, inbound,
AuxMediaService, VNIDiagSvc, VNIGeneralSvc), but unlike the six above,
their callers don't use the VNIButtonSvc-style inline
`mov/orr/str-to-r11-local` idiom - they call a shared helper
(`readInboundConfig`-style functions), so the literal OID code lives in
a data word or a caller several frames up, not immediately before the
read. Resolving each would need per-DLL tracing of its own helper
function, not yet done:

| Name | sync_2 module |
|---|---|
| DIAG_OID_BACKLIGHTPWM | VNIDiagSvc.dll |
| DIAG_OID_BEV | VNIDiagSvc.dll |
| DIAG_OID_CGEA_VERSION | VNISending.dll, VNIClimateSvc.dll, VNIGeneralSvc.dll |
| DIAG_OID_DISPLAYTYPE | VNIDiagSvc.dll |
| DIAG_OID_DISPLAY_DEVICE_STATUS | VNIDiagSvc.dll |
| DIAG_OID_DISPLAY_SYSTEM_ERROR | VNIDiagSvc.dll |
| DIAG_OID_EXTERNALCD | VNIRadioSvc.dll |
| DIAG_OID_FLANK_GUARD_HMI | VNIGeneralSvc.dll |
| DIAG_OID_ILLUMINATION_TYPE | VNIGeneralSvc.dll |
| DIAG_OID_MESSAGE_CENTER_HMI | VNIGeneralSvc.dll |
| DIAG_OID_MULTI_CONTOURED_SEATS / _TYPE | VNIGeneralSvc.dll |
| DIAG_OID_MYKEY_SETTINGS | VNIGeneralSvc.dll |
| DIAG_OID_NAVREPEATERFORMAT | VNISending.dll |
| DIAG_OID_PARKASSIST | VNIGeneralSvc.dll |
| DIAG_OID_PDC_ARCHITECTURE | VNIGeneralSvc.dll |
| DIAG_OID_PHEV | VNIDiagSvc.dll |
| DIAG_OID_REARCLIMATE_AVAILABILITY | VNIClimateSvc.dll |
| DIAG_OID_TCU | VNIDiagSvc.dll |
| DIAG_OID_TRAILER_BACKUP_ASSIST | VNIGeneralSvc.dll |
| DIAG_OID_VEHSPEED_NETWORK | VNIGeneralSvc.dll |
| DIAG_OID_VIDEO_INPUT_STATUS | AuxMediaService.dll |
| DIAG_OID_WA_VERSION | VNIDiagSvc.dll |

Two DISPLAYTYPE writes were also observed directly in a real
SYNC2 unit's log (`UpdateDMOIDs(): Updating OID (DIAG_OID_DISPLAYTYPE)
with 0x0A`, and once with `0x4A`) - real values, but the log line
doesn't print the numeric OID code itself, so it can't be matched to a
specific table row without further tracing.

## Full 159-entry raw whitelist

Every OID `OIDTable.dll` will accept, with its value size in bytes.
Blank name = not yet identified (of the 159, only the 6 above have a
confirmed name). `0x00A0`-family entries (bytes 2-3 = `00 A0`) are the
dominant pattern - the same family as every confirmed entry - and are
the most likely candidates to match the 27 named-but-unconfirmed OIDs
above.

| OID | size (bytes) | name |
|---|---|---|
| 0x000000BE | 1 |  |
| 0x000100BE | 1 |  |
| 0x000200BE | 1 |  |
| 0x0000001E | 1 |  |
| 0x0001001E | 1 |  |
| 0x0002001E | 32 |  |
| 0x000000DC | 1 |  |
| 0x000100DC | 1 |  |
| 0x00000014 | 1 |  |
| 0x00000046 | 1 |  |
| 0x000000C8 | 32 |  |
| 0x000100C8 | 24 |  |
| 0x00000032 | 1 |  |
| 0x000100A0 | 1 | DIAG_OID_STEERING_WHEEL |
| 0x000200A0 | 1 |  |
| 0x000300A0 | 1 | DIAG_OID_RSEM_AVAILABILITY |
| 0x000700A0 | 1 |  |
| 0x000800A0 | 16 |  |
| 0x000900A0 | 1 |  |
| 0x000000D2 | 64 |  |
| 0x000000F0 | 1 |  |
| 0x0000003C | 1 |  |
| 0x000000FA | 1 |  |
| 0x000400A0 | 1 |  |
| 0x000500A0 | 1 |  |
| 0x000A00A0 | 6 |  |
| 0x000D00A0 | 1 |  |
| 0x000E00A0 | 1 |  |
| 0x000F00A0 | 1 |  |
| 0x001000A0 | 1 |  |
| 0x001100A0 | 1 |  |
| 0x001200A0 | 1 |  |
| 0x001400A0 | 1 | DIAG_OID_CLIMATE_TYPE |
| 0x001500A0 | 1 |  |
| 0x001600A0 | 1 |  |
| 0x001700A0 | 1 |  |
| 0x001900A0 | 1 |  |
| 0x001A00A0 | 1 |  |
| 0x001C00A0 | 1 |  |
| 0x001D00A0 | 1 |  |
| 0x001E00A0 | 1 |  |
| 0x001F00A0 | 1 |  |
| 0x002000A0 | 1 |  |
| 0x002100A0 | 1 |  |
| 0x002200A0 | 1 |  |
| 0x002300A0 | 1 |  |
| 0x002400A0 | 1 |  |
| 0x002500A0 | 1 |  |
| 0x002600A0 | 1 |  |
| 0x002700A0 | 1 |  |
| 0x002800A0 | 1 |  |
| 0x002A00A0 | 1 | WERSDest1stLetter |
| 0x002B00A0 | 1 | WERSDest2ndLetter |
| 0x002C00A0 | 1 |  |
| 0x002D00A0 | 1 |  |
| 0x002E00A0 | 1 |  |
| 0x002F00A0 | 1 |  |
| 0x003000A0 | 1 |  |
| 0x003100A0 | 1 |  |
| 0x003200A0 | 1 |  |
| 0x003300A0 | 1 |  |
| 0x000600A0 | 1 |  |
| 0x000200DC | 2 |  |
| 0x000300DC | 1 |  |
| 0x000400C8 | 1 |  |
| 0x00000082 | 1 |  |
| 0x000000E6 | 1 |  |
| 0x000B00A0 | 1 |  |
| 0x003500A0 | 1 |  |
| 0x000000A0 | 1 |  |
| 0x002900A0 | 1 |  |
| 0x003600A0 | 1 |  |
| 0x003400A0 | 1 |  |
| 0x001300A0 | 1 |  |
| 0x003F00A0 | 1 |  |
| 0x004000A0 | 1 |  |
| 0x004100A0 | 1 |  |
| 0x004200A0 | 1 |  |
| 0x0000000A | 1 |  |
| 0x0000008C | 1 |  |
| 0x0001003C | 1 |  |
| 0x0002003C | 1 |  |
| 0x0003003C | 1 |  |
| 0x000100F0 | 1 |  |
| 0x000200F0 | 1 |  |
| 0x0005003C | 1 |  |
| 0x0006003C | 1 |  |
| 0x004300A0 | 1 |  |
| 0x004400A0 | 6 |  |
| 0x0004003C | 1 |  |
| 0x004500A0 | 1 |  |
| 0x004600A0 | 1 |  |
| 0x004700A0 | 1 |  |
| 0x004800A0 | 1 |  |
| 0x00010014 | 1 |  |
| 0x003B00A0 | 1 |  |
| 0x003C00A0 | 1 |  |
| 0x003D00A0 | 1 |  |
| 0x00010032 | 2 |  |
| 0x000C00A0 | 1 |  |
| 0x003700A0 | 1 |  |
| 0x001800A0 | 1 |  |
| 0x003800A0 | 1 |  |
| 0x003900A0 | 1 | DIAG_OID_HW_SWC |
| 0x003A00A0 | 1 |  |
| 0x004900A0 | 8 |  |
| 0x003E00A0 | 2 |  |
| 0x004A00A0 | 1 |  |
| 0x001B00A0 | 1 |  |
| 0x00020032 | 2 |  |
| 0x004B00A0 | 1 |  |
| 0x004C00A0 | 1 |  |
| 0x004D00A0 | 1 |  |
| 0x004E00A0 | 1 |  |
| 0x004F00A0 | 1 |  |
| 0x005000A0 | 1 |  |
| 0x005200A0 | 1 |  |
| 0x005300A0 | 1 |  |
| 0x005400A0 | 1 |  |
| 0x005500A0 | 1 |  |
| 0x005600A0 | 1 |  |
| 0x005700A0 | 1 |  |
| 0x005800A0 | 1 |  |
| 0x005900A0 | 1 |  |
| 0x005A00A0 | 1 |  |
| 0x00CD00AB | 2048 |  |
| 0x005100A0 | 1 |  |
| 0x005B00A0 | 1 |  |
| 0x005C00A0 | 1 |  |
| 0x005D00A0 | 1 |  |
| 0x005E00A0 | 1 |  |
| 0x005F00A0 | 1 |  |
| 0x006000A0 | 1 |  |
| 0x006100A0 | 1 |  |
| 0x006200A0 | 1 |  |
| 0x006300A0 | 1 |  |
| 0x006400A0 | 1 |  |
| 0x006B00A0 | 1 |  |
| 0x006500A0 | 1 |  |
| 0x006600A0 | 1 |  |
| 0x006700A0 | 1 |  |
| 0x006800A0 | 1 |  |
| 0x006A00A0 | 1 |  |
| 0x006C00A0 | 1 |  |
| 0x006D00A0 | 1 |  |
| 0x006E00A0 | 1 |  |
| 0x006F00A0 | 1 |  |
| 0x007000A0 | 1 |  |
| 0x007100A0 | 1 |  |
| 0x007200A0 | 5 |  |
| 0x007300A0 | 1 |  |
| 0x007400A0 | 1 |  |
| 0x007500A0 | 1 |  |
| 0x007600A0 | 1 |  |
| 0x007700A0 | 1 |  |
| 0x007800A0 | 1 |  |
| 0x007900A0 | 1 |  |
| 0x007A00A0 | 1 |  |
| 0x007B00A0 | 4 |  |
