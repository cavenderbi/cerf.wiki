> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/consumers.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Consumer semantics — 2026-09-07

Classification: **verified** means directly inspected guest code/data; **assumption** means CERF policy; **unresolved** means the evidence does not establish a meaning. High confidence is local to the hashed extracted artifact, not every SYNC2 firmware. No external source URLs were used: references here are local guest binaries, not public-source substitutes. Bundle identity remains to be tied to an original fixed firmware manifest before shipping new address citations.

## Outside air temperature: freshly re-decompiled

Primary artifact: VNIGeneralSvc.dll (local artifact: `../fresh_extract3/fs/Windows/VNIGeneralSvc.dll`), SHA256 `F769EBE8A04FEFF2948DDECF52F0ADB8007FB2A2B61D6C40828C7C2FCF95043F`. Existing project `../ghidra_vni_proj/vni_proj.gpr`, processed read-only with no analysis. Ghidra executable metadata independently matches this hash/path in outside_temperature_data.txt (local artifact: `outside_temperature_data.txt`). No re-extraction.

| Claim | Classification/confidence | Exact evidence |
|---|---|---|
| Signal is `0x02000205` | Verified/high | Constructor `0xC1595F14`, literal `0xC1596024`; freshly read literal value in data output |
| Filter constructor supplies `{SID,1,0,0,0,0}` | Verified/high for fields; meanings beyond SID unresolved | `0xC1595F14` in decompilation (local artifact: `outside_temperature_decomp.txt`) |
| Cached raw value starts at `0xFF`, timestamp at zero | Verified/high, guest-side default only | Constructor writes words `0xAE` and `0xAF`; this does not prove VMCU power-on output |
| Queue consumer accepts local record status 2, 3, 4 | Verified/high | `0xC1595E34`, record at object+`0x110`; reads status+4, value+8, high word+`0xC` |
| Valid raw range ends before `0xFE`; invalid publishes C=100, F=255 | Verified/high | `0xC1595D40` |
| Celsius is signed integer `(raw-80)/2`, truncating toward zero | Verified/high | `0xC1595D40`; raw is cast to short before subtraction/division. This is offset encoding, not a signed wire byte |
| Fahrenheit comes from signed 16-bit lookup table, not conversion of already-truncated Celsius | Verified/high | Table pointer literal `0xC1595E28` -> `0xC15AA340`; fresh table reads |
| Converter publishes message `0x4A46`, four bytes containing two shorts | Verified/high | `0xC1595D40` calls `0xC15A8764`, then `0xC15A8750`; names Celsius/Fahrenheit corroborated by prior consumer mapping, not a claim about every downstream UI |
| Unchanged raw value normally does not publish again | Verified/high | Both `0xC1595E34` and `0xC1595D40` check cached value. The outer check also notices nonzero high word, but passes force=0; do not generalize that into forced publication |
| Accepted queue input refreshes timestamp even if raw value is unchanged | Verified/high | `0xC1595E34` stores `Ordinal_535()` before change check |
| Event 2 forces publication of cached value | Verified/high | `0xC1595EAC`, timeout decompilation (local artifact: `temperature_timeout_decomp.txt`), param_3=1 to converter |
| Event `0x3E9` checks elapsed ticks and supplies invalid raw `0xFF` at elapsed >= `0xEA61` (60001) | Verified/high | `0xC1595EAC`; timestamp subtraction explicitly unsigned. Tick source unit and event scheduling still need import/timer trace before calling this an exact wall-time cadence |

Table samples read from the guest this session:

| raw | integer C | table F | table VA |
|---:|---:|---:|---|
| 0 | -40 | -40 | `0xC15AA340` |
| 1 | -39 | -39 | `0xC15AA342` |
| 79 | 0 | 31 | `0xC15AA3DE` |
| 80 | 0 | 32 | `0xC15AA3E0` |
| 81 | 0 | 33 | `0xC15AA3E2` |
| 120 | 20 | 68 | `0xC15AA430` |
| 143 | 31 | 89 | `0xC15AA45E` |
| 253 | 86 | 188 | `0xC15AA53A` |

The raw 79/80/81 samples demonstrate why a generic C-to-F formula on the integer Celsius publication loses information. The temperature source itself remains unresolved: no temperature value was injected.

## Climate: prior decompilation re-inspected, not all names freshly resolved

Primary artifact `../verify_r5/FEClimate.dll` matches `../fresh_extract3/fs/Windows/FEClimate.dll` SHA256 `96B2D536ECEA951010353020FEBB2CB83B823F49CC481EFDF40FA9526E836C3D`. VNIClimateSvc SHA256 `54D11C7E31D4A16E09849DB8A52D1711D2BB0FA5CFBFB20E9A6D7B059CC7B82D`. Existing separate projects: `../verify_r5/proj/v5clim.gpr`, `v5vni.gpr`.

- **Verified/high:** `FEClimate 0x40EB7C28` handles message `0x3F8` before platform dispatch. Nonzero low byte updates state+6, sets override flag, records `Ordinal_535`, formats and publishes through `0x40EBABCC` and `0x40EBBF88`. Zero does not arm that override.
- **Verified/high:** subsequent `0x3EB`/`0x3ED` messages are suppressed while elapsed unsigned ticks are `<0x96` (150); flag clears after the interval. `0x3F7` similarly arms the blower override. Evidence prior function bodies (local artifact: `../verify_r5/feclimate.txt`), not a newly measured physical timing claim.
- **Prior mapping/medium pending literal reread:** `VNIClimate 0xC15366B0` maps `0x020001BD`/`0x020001BE` to `0x3EC`/`0x3ED` through literal slots `0xC1536EA0`/`0xC1536E9C`. Override slots `0xC1537E84`/`0xC1537E80` map to `0x3F7`/`0x3F8`. Prior [semantic notes](Research-sync2-signal-semantics) identify the corresponding front temperature labels; those names are not yet independent proof of vehicle defaults.
- **Verified/high:** `0x40EBABCC` has range-dependent formatting, half-unit arithmetic, and alternate paths controlled by platform/display flags. It must not be replaced conceptually with a universal raw temperature scale. Exact format strings and floating helper targets remain unresolved in this pass.
- **Inference/high:** periodically reasserting a nonzero override can keep ordinary setpoint updates suppressed. This makes cyclic republishing semantically consequential; UI appearance cannot validate it.

## Next bounded consumer experiments

1. Resolve Ordinal_535 and event `0x3E9` scheduling from this exact image; then exercise timeout boundary 60000/60001 ticks with a host-only harness, no committed tests.
2. Read climate literal pools and formatter strings/helpers to promote labels, units, special values, and platform conditions individually into verified rows.
3. Trace both 64-bit field consumers before assigning encoding or defaults.
4. Read queue locking and dispatch scheduling to distinguish same-indication delivery from guaranteed same-drain atomicity.
5. Only after semantics are established, test controlled value transitions and save/restore at partial frame, queued indication, and timeout boundaries. Existing NAND/SEC/SD images must remain read-only/preserved; no boot or USB probe was performed here.
