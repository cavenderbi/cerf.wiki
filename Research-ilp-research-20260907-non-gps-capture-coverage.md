> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/non_gps_capture_coverage.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Whole-capture coverage verification

Scope: only `E:/Probes/GpsIlp/RUN_31111056/track.csv`. No newer capture was analyzed.

Independent PowerShell CSV parsing matches the subagent's Python inventory: 54,709 records consist of 263 discovery records and 54,446 complete live records. Discovery and live data each contain 259 distinct case-sensitive names. Four are GPS names; all 255 non-GPS names and all 52,786 non-GPS live records are represented in `non_gps_semantics/ledger.json`. The two ValetPIN/ValetPin spellings are retained separately. See `non_gps_capture_coverage.json` for machine-readable counts and an empty name difference.

Of the 255 non-GPS names, 53 return content other than a fixed 512-byte zero buffer. The other 202 names account for 41,814 live records, each reporting type 3, retlen 512, ok 1 and zero bytes. These are unverified responses, not established 512-byte structures. The available root probe executable and README were modified after the target capture, and the README describes a different discovery/live record format. They cannot establish the exact old probe's return-code/buffer contract.

## Directly observed correlated transitions

The following are capture observations, not complete enum definitions or proof of causality. Tick values belong to the probe sampling rows; different datapoints can be read at different times within a polling pass.

| Row tick | PRNDLSt | RVCActive | RVCLoading | ForegroundView |
| --- | --- | --- | --- | --- |
| 31113138 | 0 | 0 | 0 | Info.SyncApps |
| 31114884 | 1 | 1 | 1 | Info.SyncApps |
| 31117618 | 1 | 1 | 0 | DriverAssist |
| 31125345 | 3 | 0 | 0 | Info.SyncApps |
| 31881365 | 0 | 0 | 0 | Info.SyncApps |

This supports a reverse-camera association for PRNDLSt value 1, but does not by itself establish every gear enum. LockStatus changes from 2 to 1 at row tick 31128514. No physical lock/unlock mapping is assigned from that observation alone.

VehicleSpeedSt returns eight bytes and changes across all 207 samples. Its second word changes too, so 207 distinct byte strings must not be described as 207 different speeds. SYNC.PowerMode returns a stable 40-byte value across its 207 samples. Exact layouts and consumer evidence belong in the subagent's semantic report.

Identity, PIN and key content is omitted from this report and redacted in the inventory.
