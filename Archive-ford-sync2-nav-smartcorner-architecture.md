> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_review_20260904/snapshots/main/files/docs/sync2/ford_sync2_nav_smartcorner_architecture.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Ford SYNC2 Nav-vs-Info SmartCorner Selection - Architecture & Evidence Map

> **Current evidence, 2026-09-04:** The official Global Navigation App CAB's
> setup DLL explicitly registers native `NavPlugin.dll = DWORD 1` in Desktop's
> `FlashExtensions` list and writes `Provisioning\\NavInstalled = DWORD 1`
> after its compatibility, payload-integrity, and file-copy checks. See the
> final 2026-09-04 section for exact artifacts and verification. Earlier
> claims that this registry writer is unknown, or that a separate native host
> must exist because the extracted registry omits NavPlugin, are superseded.
> The extracted `.rgu` is not a verified post-install mutable registry.
> The authorized official installer experiment has now succeeded. A fresh boot
> naturally hosts native NavPlugin and passes map-data, version, and card-security
> checks. See the latest runtime section. No manual registry changes were made.

Traces exactly what decides whether the GNS home screen's top-right corner
loads `NavSmartCorner.swf` (Nav-equipped) or `InfoSmartCorner.swf`
(non-Nav), and why a freshly-provisioned CERF NAND always resolves to the
non-Nav path. Every node below cites where it was verified. Nodes marked
**UNKNOWN** are open questions, not assumptions.

## Decision chain

```mermaid
flowchart TD
    A["Home.swf: Home.LoadSmartCorners()"] --> B{"LoadSyncAppsFromRegistry\n('SmartCorners' | 'SmartCornersNoNav', ...)\nsucceeds?"}
    B -- "yes: registry-driven\nConsoleObjects profile" --> Z1["Corner set from\nHKLM ConsoleObjects tree\n(profile name only, contents UNKNOWN)"]
    B -- "no: fallback" --> C{"SyncConst.IsNavInstalled"}
    C -- true --> D1["LoadApp('NavSmartCorner', 'Nav', APPTYPE_TOPRIGHT)"]
    C -- false --> D2["LoadApp('InfoSmartCorner', 'Info', APPTYPE_TOPRIGHT)"]

    E["AppConsole.swf: ACChildApps ctor"] -->|"SyncConst.IsNavInstalled =\nSyncUtil.IsNavSystemInstalled()"| C

    F["SyncUtil.IsNavSystemInstalled()"] --> G{"SyncConst.UseNavOverride"}
    G -- true --> H1["return true\n(hardcoded escape hatch)"]
    G -- false --> I{"Plugins.DataManager\ndefined?"}
    I -- no --> H2["return false"]
    I -- yes --> J["AND of three DataManager\nnamespace.key reads"]
    F -.->|assigns result to| C

    J --> K1["InboundDiag.NavAppEnabled\n(default 1 if missing)"]
    J --> K2["ApplicationSettings.NavUnlocked\n(default 0 if missing)"]
    J --> K3["Provisioning.NavInstalled\n(default 0 if missing)"]

    K1 --> L1["SyncUtil.GetDMNumber(id, default)"]
    K2 --> L1
    K3 --> L1
    L1 --> M["Plugins.DataManager.getValue(id)\n(native Flash-extension call)"]
    M --> N["DataManager.dll:\nDPGetValueDWORD (0x40aeb020)"]
    N --> O["FUN_40aeeff4 (0x40aeeff4)\nsplits 'namespace.key' on '.'"]
    O --> P["FUN_40aeecec (0x40aeecec)\ncase-insensitive namespace map\nlookup, lazy-create-on-miss"]
    P --> Q["namespace handler object\nvtable+8 GetValue call"]
    Q --> R["??? backing store ???\n(UNKNOWN - likely SQLite per\nboot-log 'soft heap limit' lines,\nbut schema never located)"]

    K1 -.->|fed by| S["VMCU inbound OID 0x003500A0\n= NAV_APP_ENABLED"]
    S --> T1["CERF: ford_sync2_vmcu_oid_table.cpp\nAppendGroundedOidValue(0x003500A0) -> 1\n(confirmed firing, grounded=1)"]
    S --> T2["Real hardware: VCA_DPGetValueDWORD:\nInboundDiag.NavAppEnabled=1\n(fires repeatedly, always 1)"]

    K2 -.->|fed by ???| U2["UNKNOWN source\n(no OID, no registry, no SWF\nwriter found anywhere)"]
    K3 -.->|fed by ???| U3["UNKNOWN source\n(no OID, no registry, no SWF\nwriter found anywhere)"]

    style U2 fill:#552222,color:#fff
    style U3 fill:#552222,color:#fff
    style R fill:#552222,color:#fff
    style Z1 fill:#553322,color:#fff
```

## Node-by-node citations

### Guest ActionScript (AS2), decompiled with FFDec (JPEXS `ffdec-cli`) from

### `E:\8inchSkins\Ford\Sync\Apps\{Home,AppConsole}\{Home,AppConsole}.swf`

| Node | Claim | Source |
| --- | --- | --- |
| A, B, C, D1, D2 | `LoadSmartCorners()` tries a registry-driven profile load first; on failure, falls back to `SyncConst.IsNavInstalled` ternary picking `NavSmartCorner`/`Nav` vs `InfoSmartCorner`/`Info` | `Home.swf` → `__Packages/Home.as:262-303` |
| E | `ACChildApps` constructor sets `SyncConst.IsNavInstalled = SyncUtil.IsNavSystemInstalled()` unconditionally at construction | `AppConsole.swf` → `__Packages/ACChildApps.as:28` |
| F, G, H1 | `UseNavOverride` escape hatch, forces `true` when set | `AppConsole.swf` → `__Packages/SyncUtil.as:823-827` |
| F, I, H2 | If `Plugins.DataManager` is undefined, returns `false` directly | `AppConsole.swf` → `__Packages/SyncUtil.as:835-838` |
| J, K1, K2, K3 | The three-value AND, with exact default-if-missing values | `AppConsole.swf` → `__Packages/SyncUtil.as:828-834` |
| L1, M | `GetDMNumber` calls `Plugins.DataManager.getValue(id)`, returns caller-supplied default only if the native call reports not-OK | `AppConsole.swf` → `__Packages/SyncUtil.as:492-511` |
| `SyncConst.UseNavOverride = false` (compile-time default) | Declared, never assigned `true` anywhere in either `Home.swf` or `AppConsole.swf` | grep across both files' decompiled output - zero assignment sites found |

### Native code, decompiled with Ghidra 12.1.2 headless (`analyzeHeadless`

### ARM:LE:32:v8:windows) from

### `references/extracted-roms/sync_2/nand_flat/fs/Windows/DataManager.dll`

| Node | Claim | Source |
| --- | --- | --- |
| N | `DPGetValueDWORD` is a thin exported wrapper over the shared dispatcher | `DataManager.dll` @ `0x40aeb020`, decompiled |
| O | `FUN_40aeeff4` splits the dotted key on a separator via `wcsstr`, then resolves a namespace handler | `DataManager.dll` @ `0x40aeeff4`, decompiled |
| P | `FUN_40aeecec` is a generic case-insensitive namespace-name map lookup with lazy-create-on-miss (`FUN_40af1b2c`/`FUN_40aeebc8`) - **no namespace names are hardcoded in this DLL** | `DataManager.dll` @ `0x40aeecec`, decompiled; corroborated by zero string-literal hits for `InboundDiag`/`ApplicationSettings`/`Provisioning` anywhere in the DLL's data segment |
| Q | Dispatch continues via a virtual call at vtable offset `+8` on the resolved namespace handler object | `DataManager.dll` @ `0x40aeeff4:39`, decompiled (`(**(code**)(*piVar4+8))(...)`) |
| R | **UNKNOWN.** Backing store for the namespace handler's actual value storage was not located. Circumstantial evidence only: repeated `DataManager: Setting SQLite soft heap limit to 4194304 bytes` lines appear in every CERF boot log at this stage, suggesting SQLite, but no schema/file was found (see Real-hardware section) | Inference only - not confirmed |
| `DARegSetValue` @ `0x40aeaf60` goes through real `RegCreateKeyExW`/`RegSetValueExW` | Confirmed, but this is a **separate function** from the `DP*` family used by `IsNavSystemInstalled()` - not the same storage path | `DataManager.dll` @ `0x40aeaf60`, decompiled |

### VMCU OID mechanism (confirmed working, on `cerf-sdcard-mount-5e34f9`

### only - not present on `sync2-wireless`/`main`/`sync2-audio-entertainment`)

| Node | Claim | Source |
| --- | --- | --- |
| T1 | `AppendGroundedOidValue(0x003500A0)` returns `1` (grounded) | `cerf/boards/ford_sync2/ford_sync2_vmcu_oid_table.cpp` (uncommitted, this worktree only); live-fired confirmed via `[TRACE-OID] GetAllOids oid=0x003500A0 grounded=1` in `tmp/fresh_7ad949af_200s.log:10241` (fresh-NAND boot, 2026-08-26) |
| T2 | Real hardware reads the same value repeatedly via a *different* native path (`VCA_DPGetValueDWORD`, not the AS2 `SyncUtil.GetDMNumber` path directly), always `1`, correlated with SD-card insert/remove events (`EXTERNAL EVENT RECEIVED - inEvent ID: 40033` → `NavUtil EVM_CMD_NAV_SD_ENABLED sent`) | `E:\MsgLog2.txt` lines 867, 874, 907, 948, 1008, 1591, 5855, 8771, 9712, 12917, 13639, 15749, 17547, 25462 (representative sample; recurs throughout both `MsgLog1.txt` and `MsgLog2.txt`) |

### Real-hardware evidence exhaustively searched for U2/U3 (both negative)

Searched for literal `NavUnlocked` / `NavInstalled` / `Provisioning.` (ASCII
and UTF-16LE where applicable) in:

- `E:\MsgLog1.txt`, `E:\MsgLog2.txt` - full text grep, zero hits
- `E:\Celogs\DeskDump 201.log`, `E:\Celogs\DeskDump 301.log` - zero hits
- `E:\sync2_backup_log.txt`, `E:\cerf_sync2diag.txt` - zero hits
- Every `.rgu` registry dump reachable from the ROM extraction
  (`boot.rgu`, `d2015b29-1a0d-4d0a-ab28-86174133942f.rgu`, both `nand_flat`
  and `nand_flat_ac` variants) - zero hits
- All 313 `.db` files found under `E:\` (`find /e -iname "*.db"`) - zero
  hits via `grep -rl` across all of them
- `E:\sync2_backup\Windows\Provisioning.dll` - zero hits, checked both as
  raw ASCII (`grep -a`) and as UTF-16LE (Python byte-string search)
- Whole-drive grep (`grep -rla` over all of `E:\`) - the only hits for
  these two strings anywhere on the drive are inside the compiled `.swf`
  files already covered above (i.e., the AS2 source itself); no other file
  on the entire captured real-hardware image references them

**Conclusion for U2/U3: genuinely unknown from all available evidence.**
Whatever writes `ApplicationSettings.NavUnlocked` and
`Provisioning.NavInstalled` to `1` on a real, working vehicle leaves no
trace in any log, registry dump, or database file captured from that
vehicle. The leading hypothesis - an external dealer/factory diagnostic
tool (e.g. Ford IDS) writing these during one-time vehicle build/service,
outside any logging this capture covers - is **unverified speculation**,
not a cited finding.

### CERF fresh-boot behavior (this investigation, this session)

| Claim | Source |
| --- | --- |
| A genuinely fresh (`Imx51NandStore: synthesizing`, not `using existing`) NAND boot shows "Information" on **every** branch/commit tested: `118a8735` (main tip), `sync2-wireless` tip, `sync2-audio-entertainment` tip, `c21d9aea` (the `sync2-wireless`+`sync2-esdhc2-sd-protocol` merge that originally appeared to fix it), and `cerf-sdcard-mount-5e34f9` tip (`7ad949af`) | `tmp/fresh_118a8735_200s.log`, `tmp/fresh_syncwireless_200s.log`, `tmp/fresh_audioent_200s.log` (worktree `sync2-audio-entertainment`), `tmp/fresh_c21d9aea_200s.log`, `tmp/fresh_7ad949af_200s.log` (worktree `cerf-sdcard-mount-5e34f9`) - all 2026-08-26, all confirmed via `Imx51NandStore: synthesizing` in the boot log plus a `live_state.png` screenshot showing "Information" |
| Every prior "Insert Nav SD Card" observation in this investigation (including the original one that motivated it) was reading a `nand.img` last regenerated 2026-08-16, reused unmodified across every subsequent test regardless of git commit - a stale-state confound, not a real per-commit result | Subagent log-comparison report (this session): `nand.img` `CreationTime = 2026-08-16 15:32:07`, and grep across all of `tmp/*.log` for `Imx51NandStore: creating`/fresh-format markers returned zero hits prior to this session's fresh-NAND re-tests |
| `fc7f3f30` ("arm: decode 32-bit Thumb multiply and multiply accumulate") - the commit an earlier bisect (against the stale-NAND-contaminated baseline) identified as "the fix" - is **not causal**; it's a JIT correctness fix unrelated to Nav/Info, and the bisect that pointed to it was invalidated by the same stale-NAND confound | Same subagent report; also directly reproduced: `sync2-wireless` alone (which contains `fc7f3f30`) still shows "Information" on fresh NAND (`tmp/fresh_syncwireless_200s.log`) |

## Where this leaves the fix

`IsNavInstalled` requires `InboundDiag.NavAppEnabled == 1 && ApplicationSettings.NavUnlocked == 1 && Provisioning.NavInstalled == 1`.
CERF's VMCU OID table already supplies the first value correctly (on the
one worktree that has it). Nothing in CERF, in any SWF, or in any
available real-hardware artifact ever sets the other two. Two fix
directions were identified, neither implemented yet:

1. **New `TraceManager` capability**: a writable-register hook variant
   (none exists today - `TraceContext::regs` is `const uint32_t*`, and no
   code anywhere in `cerf/` writes back to guest registers from a hook)
   to intercept `DataManager.dll`'s `FUN_40aeeff4` and force these two
   specific `namespace.key` reads to `1`, bypassing the unknown backing
   store (node R) entirely. This is new core infrastructure, not a
   board-local change - unimplemented, unreviewed.
2. **Guest-content patch**: modify the compiled `AppConsole.swf` itself
   (e.g. via FFDec) to hardcode `SyncConst.IsNavInstalled = true` or flip
   `UseNavOverride`, bypassing the native call chain entirely. Not
   implemented; raises its own question of whether CERF should ship a
   patched copy of Ford's original SWF content at all.

Neither path has been decided or built. This document stops at the fork.

## 2026-08-29: SD recognition and Nav lifecycle investigation ledger

This section records the later `sync_2_pro` investigation so the result is not
lost to task-context compaction.  The runtime diagnostic code mentioned below is
temporary and uncommitted in
`tmp/sync2_pr_stack/cerf/tracing/sync_2/nkdbg/nav_map_validation_probe.cpp`.
It is observational only: no guest return values, registry/DP values, device
database rows, loader slots, or USB descriptors were changed.

### Validated SD/media chain

- The copied A4 card mounts and is read.  Its genuine CID is exposed through the
  modeled Media Hub reader path; this is not a raw generic USB-MSC CID claim.
  The coherent topology is the SMSC `0424:2640` hub plus `0424:4040` BOT reader,
  with the reader's vendor CDB used for raw-CID access.
- `AutoUSBDisk6` deliberately supplies disk metadata with `0x40000400`; the
  `0x400` bit is `DONOTINDEX`, observed by MediaCore after `IOCTL 0x00071800`.
  This is SYNC policy, not uninitialized CERF state and **must not be cleared**.
- SD insert/remove follows `AutoUSBDisk6 -> NotifyUi(9/8)` (for example,
  `USBDISK6: SDcard inserted, send NOTIFY_UI_SDCARD_INSERTED`, then
  AuxMedia `EVM_NOTIFY_UI_SDCARD_INSERTED` at `0x4048B09C`).  It is not a
  missing generic MediaCore queue bridge.
- `AppConsole::IsSDCardConnected` is a database consumer: it queries
  `\\device.sqlite`, table `T_Device`, for a connected active device.  CERF’s
  observed source 2 is currently LineIn/type 4 and does not create the
  navigation `T_Device` row; that remains the real SD-recognition boundary.
- Desktop `Nav.*` notifications, including repeated `Nav.NAVERROR`, are UI
  notification-catalogue activity, not proof of a NavPlugin map-validation
  failure and not the producer of the missing `T_Device` row.

### Retired lifecycle and loader hypotheses

- `Desktop` accepts `Plugins.NavPlugin.GetInstance` through its shared
  FlashLite factory.  The first factory return is `r0=0` for Nav **and** for
  GPS, Climate, and E911; zero is therefore not a Nav-specific failure gate.
  The relevant live path is manager `0x00B480B4`, dispatch `0x40F1A5A4`,
  factory `0x40FC2100`; the Nav request string is at `0x0001E2F8`.
- The post-Nav `EVMSubscribe` return site `0x40E2DA00` is real but anonymous.
  Its resolved instruction window begins
  `E5943010,E3A05000,E3530000,DA000009,E594300C,E5940004,E7931105,EB000CAC`.
  Exact static signature searches did not attribute it to `NavPlugin.dll` or
  another extracted Windows image.  Do not call it a rebased NavPlugin address.
- The coredll per-export approach is retired for this boot.  A live
  `GetProcAddressW` mapping was validated at `0x4005B62C`, but the inferred
  common relocation delta does not apply to `GetModuleInformation`: candidate
  `0x40049C34` has different live instructions.  No guest calls or guessed
  coredll hooks are permitted on the basis of that delta.

### Final loader-identification boundary (validated)

The bounded boot log
`tmp/sync2_pr_stack/nav_va_pa_owner_28s.log` reaches Nav startup and records:

```text
Desktop NavPlugin manager dispatch returned r0=00000000 request=0016DA94
post-Nav EVM return-site pc=40E2DA00 ...
runtime translation pc=40E2DA00 mapped=1 pa=97B19A00
ROM TOC ownership pc=40E2DA00 unavailable (no RomParserService)
```

`0x97B19A00` lies in the Ford i.MX51 CSD0 DDR backing range (`0x90000000` +
256 MiB), so the anonymous site is RAM-backed rather than an identifiable XIP
ROM range.  The SYNC 2 device does not register CERF’s `RomParserService`, and
static `nk.exe` analysis (base `0x80100000`) exposed no named loader/module-list
symbols or strings.  With no naturally executing CE module-enumeration consumer
and no safe module-list record anchor, this loader-identification route is now
**blocked**.  The recommended next boundary is the actual producer which turns
the SD-specific AuxMedia notification into the navigation device/database
registration, rather than further guessed loader/module hooks.

### 2026-08-29: SD NotifyUi receiver closure

The SD event branch itself is now closed as a missing-registration hypothesis.
Runtime observations from the temporary probe show the correct `0x1443f`
NotifyUi event reaches `AuxMediaService.dll` `FUN_4048b09c`, whose receiver is
`0x00240040`, vtable `0x403efff8`, and virtual `+0x50` target `0x4049c600`.
The event payload kind is `4`; its state word is `0` on removal and `1` on
insertion.

- Removal returns immediately to `0x4048b0e0` with `r0=0`.
- Insertion enters the same receiver, runs naturally for about 6.6 seconds,
  and returns to `0x4048b0e0` with `r0=2`.
- Neither path reaches the existing `T_Device` insert/update observations
  (`0x404c12f4` / `0x404c1a40`) or a new source-registration call.

Static decompilation gives the reason: `FUN_4049c600` is a state/fan-out
receiver.  Its insertion fan-out may call `FUN_4049c120`, which invokes
`MediaIndexSource(source, 1)` only for source types `0`, `1`, or `2`; type `4`
takes `FUN_4049bfc8` instead.  The initial claim that `r2=4` at `0x404a0648`
was the source type has been retired: that register is not the tested type at
that branch.  Subsequent tracing established that source ID `2` has
`source+0x4e8=4`, copied by MediaCore to output `+0x568` and then to AuxMedia's
record word zero; its actual setter remains under investigation.  Therefore
the SD event is not being dropped; the upstream source-class/provider
construction is what prevents the navigation device path from existing.
Relevant logs:
`tmp/sync2_pr_stack/nav_aux_receiver_resolved_28s.log` and
`tmp/sync2_pr_stack/nav_aux_receiver_return_48s.log`.

### 2026-08-29: source type 4 producer closed

The source-ID-2 type producer is now proven by static and runtime evidence.
The relevant field is `source + 0x4e8`, not `source + 0x508` and not a register
at `0x404a0648`.

`FUN_42009dac` runs the CnC deferred-initialization path.  It calls
`FUN_4200f4bc`, whose owner virtual `+8` invokes `FUN_4207eb04` to allocate
and attach source 2.  That chain is:

`4200f4bc -> 4207eb04 -> 4207eb5c -> 420277b8`.

The attachment writes `source + 0x4b8` to the backend/owner, but does not set
the type.  After `MBInitSrc` returns, `FUN_42009dac` performs the direct ARM
store at `0x42009ec8`: `str r1,[r5,#0x4e8]`.  On the current fixture the
one-run probe records `r5=0x002e0004`, `r1=4`, and prior value `0`, proving
the transition to type 4.  `r1` was derived from the CnC descriptor at
`descriptor + 0x210`; the observed descriptor is `0x0022a9a4`.

Subsequently `MediaGetSourceInfo` copies this field to output `+0x568`, and
`AuxMediaService` copies it to its record word zero.  Its separate backend
class is output `+0x150 = 3`.  Thus the type-4 source is intentionally a CnC
descriptor classification.  Retired hypotheses include a missing SD NotifyUi
event, a `NavPlugin` loader/factory failure as the immediate source type cause,
`source+0x508`, the `0x404a0648 r2` label, the generic provider fan-out, and
the backend `+0x68` callback.

Final proof log: `tmp/sync2_pr_stack/nav_source_type_setter_28s.log`, around
`t+11.430755s`.  All probes remain temporary and behavior-neutral.

### 2026-08-29: CnC LineIn descriptor initialization

The source-2 CnC record at `0x0022a9a4` is not a C++ object/vtable.  Its
embedded UTF-16 name is `LineIn`; word zero is the record handle/type
`0x00002000`, word four begins the name (`0x0069004c`, `Li`), and its
classification field `+0x210` is `4`.  This was captured at
`t+12.634597s` in `tmp/sync2_pr_stack/nav_descriptor_name_28s.log`.

The producer is the MediaCore initialization routine `FUN_4200bc7c`.  It
allocates the live descriptor-class table at `manager+0x48` and explicitly
assigns the class value at `+0x210`.  A runtime snapshot after its return
shows the table at `0x0022cac0`:

| index | descriptor | `+0x210` |
| --- | --- | --- |
| 0 | `0x0022cae0` | 0 |
| 1 | `0x0022cd80` | 1 |
| 2 | `0x0022d200` | 2 |
| 3 | `0x0022d760` | 3 |
| 4 | `0x0022d500` | 4 |
| 5 | `0x0022d9c0` | 5 |

The type-4 class is constructed by `FUN_420308f0`; static string xref also
ties the initialization flow to `LineIn`.  This is the requested non-LineIn
comparison: LineIn occupies a fixed, explicitly initialized class slot rather
than inheriting an SD insert/remove event value.  The remaining bounded step
is the manager registration callback that materializes named `0x2000` CnC
records from these class descriptors.  Table proof log:
`tmp/sync2_pr_stack/nav_cnc_table_20s.log`, around `t+12.238774s`.

The materialization callback is manager virtual `+0x44` → `FUN_4200bc44`;
it calls `FUN_420072ac` to normalize the template and `FUN_4200af7c` to
register it.  Live evidence shows `LineIn` has `handle=0x2000` and
`record+0x210=4`, followed immediately by `MPCore: Saving msg for device
LineIn on 4`.  Its provider pointer is `0x0022d760`, whose own `+0x210=3`.
Thus type 4 is authored by the LineIn record template, not inherited from the
provider.  Proof: `tmp/sync2_pr_stack/nav_cnc_materialize_16s.log`, around
`t+12.205215s`.

The work that creates source 2 carries the same preselected `LineIn` template
and a separate embedded UTF-16 `LineIn` key at work `+0x0c`; it is not an SD
port/config object.  The complete producer chain is:

`4200bc7c -> 4200bc44 -> 420072ac -> 4200af7c -> 4200aa44 -> 4200a644 -> 42009dac`.

`FUN_4200aa44` only copies its already-selected record name into a queue slot
and schedules the worker callback; it does no SD, port, or descriptor lookup.
The record is supplied by the initialization/registration path above.  Thus
the current fixture's source 2 is a fixed MediaCore startup `LineIn`
definition, upstream of all SD events.  Its work/key proof is
`tmp/sync2_pr_stack/nav_linein_work_state_15s.log`, around `t+12.738470s`.

`FUN_4200b548` is the separate configuration-facing definition API: its
caller supplies a UTF-16 name and a class selector (`0..4`), which it maps to
the `manager+0x48` class table before normalizing and enqueuing the CnC
record.  A temporary entry probe had **zero hits** in a 16-second baseline
boot, so the observed LineIn source is not supplied through this dynamic API;
the only observed source definition remains the static `FUN_4200bc7c`
LineIn template.  This moves the remaining investigation to callers of
`FUN_4200b548` and their absent external configuration/event.  Proof:
`tmp/sync2_pr_stack/nav_configured_source_16s.log`.

The sole static MediaCore wrapper for this API is the exported
`MediaHookIndexFolder` (`0x41fd6608`): it forwards its name/class and caller
arguments to `FUN_41fdafcc`, which gates on a non-null name and the initialized
registration manager before calling `FUN_4200b548`.  The existing
`AuxMediaService.dll` import set contains no named `MediaHookIndexFolder`
consumer.  This confirms that the missing dynamic removable-media/navigation
definition requires another external caller/event (possibly ordinal-imported),
not the already-proven SD NotifyUi/AuxMedia path.

A read-only named-import scan was negative for the available `Desktop.exe`,
`NavPlugin.dll`, `AuxMediaService.dll`, and `Media.dll` analysis projects.
This is deliberately only a bounded negative result: a remaining consumer may
use an ordinal/indirect import or reside in an unavailable component project.

The separate `flashlite.dll` analysis project was also negative for named
`MediaHookIndexFolder`, `MediaHook*`, and folder-related imports.  Broad
named-import scanning is now closed.  The MediaCore export ordinal has not
been grounded from an authoritative PE-export artifact, so arbitrary ordinal
imports must not be treated as consumers.  The remaining investigation
boundary is authoritative export-ordinal metadata or a real external
configuration-producer artifact; that producer may be absent from this
fixture.  No behavior change is justified by this result.

### 2026-08-29: storage-message comparison correction

The suggested real-versus-CERF divergence at `WM_STORAGE_AVAILABLE` /
`WM_STORAGE_INSERTED` is not present in the current fixture.  CERF logs the
same post-`MBInitSrc` sequence as the real capture: source match type `1`,
`StartScanning`, storage available and inserted with flags `0x6`, source `2`,
port `4`, metadata-provider construction, and AuxMedia handling of both
messages.  CERF evidence is
`tmp/sync2_pr_stack/nav_linein_work_state_15s.log:3681-3723`; the comparison
real capture is `cerf.log:1354-1367`.  Do not add a storage-message producer
bridge.  The next valid difference is downstream of this shared sequence,
where real navigation reaches `Nav::HandleSDCard` and map validation while
CERF has not yet shown that lifecycle.

A subsequent 40-second CERF capture also matches the **UI** navigation
lifecycle: it emits `Nav.PLUGININITIALIZED`, `Nav.SDCARDINSERT`, and initializes
`NavConsoleObject.swf` (`nav_post_storage_70s.log` at `t+27.456-27.462s`),
mirroring the real capture at `t+35.277-35.286s`.  It still has no observed
native `NavPlugin::HandleSDCard`, `MapDataExists`, `MapDataVersionOK`, or
`CheckSDCardSecurity` execution.  Therefore Nav notification publication is
not the gap; the grounded remaining boundary is native NavPlugin consumer
registration/initialization after the shared UI event.  The long capture also
shows its Nav factory request returns zero while `StartPlugins` logs success,
which remains the relevant lifecycle discrepancy.

Because native navigation work can be delayed for about five minutes, the
330-second comparable run is the authoritative negative check rather than the
earlier 16--70 second captures.  It reached its configured timeout normally
with the full early SD/AuxMedia/UI Nav sequence (including repeated
`Nav.SDCARDINSERT`) but zero observed native `NavPlugin::HandleSDCard`,
`MapDataExists`, `MapDataVersionOK`, or `CheckSDCardSecurity` execution.
The only map probe was the known unmapped preferred-VA diagnostic.  Evidence:
`tmp/sync2_pr_stack/nav_native_330s.log`, ending at `t+330.001s`.  This
confirms the remaining gap is native NavPlugin instance/handler registration,
not storage events, DONOTINDEX policy, or UI notification publication.

### 2026-08-29: timing and DONOTINDEX interpretation correction

Short CERF runs (roughly 16--70 seconds) must not be used as negative
evidence for the late native navigation sequence. The comparable real-device
progression can take about 300 seconds to reach the relevant NavPlugin work;
the storage/AuxMedia path, `DONOTINDEX` behavior, and UI Nav notifications
were already verified and should not be reopened as hypotheses.

`DONOTINDEX` is expected media-indexing policy (the card is not treated as a
music source) and is also present on navigation-card boots. It is not a
navigation failure and must not be cleared or bridged. The next comparison
requires sufficiently long, phase-aligned real and CERF runs, focused on the
late native NavPlugin consumer/handler sequence.

The timing question is now closed by a comparable 330-second CERF run:
`tmp/sync2_pr_stack/nav_native_330s.log` reaches the normal timeout at
`t+330.001s`, contains the expected early SD/AuxMedia/UI sequence, and still
has zero native `NavPlugin` calls to `HandleSDCard`, `MapDataExists`,
`MapDataVersionOK`, or `CheckSDCardSecurity`. The only map probe is the
previously known unmapped preferred-VA diagnostic. Therefore the missing
native NavPlugin consumer/handler registration is confirmed independently of
run length; storage, AuxMedia, UI notifications, and `DONOTINDEX` are not the
remaining boundary.

### 2026-08-29: native NavPlugin registration contract (static)

The native `NavPlugin.dll` project now identifies the actual EVM registration
helper without relying on the UI-side `Nav.*` notifications. The only direct
`EVMSubscribe` import call is `0x424a0218`, in `FUN_424a01cc`
(`0x424a01cc`). It consumes a registration object whose subscriber is
`object+0x4`, whose EVM-event array is `object+0xc`, and whose event count is
`object+0x10`. A missing subscriber, or both event-array pointers being null,
returns failure before any `EVMSubscribe` call. Its sole immediate caller,
`FUN_424a03e4` (`0x424a03e4`), first validates/prepares that object and
logs/returns failure when this registration helper fails. This is the narrow
native handler-registration prerequisite to compare with a real unit; it is
not an SD, USB, media-source, or UI-event bridge.

`InitPlugin` is exported at `0x4244794c`. Its static prologue queries a DWORD
through `DPGetValueDWORD` (`FUN_4246e570`) before one optional setup path,
then creates/queues its native setup object through `FUN_424462f4`,
`FUN_424a2854`, and `FUN_424a2b54`. It does **not** directly call
`EVMSubscribe` in the recovered static body. The next safe runtime probe must
therefore identify the live mapping/instance and observe the
`FUN_424a03e4 -> FUN_424a01cc -> EVMSubscribe` registration-object state,
rather than treating the Desktop/FlashLite factory's zero return as a
Nav-specific failure (GPS, Climate, and E911 have the same observed factory
return). This static result is from the existing temporary Ghidra project; no
emulator behavior has changed.

### 2026-08-29: live registration-image check

A temporary passive runtime probe scanned the mapped shared-code interval
`0x40000000-0x44ffffff` for the exact four-instruction, position-independent
signature at NavPlugin's known EVM-subscription loop
(`RVA 0xA020C`: `ldr r3,[r4,#0xc]`, `ldr r0,[r4,#4]`, indexed event load,
and the same-module `bl EVMSubscribe`). The full scan completed by
`t+0.117899s` and found no match in the 75-second `sync_2_pro` boot:
`tmp/sync2_pr_stack/nav_registration_signature_full_75s.log:101`.

This is grounded negative mapping evidence, not a claim that the static
signature is wrong: Ghidra recovered those instructions directly from the
fixture's `NavPlugin.dll`. The module's native registration helper is not
mapped in CERF's normal shared executable interval at boot, so it cannot be
observed or invoked there. The next evidence boundary is the native
factory/instance mechanism that should map or host this image (potentially in
a nonstandard/private region); no subscription, event, descriptor, or storage
behavior may be forced from this result. The probe remains temporary and its
previous synthetic touch input is disabled.

### 2026-08-29: NavPlugin host contract

The fixture's PE entry point is `RVA 0xA445C` (`0x424a445c`). On
`DLL_PROCESS_ATTACH` (reason `1`), it calls `FUN_424a45dc`, which only
initializes a security-cookie-style global from `Ordinal_2696`; it does not
create `NavPluginInstance`, register EVM handlers, or call `InitPlugin`.
The image exports `InitPlugin` (`RVA 0x4794c`), `TuxHandleMapUpdated`
(`RVA 0x33874`), and `TuxHandleNavStateUpdate` (`RVA 0x33878`). It imports
EVM and DP APIs but no library-loader, allocation, or object-creation API.

Thus the unimplemented/missing lifecycle action is not hidden in DLL attach:
an external native host must map the image and explicitly dispatch its
`InitPlugin` export before any native registration path can exist. This
narrows the next runtime observation to the factory/host's module-map and
export-dispatch boundary. These are static Ghidra facts only; no guest
behavior was modified.

`Desktop.exe` is the confirmed external export-dispatch host. Its
`FUN_00044068` obtains the native-applet registry (`Ordinal_528`), resolves
the literal `InitPlugin` (`Ordinal_1230`), and calls the resolved function
with its two supplied arguments (`bx r3` at `0x000440a4`). A passive 45-second
boot proves this dispatcher runs repeatedly from `t+18.172s` onward
(`nav_init_host_45s.log:11605`); its prior generic entry/return trace does
not yet identify which iteration is NavPlugin. The next temporary probe logs
the resolved target at `0x00044090` and invocation at `0x000440a4`, so the
Nav iteration can be tied to either `InitPlugin`'s live address or a null
lookup. It is built (`cerf.exe OK`) but not yet runtime-captured.

The target trace closes that correlation. The normal Desktop native-applet
`InitPlugin` batch runs from `t+18.319` through about `t+18.877` and resolves
many concrete targets (for example `0x40ed390c`, `0x433699fc`, and
`0x42724024`) with the same arguments `r0=00b356c4`, `r1=00b480b4`.
`tmp/sync2_pr_stack/nav_init_target_45s.log:10942-11293` records the full
batch. The separate `Plugins.NavPlugin.GetInstance` factory request does not
arrive until `t+22.141`, and there is no corresponding `Desktop InitPlugin`
resolution or invocation at that time (`:12594-12604`). Thus the Nav factory
path in this fixture does not host/map the native `NavPlugin.dll` or dispatch
its `InitPlugin` export. This explains both the absent live Nav image and the
absence of native EVM registration without attributing it to SD/UI behavior.

### 2026-08-29: host-registry/configuration comparison

The available real-device fixture contains `\\Windows\\NavPlugin.dll` (750,080
bytes; `attributes.ini` records it as `0x00002041`) alongside `Desktop.exe`
and `flashlite.dll`, so the native DLL is not absent from the supplied image.
Its textual registry has a navigation-specific early-load preference at
`HKLM\\SOFTWARE\\Ford\\DataManager\\gns\\Nav\\NavLoadPreInfotainment = 1`.
It does **not** contain a named `NavPlugin` entry under
`HKLM\\Software\\Syncp\\Plugins` (the only such entry is `DOVPlugin`), nor a
`NavPlugin.dll` entry in `HKLM\\SOFTWARE\\Ford\\Sync\\FlashExtensions`.
Those two lists therefore cannot, by themselves, explain the native applet
selection.

Static recovery sharpens that distinction. Desktop's dispatcher imports
`Ordinal_528`, `Ordinal_1230`, and `Ordinal_529` from `COREDLL.DLL`, not from
Flash Lite: `Ordinal_528` returns the handle subsequently passed to
`Ordinal_1230` with the literal `InitPlugin`; the resulting target is called,
and `Ordinal_529` receives the same handle on the cleanup path. The exact
ordinal names were initially unavailable from the fixture's headerless CE
ROM, so the selection owner was not yet identified. `NavPlugin::InitPlugin`
itself has one immediate DP DWORD read,
but its static key is `InboundDiag.BEV`, *not* `NavLoadPreInfotainment`;
that real registry flag is not yet a proven host eligibility gate. The
available real `cerf.log` records `StartPlugins started
Plugins.NavPlugin.GetInstance` at `t+27.743060s`, but has no native-applet
registry or `InitPlugin`-dispatch diagnostics to compare with the CERF target
trace. At this point the selection mechanism still required a live
load-by-name comparison, not an unproven registry edit or forced export call.

The Coredll ABI is now resolved by the live call arguments. At Desktop
`0x00044068`, the value passed to `Ordinal_528` is a UTF-16 DLL filename;
its result is then passed to `Ordinal_1230` with `"InitPlugin"`, and the
cleanup path passes that same handle to `Ordinal_529`. This is an ordinary
load-by-name / export-lookup / release sequence, not a hidden Coredll
native-applet registry. The temporary 45-second boot
`tmp/sync2_pr_stack/native_applet_module_batch_45s.log:11886-12237` logs the
complete Desktop batch: `FileBrowser`, `VHR`, `Provisioning`, `Cppm`, `Ev`,
`WirelessSettings`, `Menu`, `InputMethods`, `PDCPlugin`, `APAPlugin`,
`Media`, `GPS`, `RearViewCam`, `FEClimate`, `Installation`,
`EmergencyAssist`, `DMFlashExtension`, `btphone`, `TBAOp`, `TBASetup`,
`BezelDiagnostics`, `AlertManager`, and `AppConsole` (all `.dll`).
`NavPlugin.dll` is absent from that selection. Its later FlashLite request
still occurs (`:13530-13534`) but does not load the native module. This is
the concrete host-selection difference: the normal Desktop native-init list
does not include NavPlugin. The unresolved source is the Desktop-side list
producer or a separate navigation early-load path; Coredll is not the
selection owner. `cerf.exe` built successfully for this passive probe; the
only aggregate build failures were the existing missing WinCE sample-app
toolchain.

### 2026-08-29: Desktop batch-list producer

The loader batch is not a fixed DLL array in Desktop and it is not supplied
by Coredll. Desktop's batch wrapper starts at `0x000440d4`; at runtime it
receives provider `0x00b356c4`, creates an iterator for category
`0x80000002`, and asks that iterator for each candidate filename before the
per-candidate condition and Coredll load/export sequence. The passive trace
at `0x00044124` resolves the iterator's callback to `0x0003f3b0`
(`tmp/sync2_pr_stack/native_applet_provider_30s.log:11891-11892`).

`FUN_0003f3b0` constructs the Desktop ActionScript component catalogue by
aggregating five registration groups. One is `FUN_00042ec4`, which explicitly
registers `Plugins.NativeApplet` and its `command`, `getState`, `pause`,
`quit`, `resume`, `setSafeArea`, and `toString` methods. This establishes
that the native DLL batch is enumerated through the `Plugins.NativeApplet`
component/provider path, rather than being a Coredll registry or the
`FlashExtensions` registry list. The static catalogue itself has no
`NavPlugin.dll` literal; the list still has to be produced by the underlying
iterator/provider configuration. The next narrow boundary is the
`0x0004c058/0x0004c094/0x0004c064` iterator implementation and the data it
consults for category `0x80000002`. No list entries, settings, or guest
behavior were modified.

That iterator is now fully identified as the registry path
`HKLM\\SOFTWARE\\Ford\\Sync\\FlashExtensions`, whose literal is at Desktop
`0x0001def8`. The static ABI is conclusive: `FUN_0004c094` opens that path
under `HKLM` (`0x80000002`), `FUN_0004c064` advances the enumeration,
`FUN_0004c0f0` queries each candidate's DWORD data, and `FUN_0004c1a8`
closes the handle. It is the exact source of the observed 27-module batch.

This also rules out the tempting but incorrect fix of adding NavPlugin to
that list. The real fixture's textual registry uses the same
`FlashExtensions` key and likewise has no `NavPlugin.dll` value, while it
does have `NavLoadPreInfotainment = 1`. Therefore the ordinary
`FlashExtensions` loader is correctly Nav-free on the real system as well;
the remaining missing lifecycle must be a separate navigation early-load
consumer of the navigation configuration. The next evidence boundary is the
reader/publisher of `NavLoadPreInfotainment` and its pre-infotainment event
path, not a modification of `FlashExtensions`.

The raw UTF-16 `NavLoadPreInfotainment` literal occurs only in the supplied
`NavPlugin.dll` (at static `0x42418d20`); no other extracted Windows DLL/EXE
contains that exact key. The native pre-infotainment handler is
`FUN_4244b07c` (`0x4244b07c`): it first requires an already-created plugin
instance, checks `instance+0x9e`, then logs the known `Load Early Enabled`
message and invokes `FUN_4249fa08`. Consequently the flag governs behavior
*after NavPlugin is hosted*; it cannot by itself cause an unmapped NavPlugin
image to be loaded. This separates the real registry preference from the
still-missing external host/initialization trigger. Direct code xrefs to the
key remain unavailable in the current static project (the binary uses
nontrivial/relocated reference construction), so the next safe evidence is
the constructor or configuration reader that populates `instance+0x9e` once
the native host exists.

Desktop static host-trigger scanning is now closed: a byte-level check of the
fixture's `Desktop.exe` finds no UTF-16 `NavPlugin.dll` filename. Its only
`NavPlugin` text is the already-traced ASCII `Plugins.NavPlugin.GetInstance`
ActionScript factory key, which does not map or dispatch the DLL. Therefore
Desktop provides no separate native Nav host trigger beyond the proven,
correctly Nav-free `FlashExtensions` batch.

### 2026-08-29: full extracted native corpus sweep; SyncCPL selector lead

A read-only raw-string sweep covered all 499 extracted `.dll`, `.exe`,
`.cpl`, `.ocx`, and related native files under `tmp/fresh_extract3`; the
temporary scanner and report are respectively
`tmp/sync2_pr_stack/tools/sweep_nav_host_refs.py` and
`tmp/sync2_pr_stack/nav_host_corpus_sweep.txt`. There are no extracted `.swf`
files in that corpus, so this result does not make a claim about unavailable
Flash UI assets. The scan found no second direct `NavPlugin.dll` host reference
in a normal native DLL or EXE, and no other binary contains
`NavLoadPreInfotainment`; `flashlite.dll` contains only the already-known
ActionScript `Plugins.NavPlugin.GetInstance` key.

The exception is `SyncCPL.cpl`, a SYNC control-panel/configuration component.
It contains the navigation plugin variants `NavPlugin.dll`,
`NavPluginNA.dll`, and `NavPluginSA.dll`, the explicit registry path
`Software\\Ford\\Sync\\FlashExtensions`, and the diagnostic string
`Clearing any existing NavPlugin references in FlashExtensions`, followed by
the numbered variants `NavPlugin1.dll`, `NavPluginNA1.dll`, and
`NavPluginSA1.dll`. Its PE image base is `0x42e10000`; all of those strings
are collected into pointer tables at RVAs `0x2494` and `0x2adc`, and the
clear-message path begins immediately after the latter table at approximately
`0x42e12b04`. It imports the necessary high-numbered Coredll ordinal set for
configuration/registry work, although the ordinal names are not yet resolved.

This is a concrete selector/producer lead, not evidence that a Nav value should
be added to `FlashExtensions`: the active real-fixture registry still omits
such a value, and normal Desktop enumeration is proven Nav-free. The next
bounded task is to recover `SyncCPL`'s selected value names, write/clear
operations, and invocation/provisioning trigger, then compare that intended
configuration state with the fixture. No registry, descriptor, event, or
loader behavior has been changed.

The selector is now statically recovered. `SyncCPL` function `0x42e12948`
opens `HKLM\\Software\\Ford\\Sync\\FlashExtensions` through Coredll
`RegOpenKeyExW` (ordinal 461), logs the clear message, and calls
`RegDeleteValueW` (ordinal 458) for `NavPlugin.dll`, `NavPlugin1.dll`,
`NavPluginNA.dll`, `NavPluginNA1.dll`, `NavPluginSA.dll`, and
`NavPluginSA1.dll`. It then conditionally chooses one variant, writes it via
`RegSetValueExW` (ordinal 464), flushes (ordinal 1152), and closes (ordinal
455). A separate function at `0x42e12b04` updates
`DataManager\\gns\\Nav\\DestinationCountry`, `DestinationState`, and
`DestinationStateShort` for its `None`, `NA-Legacy`, `ROW`, and `SA` choices.
The exact ordinal identities came from a read-only parse of the local ARMv4i
`coredll.lib` (`tmp/sync2_pr_stack/tools/coredll_import_ordinals.py`).

This closes the configuration semantics without changing the implementation:
the active real fixture already has the selector's cleared Nav-variant state
(no NavPlugin value in `FlashExtensions`) and contains none of those
`Destination*` values. There is no `SyncCPL`/selector log line in the real
capture, the 330-second CERF run, or the current live boot, and the fixture
registry has no automatic `SyncCPL` launch entry. `SyncCPL` is therefore a
real manual/provisioning configuration tool, but there is presently no
evidence it is the missing automatic native Nav host. This reinforces that
adding NavPlugin to `FlashExtensions` would reproduce neither the observed
real state nor a grounded host path.

`DSLoader.dll` is also now bounded away as a *direct* native Nav host. Its
only navigation strings are `NAV.Region` and `NAV.RegionSet`; statically it
uses DataManager reads, registry helpers, diagnostics/thread support, and
`ActivateService` (Coredll ordinal 1508) to start `Services\\SiriusDSR` and
`Services\\TMCClient`. It contains neither a `NavPlugin` literal nor a
library-load/export-lookup import. There are no DSLoader diagnostics in the
current live boot, 330-second CERF run, or available real capture. It may be
relevant to later traffic/data-service availability once a region is known,
but cannot by itself map `NavPlugin.dll` or call `InitPlugin`; no service or
region behavior has been altered.

`SyncCPL` is nonetheless a usable *configuration* tool rather than an opaque
library: it exports only the standard Control Panel entry point `CPlApplet`
(ordinal 1, RVA `0x22cc`). Its static UI/configuration paths recognize the
four region modes `None`, `NA-Legacy`, `ROW`, and `SA`. The mode path at
`0x42e12b04` writes the three DataManager Nav values described above; the
FlashExtensions path at `0x42e12948` clears all six Nav variant value names
then conditionally writes the selected variant. It has no `LoadLibrary`,
`GetProcAddress`, native-applet, or service-activation import, so even when
manually invoked it cannot directly map or initialize `NavPlugin.dll` in its
own process. Its only way to affect hosting is indirectly: a selected variant
would be visible to Desktop's next FlashExtensions enumeration on a later
boot.

That makes a future controlled experiment well-defined, but not yet justified
as a production change: clone the fixture/profile, use the applet's own
selection contract to produce one known variant/value set, reboot once, and
verify the already-instrumented Desktop native batch performs the matching
`LoadLibrary`/`InitPlugin` call before judging map behavior. It must not be
performed on the preserved baseline or presented as the real-device state,
because the currently extracted real registry intentionally has the same
cleared Nav-variant values as CERF. The experiment would test an alternate
factory/manual configuration path, not establish the missing automatic host.

### Controlled SyncCPL experiment (prepared; not executed)

**Scope and rollback.** Create a new disposable device/profile clone from the
current `sync_2_pro` baseline and retain the baseline image, profile, and
logs untouched. The rollback is deletion of that clone only; no baseline
registry, NAND, descriptor, or tracing behavior is changed. Capture a
pre-boot registry export and the normal FlashExtensions enumeration log.

**Only supported configuration mechanism.** Invoke the sole exported Control
Panel entry, `SyncCPL!CPlApplet` (ordinal 1, RVA `0x22cc`), through the normal
Control Panel double-click flow. Do not call private helpers or write keys by
hand. The applet's proven mode strings are `None`, `NA-Legacy`, `ROW`, and
`SA`; select the North-American `NA-Legacy` configuration first because the
fixture is North American and contains `NavPlugin.dll`. Static analysis shows
the applet clears all Nav variant values from `FlashExtensions`, then writes
only its selected variant and its mode-specific Nav destination values. The
exact selected value/name must be recorded from the clone's post-selection
registry export, rather than guessed from static branch reconstruction.

**Measurements.** Reboot the clone once. The existing passive probe must show
the normal Desktop FlashExtensions iteration change from the baseline
27-module list to include the selected Nav variant, followed by the ordinary
`LoadLibrary`/`GetProcAddress("InitPlugin")`/call sequence. Then use the
existing long-run native probe to determine whether `NavPlugin::InitPlugin`,
EVM subscription, `HandleSDCard`, `MapDataExists`, `MapDataVersionOK`, and
`CheckSDCardSecurity` actually execute. Preserve before/after registry
exports, boot logs, and screenshots. A failure to reach the native handlers
is still useful: it would show that the factory configuration path alone is
insufficient and must not be merged into baseline.

### 2026-08-29: disposable SyncCPL experiment clone; visible-launch prerequisite blocked

The disposable clone now exists at
`tmp/sync2_pr_stack/build/Release/Win32/devices/sync_2_pro_synccpl_na`.
It contains its own copied sparse 2.25 GiB `nand.img`; before first use its
SHA-256 matched the preserved baseline image:
`C2147B90F6D87CC6BE7735A9806F3485E7A399A40A3B96E1D27EFD7E45850F34`.
The clone's `cerf.json` explicitly references the baseline's *read-only* SEC
container and the existing A4 SD image. Thus the NAND/profile is disposable
while the ROM and card fixture are unchanged. The pre-change logs are kept
beside that clone as `pre_synccpl_boot.log` and `pre_synccpl_ga_boot.log`.

The normal visible process-launch route was checked before attempting any
configuration: the guest has the standard `\\Windows\\ctlpnl.exe`,
`\\Windows\\control.exe`, `\\Windows\\cplmain.cpl`, and
`\\Windows\\SyncCPL.cpl`, while the supported CERF Guest Additions task
manager can invoke an ordinary guest command such as
`ctlpnl.exe \\Windows\\SyncCPL.cpl`. The required source-matched prebuilt
ARM/Thumb `cerf_guest.dll` and `cerf_guest_stub.dll` were staged only in the
temporary build output; their source inputs match the current stack (apart
from ignored intermediate object files).

On this SYNC fixture Guest Additions is not usable as a launcher: with those
artifacts present, the clone reaches normal boot but Desktop Manager exits at
about 24.74 seconds and explicitly requests `Desktop Exit Failure`, followed
by a VMCU `PANIC` reboot at 24.76 seconds. Without Guest Additions the clone
boots normally, but CERF exposes no supported visible guest process launcher.
Accordingly **SyncCPL has not been invoked, no guest registry value has been
edited, and no NavPlugin value has been added manually**. The experiment is
blocked only on a compatible normal visible Control Panel/process-launch path
(or an independently supported way to invoke the exported CPlApplet); the
baseline remains untouched and the clone is preserved for that path.

### 2026-08-29: bounded in-guest Control Panel route check

The normal CE file association is present and conventional:
`HKCR\\.cpl -> cplfile`, with `cplfile\\Shell\\Open\\Command` equal to
`\\Windows\\ctlpnl.exe %1`. The standard CE shell components and Control
Panel CPL registrations are also present in the extracted registry. However,
the complete extracted registry/configuration text and native executable/CPL
string scan has no `SyncCPL.cpl`, `ctlpnl.exe`, `control.exe`, `cplmain.cpl`,
`Control Panel`, or `CPlApplet` reference from the SYNC HMI/Desktop layer.
The only `SyncCPL` result is the CPL itself; the other results are the stock
CE association/control-panel registrations. Therefore no existing SYNC UI
menu/action or ordinary in-guest shell route is evidenced for launching this
applet. This is a bounded negative result, not a license to invoke a hidden
API or alter a registry entry. The SyncCPL clone remains blocked pre-execution.

### 2026-08-29: Guest Additions incompatibility is graphics-path specific

The controlled clone establishes a precise Guest Additions failure mode. ROM
recomposition succeeds and replaces the one NAND IMGFS victim,
`ddraw_ipu.dll`; the injected `cerf_guest` display driver also starts normally
at about 8.10 seconds. The later SYNC Desktop graphics initialization then
fails in order with `Failed setting SurfaceAttrib`, `Failed creating context`,
`eglCreateWindowSurface returned 0x300d`, and `eglMakeCurrent returned
0x3006`; Desktop logs `OpenVG graphics DISABLED`. Desktop Manager subsequently
exits and requests the observed VMCU panic reboot at about 24.76 seconds.

This is therefore **not** a Guest Additions task-manager-pump failure. The
generic replacement driver breaks the native i.MX/IPU DirectDraw surface
contract used by the proprietary Desktop EGL/OpenVG implementation. No more
launcher DLLs will be staged and the native graphics path remains preserved.
If a standard visible Control Panel launch is pursued later, its prerequisite
is a separate graphics-compatibility task (preserving or bridging the native
OpenVG-capable display path), not a SyncCPL or navigation change.

### 2026-08-29: host-side normal Control Panel launch reaches `ctlpnl`, not SyncCPL

After explicit user authorization, the disposable clone was run with a
**temporary host-side trace probe** that redirects one already-occurring
`CreateProcessW` call (after Desktop is established) to the normal CE command
`\Windows\ctlpnl.exe \Windows\SyncCPL.cpl`. This is not a guest registry
edit, an applet-export invocation, a NavPlugin addition, or a graphics-driver
change. Native `ddraw_ipu.dll` stayed in place and HMI/OpenVG remained healthy.

The launch is accepted by CE: in
`sync_2_pro_synccpl_na/synccpl_loader_lifecycle_boot.log`, the probe records
`CreateProcessW returned 1` at about 25.94 s, and passive loader logging then
records `LoadLibrary name=\Windows\ctlpnl.exe` at about 26.00 s. The active
HMI continues normally past 58 s.

However, that same run has no `LoadLibrary`/`LoadLibraryEx` request for
`SyncCPL.cpl` and no execution at the static `SyncCPL!CPlApplet` address
`0x42E122CC` (RVA `0x22CC`). Thus the evidence currently proves that the
Control Panel process starts, but **does not yet prove that it loads or
initializes the applet**. The missing visible dialog is consistent with the
same result. Next scope is strictly passive diagnosis of `ctlpnl` command-line
parsing/CPL dispatch and foreground/window lifecycle; no provisioning output
has been applied to the clone.

### 2026-08-29: CE `CreateProcessW` does not accept the shell text directly

The first successful launcher call supplied both `lpApplicationName` and the
full association-style command line. To separate CE executable selection from
Control Panel dispatch, the temporary probe was then changed to the literal
desktop/shell form: `CreateProcessW(NULL, "\\Windows\\ctlpnl.exe
\\Windows\\SyncCPL.cpl", ...)`. On the clone it returns **0** immediately
(`synccpl_shell_contract_boot.log`, t+28.115--28.117 s), with no subsequent
`ctlpnl`, `SyncCPL`, or `CPlApplet` loader/lifecycle observation. The HMI stays
healthy.

This is a bounded ABI fact: this CE `CreateProcessW` implementation requires
the executable to be resolved separately (or the `.cpl` association is handled
by another shell API); copying the registry command string verbatim into
`CreateProcessW` is not shell-equivalent here. No guest state was changed. The
next legitimate diagnostic is to establish the CE Control Panel's expected
argument form/association executor, not to bypass it by calling `CPlApplet` or
editing registry values.

### 2026-08-29: recovered supported Control Panel invocation contract

The CE-native split form is the working contract: pass
`lpApplicationName = \Windows\ctlpnl.exe` and pass **only**
`lpCommandLine = \Windows\SyncCPL.cpl`. In
`synccpl_split_contract_boot.log` this returns success at t+25.731 s; the
stock Control Panel then loads `\Windows\SyncCPL.cpl` (t+25.787 s), resolves
`CPlApplet` twice, and enters the applet at its static address with message
`1` (`CPL_INIT`) and then message `5` (`CPL_DBLCLK`, index 0) at t+25.868 s.
The native graphics/HMI continue normally afterwards.

This closes the foreground/loader uncertainty: **SyncCPL does initialize**
when invoked through the proper CE Control Panel ABI. The applet window is not
visible over the proprietary HMI, and no mode was selected or provisioning
value applied in this lifecycle-only run. Any next step that chooses
`NA-Legacy` must remain an explicit disposable-clone UI interaction, with
before/after registry capture and reboot verification; it must not be replaced
by a direct registry edit or direct `CPlApplet` call.

### 2026-08-29: Navigation-tab enable gate recovered statically

The visible SyncCPL Navigation page is an actual provisioning UI, not merely a
status page. Its dialog procedure begins at `SyncCPL!0x42E13120` (RVA
`0x2520`). On `WM_INITDIALOG` it calls `0x42E124A8`; on `WM_COMMAND` it
recognizes the Change-button control ID `0x3F9` and dispatches both the
FlashExtensions selector (`0x42E12948`) and DataManager-region selector
(`0x42E12B04`). No guest interaction or configuration write was performed
while recovering this.

The initialization helper conclusively explains the clone's greyed controls:

* It obtains the TeleNav combo (`0x3F8`), Change button (`0x3F9`), and nearby
  version/status control (`0x3FA`).
* It adds `None`, `NA-Legacy`, `ROW`, and `SA` to the combo (`CB_ADDSTRING`,
  `0x143`).
* It derives the displayed current mode by querying
  `HKLM\\Software\\Ford\\Sync\\FlashExtensions` for the variant values
  `NavPlugin.dll`, `NavPluginNA.dll`, and `NavPluginSA.dll`; absent matching
  values leave the mode at `None`.
* Independently, at `0x42E12574` it calls `GetFileAttributesW` on the literal
  `\\USB Disk\\TeleNav`. It enables **both** `0x3F8` and `0x3F9` only if the
  return is exactly `0x10` (`FILE_ATTRIBUTE_DIRECTORY`); otherwise it passes
  zero to `EnableWindow` for both controls.

Thus `TeleNav version: None` accurately describes the unselected
FlashExtensions state, while the disabled combo/Change button means the
factory tool does not currently see its required provisioning payload/staging
directory at `\\USB Disk\\TeleNav`. It is not evidence that the A4 navigation
SD image, CID, `DONOTINDEX`, or its `\\SDMemory` maps have failed. The next
safe, evidence-backed experiment is to identify a genuine SyncCPL provisioning
payload that supplies that directory on the emulated USB-disk path, preserve a
fresh clone, capture the registry before/after a visible `NA-Legacy` selection,
then reboot and compare native NavPlugin loading. Creating the directory or
writing selector values by hand would not test the authentic provisioning path
and remains out of scope.

### 2026-08-29: provisioning-media prerequisite inventory

`Provisioning.dll` is present in the same release and is the grounded producer
path worth distinguishing from SyncCPL itself. Its embedded diagnostics and
paths show USB provisioning detects `USB Disk`, looks for `WIFIBOM.USB` and
release/list metadata, then installs the listed package files (including CAB
or PKS-style installation flows). This is compatible with a factory/service
USB payload creating the `\\USB Disk\\TeleNav` staging directory before an
operator uses SyncCPL.

The current disposable clone configuration names only the A4 SD image:
`sdimg\\sdcard_a4.img`; it supplies no separate USB-disk backing image. A
read-only inventory of the clone, the extracted real fixture, and all local
logs found no `TeleNav` directory, `WIFIBOM.USB`, BOM, LST, CAB, PKS, or USB
provisioning log evidence. The sole related local assets are the installed
`Provisioning.dll`, `SyncCPL.cpl`, and `NavPlugin.dll`; none is an external
provisioning payload. Therefore the controlled SyncCPL experiment is currently
**blocked at the authentic staging-media prerequisite**. The missing artifact
is a known-good factory/service provisioning USB image or package set that
contains `\\USB Disk\\TeleNav` and its matching manifest/install data—not a
folder that CERF should fabricate.

### 2026-08-29: bounded public-artifact search negative

A bounded public search found no exact public artifact or documentation for
`WIFIBOM.USB`, `\\USB Disk\\TeleNav`, or a SyncCPL `NA-Legacy` provisioning
payload. Adjacent public material is deliberately not being promoted to a
workaround: Ford/HERE documentation says SYNC 2 map SD cards require a vehicle
already equipped with embedded navigation and do not activate navigation; and
public SYNC update-package material describes `autoinstall.lst` with CAB/PKS
files under `SyncMyRide`, not factory provisioning media. These are useful
negative boundaries only. They neither prove the USB payload format nor
authorize construction of a substitute. Baseline and disposable clone remain
unchanged.

### 2026-08-30: official Global Navigation App package is a distinct applet stack

The locally available official release
`Downloads\\EA5T-14D544-BA\\SyncMyRide\\EA5T-14F657-AG.zip` was inspected
read-only. Its `install.lst` labels it **Global Navigation App** and names
`EA5T-14F657-AG.cab`. The package contains three separate Armv7/Thumb
(`Machine 0x01C2`, image base `0x10000000`) applet binaries:

* `data\\Bin(ROW)\\NavMapPlugin.dll` (45,568 bytes),
* `...\\MyEarly\\NavMapPluginMyEarly.dll` (7,527,936 bytes), and
* `...\\MyGlobal\\NavMapPluginMyGlobal.dll` (9,786,368 bytes).

All export only `AppletMain`. The installed SYNC 2 native
`\\Windows\\NavPlugin.dll` is instead Armv6 (`Machine 0x01C0`), 750,080 bytes,
image base `0x42400000`, and exports `InitPlugin`, `TuxHandleMapUpdated`, and
`TuxHandleNavStateUpdate`; it imports the native EVM/DataManager/VNI stack.
These contracts make a rename/substitution unsupported and unsafe.

The packaged `NavMapPluginVersion.cfg` explicitly selects the MyEarly or
MyGlobal `AppletMain` binary from map-data version and sets `DATA_DIR` to
`\\SDMemory\\Data`. The installer CAB carries the Global Navigation App's
`data\\Bin(ROW)` files and HMI Nav assets; it does **not** contain a
`NavPlugin.dll` replacement or the SyncCPL `\\USB Disk\\TeleNav` staging
payload. It is therefore a potentially relevant *navigation application
update*, but not evidence that the missing native NavPlugin host can be fixed
by renaming its DLL, nor the missing factory/service provisioning artifact.

### 2026-08-30: `E:\\sync2_backup` is a verified navigation-app overlay, not a complete image

The user-provided `E:\\sync2_backup` was inventoried read-only. It contains
11,329 files (about 1.06 GB) and the installed Global Navigation App layer:
`Windows\\NavMapPlugin.dll`, `Windows\\MyEarly\\NavMapPluginMyEarly.dll`,
`Windows\\MyGlobal\\NavMapPluginMyGlobal.dll`, their version configuration,
the Ford/Lincoln Nav SWFs, and `TeleNav\\TDI\\TDINavCore.dll` (1,719,808
bytes, SHA-256 `802F8487…DCD83C14`). The three NavMapPlugin binaries and
`NavMapPluginVersion.cfg` each byte-match the official `EA5T-14F657-AG`
package. This is strong evidence that the package installed the map-app asset
overlay correctly.

It is not sufficient alone to rebuild or replace the emulator's entire drive:

* `Windows\\NavPlugin.dll` exists but is **exactly zero bytes**. No second
  copy exists anywhere in the backup. The valid base-image native DLL is
  750,080 bytes (SHA-256 `61E06B44…E12402A2`), so the backup does not preserve
  the critical native host binary under investigation.
* 640 of 11,329 backup files are zero bytes, consistent with a filesystem
  backup/ROM-export limitation rather than a raw image capture.
* There is no NAND image, SEC/ROM container, or complete runtime registry
  hive. `Windows\\boot.hv`/`boot.rgu` are boot configuration artifacts, not
  proof of the mutable runtime state that selects/hosts native NavPlugin.

The viable future reconstruction is therefore a **layered experiment**: a
known-good base SEC/NAND plus this verified post-install asset overlay, with a
separately captured or recovered runtime registry/NAND state. It must retain
the base's valid `\\Windows\\NavPlugin.dll`; replacing it from the backup
would create a zero-byte failure. The asset overlay may help test the official
Global Navigation App package, but it does not by itself resolve the missing
native host/registration gate.

### 2026-09-04: official CAB setup registers the native NavPlugin host

**Scope:** read-only static analysis and offline payload verification. No
emulator was launched; no baseline/clone NAND, SEC, SD image, profile,
registry, descriptor, event, or NavPlugin return was modified. Temporary
scripts, Ghidra projects, and reports are uncommitted under
`tmp/nav_install_20260904/`. Normal Ghidra user-cache access was needed to run
the analysis scripts; this did not execute any guest installer code.

#### Exact source and provenance

The source is
`C:\Users\brand\Downloads\EA5T-14D544-BA\SyncMyRide\EA5T-14F657-AG.zip`:

* ZIP SHA-256: `FDE658834B96A815E5F7241E9A98A91B341900152CDC0DFBF6FA9761B4BD8AA4`.
* Embedded `EA5T-14F657-AG.cab`, 55,771 bytes, SHA-256
  `66D93B4794C4348FD528AF1D8EBB41696F8566CD2D32FC580A31FC4E963F192B`;
  streaming the ZIP entry independently matches the previously extracted CAB.
* The CAB has three members: `NAV_EU~1.000` (163 bytes), `000setup.001`
  (91 bytes), and **`00AppCAB.999` (248,536 bytes)**. The latter is the
  executable setup DLL, SHA-256
  `E7C185667F3AB43BC36E7DC7AA068F0D534D59CE82FE2CDB9C83A013772CC7B9`,
  analyzed from `tmp/sync2_pr_stack/analysis/ea5t_14f657_ag/cab/00AppCAB.999`.
* `install.lst` names Global Navigation App and the CAB; `000setup.001`
  specifies `AllowStorageCard = 1`, `FORCE = 1`, and
  `OEMSTRING = EA5T-14F657-AG`. These do not bypass the DLL's own checks.

Correction to the earlier package summary: the bulk `data` tree is alongside
the CAB in the ZIP, not inside the CAB. The CAB's setup DLL locates and
validates that external payload before moving/copying it. An asset-only
overlay omits executable installer side effects.

#### Validated native registration writes

Setup export `Install_Init` is at `0x1002d328`. Its successful copy path
reaches the following ordinary registry API calls:

| Call site | HKLM subkey | Value/action |
| --- | --- | --- |
| `0x1002d810` | `SOFTWARE\Ford\DataManager\gns\Provisioning` | Set `NavInstalled`, `REG_DWORD`, `1` |
| `0x1002d824` | `SOFTWARE\Ford\Sync\FlashExtensions` | Set `NavPlugin.dll`, `REG_DWORD`, `1` |
| `0x1002d834` | `SOFTWARE\Ford\Sync\FlashExtensions` | Delete `NavPluginNA.dll` |
| `0x1002d844` | `SOFTWARE\Ford\Sync\FlashExtensions` | Delete `NavPluginSA.dll` |

This is grounded in disassembly, resolved literal-pool addresses, and API
implementations, not just string co-occurrence. `COREDLL.DLL` ordinal 2617
is `RegistrySetDWORD`, 2618 is `RegistrySetString`, and 2627 is
`RegistryDeleteValue`. The existing coredll project resolves these to
`0x4004a3bc`, `0x4004a4c0`, and `0x4004aca4`, respectively. In particular,
2617 calls `RegOpenKeyExW`, then `RegSetValueExW(..., type=4, ..., size=4)`;
it **does not create a missing subkey**. The installer does not check these
individual registry-write returns. Consequently reaching its success log
alone is insufficient verification of persisted registration.

The coredll source is `tmp/fresh_extract2/fs/Windows/coredll.dll`, SHA-256
`1A979BD9D7F3D4D098581791B41D202F56F2BB7BCC17335BC3F3F90DF90F9F46`.
These are static addresses; no runtime relocation assumption or hook was used.

The setup also writes Nav defaults, removes the old matching application-part
record, writes `HKLM\SOFTWARE\Ford\AppPartNum` value `EA5T-14F657-AG`
as the string `Global Navigation App`, sets `HKLM\Services\DSLoader\Flags`
to DWORD zero, and calls `RegFlushKey(HKLM)`. Its final DP calls read
`InboundDiag.BEV` and `InboundDiag.PHEV` and set `Profile.0x0310` to their
logical OR. **These reads follow the host-registration writes and are not
their eligibility gate.** No `ApplicationSettings.NavUnlocked` write was
identified in this recovered install path; that separate prerequisite remains
unresolved.

#### Conditions and payload integrity

`Install_Init` first invokes `FUN_1002ed30` to compare the requested package
against existing application-part metadata. Its lookup helper
`FUN_1002e850` enumerates registry values to find a string matching the
application description. The compatibility helper accepts an unknown current
version and an identical version; other branches reject an older compatible
revision or incompatible base/suffix. The exact branch reconstruction is in
the report; do not bypass it based on the outer `FORCE` setting.

It then resolves the cache/payload root, checks the embedded manifest through
`FUN_1002fb9c(0x4e5, 0x10031100, root)`, and performs the file transfers.
The registry-write block is reached only after these checks succeed and no
tracked copy/move failure remains. `Bin(ROW)` targets `\Windows`, its two
variant directories target `\Windows\MyEarly` and `\Windows\MyGlobal`,
and Nav SWF/icon assets target both Ford and Lincoln skin trees.

The embedded table has **1,253 entries**, each containing a UTF-16 path
pointer and 32 digest bytes. Offline SHA-256 verification of all 1,253 files
in `tmp/sync2_pr_stack/analysis/ea5t_14f657_ag/data` matched every entry;
there were no missing files or hash mismatches. This establishes an authentic,
complete local payload for this package, not a bootability result.

#### Registry provenance correction and expected runtime effect

`E:\sync2_backup\Windows\d2015b29-1a0d-4d0a-ab28-86174133942f.rgu`
byte-matches both the `tmp/fresh_extract3/Registry` and extracted Windows
copies: SHA-256
`4E6E143982C485D7B2F4B2EB9897CC9941502F1DD4D1775C16DCE47ACEE3CA16`.
The corresponding `.reg` has `NavInstalled = 0` at line 6747,
`NavUnlocked = 0` at line 6770, an empty `AppPartNum` declaration at line
6685, and the FlashExtensions list beginning at line 7741 without native Nav.
The required Provisioning and FlashExtensions parent keys do exist there.
This also corrects the early ledger's claim that these Nav defaults were
absent from every available registry artifact.

The backup's static registry text therefore cannot establish the live
post-install FlashExtensions list. Earlier assertions that a working vehicle
is necessarily Nav-free in that list, or that only a separate early-load host
could explain native Nav execution, are withdrawn. The ordinary Desktop
loader already proven at `0x000440d4`/`0x00044068`, with enumeration through
`0x0004c094`/`0x0004c064`/`0x0004c0f0`, is precisely the consumer of the
official setup's `NavPlugin.dll = 1` registration.

**Expected effect (not yet runtime-tested):** successful persistence of this
installer-produced entry makes the valid base `\Windows\NavPlugin.dll`
eligible for Desktop's next native initialization batch, where normal
`LoadLibrary`/`GetProcAddress("InitPlugin")` dispatch can run. This resolves a
concrete missing installation-side registration prerequisite. It does not
prove that all loader dependencies, NavUnlocked, map validation, or navigation
operation will subsequently succeed. File presence alone still does not
activate the native plugin.

#### Proposed safe experiment, not executed or implicitly authorized

Use the **authentic complete package through the ordinary guest update/install
path** on a new disposable copy of known-good SEC/NAND state. Before execution,
establish that supported update path and cache/storage requirements, capture
the clone's current AppPartNum and relevant registry keys, and verify hashes
of baseline SEC/NAND/SD plus the retained 750,080-byte native NavPlugin.
Use separate writable NAND and media copies for the experiment; do not merge
the E-drive tree or fabricate a SyncCPL TeleNav directory. Do not invoke setup
exports directly or reproduce the writes by hand.

After installation, capture actual write results and persisted values for the
two registrations, alternate-variant deletions, part-number record, and
DSLoader flag. Reboot the clone and observe Desktop enumerate `NavPlugin.dll`,
load the valid native image, and naturally call its resolved `InitPlugin`.
Then verify EVM subscription and the existing native map/security handlers in
a phase-appropriate run of at least 330 seconds, recording failures without
forcing values. Check NavUnlocked independently.

Rollback is discarding only the separately identified disposable experiment
files. Preserve original images and before/after reports; never replace native
NavPlugin from the zero-byte E-drive placeholder. This proposal is more
grounded than an asset-only reconstruction, but the supported guest installer
launch/cache path and successful runtime behavior remain to be established.

Evidence files in `tmp/nav_install_20260904/`: `artifact_hashes.txt`,
`zip_cab_provenance.txt`, `exports.c`, `navplugin_refs.txt`,
`installer_evidence.txt`, `api_imports.txt`, `api_implementation.txt`,
`installer_manifest.tsv`, and `manifest_verification.csv`. Temporary scripts
are in its `scripts` subdirectory. No runtime probes were added this session.

### 2026-09-04: authentic installer experiment authorized; isolated preparation

The user explicitly authorized beginning the experiment. Its disposable root
is `tmp/nav_install_experiment_20260904`, with device
`bin/devices/sync_2_nav_install`. Before any boot, separate NAND, SEC, and
A4-image copies were made and independently rehashed against their sources:

| Image | Bytes | SHA-256 |
| --- | --- | --- |
| NAND | 2,415,919,104 | `C2147B90F6D87CC6BE7735A9806F3485E7A399A40A3B96E1D27EFD7E45850F34` |
| SEC | 2,104,594,708 | `E7603ABF483036A7836901C8F9656AB28E716BC39162E6B10542BE71A2E6FAFF` |
| A4 | 15,033,434,112 | `FA9D4FB03821F768D11F15595BB2ED5802C3E20E287F6395C86D6331B618B583` |

The old stack's Media Hub opens `sdimg/sdcard_a4.img` by a hardcoded path
with write access, ignoring the clone profile's card-image field. Therefore
launching that old executable with only a new device profile is insufficient
baseline protection. A temporary `CERF_NAV_INSTALL_EXPERIMENT` build branch
redirects it to the A4 copy and attaches a separate installer image to the
existing second hub port using the unchanged `UsbMassStorageDevice` class.
No VID/PID, descriptor, CID, SD policy, event, or guest return was modified.
The prior bridge source is preserved in the experiment directory; executable
and intermediate output are directed to its own `bin` and `obj` directories,
not the baseline build. Successful media enumeration is still to be verified.

The installer image is a 269,484,032-byte MBR/FAT32 file. The official ZIP is
stored at `/SyncMyRide/EA5T-14F657-AG.zip`, and its SHA-256 was verified again
by reading it back through the FAT filesystem. A deliberately task-specific
root `install.lst` uses `[SYNCGen2_ALL]` and only this ZIP's item/path from the
official outer update list. It has no `Options=AutoInstall` directive. This
selection list is not claimed to be the unmodified official full update list;
the official ZIP, internal manifest, setup DLL, and payload are unchanged.

Read-only decompilation of `Installation.dll!FUN_418959f0` confirms the
discovery helper checks `install.lst`, then falls back to `autoinstall.lst`
when the first file is absent. Reports: `install_list_refs.txt` and
`install_discovery.c` in the experiment directory. This supports the manual
discovery route but is not yet proof of successful installation.

`baseline_clone_hashes.json` and the original preserved NAND provide the
complete before-image. A decoded mutable-registry export has not yet been
obtained; static `.rgu` defaults must not substitute for it. Further runtime
results will be appended below. No installer has executed at this preparation
checkpoint.

### 2026-09-04: isolated installer boot and native media-discovery distinction

The first interactive run is preserved as
`tmp/nav_install_experiment_20260904/interactive_first_boot.log` and
`interactive_first_crash.log`. All image-open paths were the disposable
SEC/NAND/A4/installer copies. The second hub port enumerated normally as
`SDMemory2`; A4 remained `SDMemory` with its expected DONOTINDEX policy.

The generic CE `CInstallServiceManager` found `SDMemory2\install.lst`, but
its CINFParser expected `[i.MX51 6.0]` and rejected the SYNC selection list.
This is not the SYNC package setup rejecting compatibility: the authentic
ZIP/CAB setup did not execute. Do not rewrite the manifest to bypass that
unrelated parser. Native Installation.dll initialized, later started
DetectFSMountThread, and reported no pending installation. No successful
native NavPlugin hosting or map validation was established. The green corner
still displayed **Insert Nav SD Card**, not the requested **Navigation**.

Read-only analysis now resolves the automatic/manual distinction:

- `Installation.dll!FUN_4189ee7c` reads filesystem notifications and, at
  `0x4189f05c..0x4189f080`, compares the volume name against `USB Disk` and
  `USB Disk2`. Both unequal branches skip processing. Literal pointers are
  `0x4189f5b4 -> 0x4188a278` and `0x4189f5b0 -> 0x4188a264`.
  Accepted insertion then examines `autoinstall.lst` and Options values
  AutoInstall/SilentInstall. The experiment's SDMemory2 notification does
  not qualify for this automatic path. Delaying insertion alone cannot
  resolve this name filter.
- `FUN_41898314` (FindInstDirctiveFiles, called from `FUN_4189310c`)
  instead checks `\Installer\Ntwk`, then enumerates removable storage via
  AUTOCOMP.DLL ordinals 10/11/12 and passes each returned directory to
  `FUN_418959f0`, which checks install.lst then autoinstall.lst. This caller
  contains no USB Disk name comparison. The enumeration helper's own
  eligibility rules and a manual UI invocation still require verification;
  SDMemory2 acceptance is not yet proven.

Evidence: `installer_scan.txt`, `mount_thread.c`, `manual_discovery.c`,
`alternate_discovery.c`, `installer_paths.txt` in the experiment directory.
No descriptors, volume registry, installation events, or guest return values
were changed to circumvent discovery.

At 381.724 seconds the first interactive run halted in
`Imx51Gpu2dDirect2d::Fill`: unsupported destination format value 0x00803F37,
with fatal code 1. This is a graphics halt, not evidence of a navigation
installer failure. Per user steering, missing bottom icons are a separate
issue and are outside this experiment's scope. A fresh interactive run of
the same clone was launched for ordinary manual installer discovery.

After the first interactive run, all three original baseline image hashes
were recomputed and matched the before hashes exactly; see
`baseline_after_runtime_hashes.json`. Rollback remains discarding only the
identified disposable experiment after stopping its own process. Success
requires normal native registration/init/map checks and the green corner
changing to Navigation; file presence or UI Nav events do not suffice.

### 2026-09-04: manual official installation succeeded in the guest

The user navigated the ordinary Install Applications UI and completed setup.
`tmp/nav_install_experiment_20260904/manual_install_success.log` preserves
that complete run, including orderly emulator teardown at t+1529.64s.

Validated runtime sequence:
- t+1104.407s: manual discovery enumerated removable storage and found one
  list; t+1105.042s selected `SDMemory2\SyncMyRide\EA5T-14F657-AG.zip`.
  Thus manual removable-storage discovery **does accept SDMemory2** here.
- t+1313.061s: CAB signature successfully validated against Ford Motor
  Company Internal Root Certificate Authority.
- t+1313.298s: CheckNavAppCompatability returned true because it could not
  determine the current Nav version (installer's authentic fallback).
- t+1328.423s: guest setup reported all 1,253 SHA256 checks passed, then
  copied Bin(ROW) into Windows and installed the navigation assets.
- t+1329.526s: setup printed Global Navigation App installed successfully;
  t+1329.611s Install_Exit returned 0; t+1329.752s ProcessZipFile returned
  0, and t+1329.760s installation status became INSTALLATION_COMPLETE.

This proves actual authentic setup execution and successful reported install,
not yet independently read-back success for individual registry writes.
Those writes are on the established success path but their return values
are ignored by setup. No native NavPlugin load/init was established in this
already-running Desktop session. The user's header clicks produced no
reported popup; that alone cannot distinguish rendering from native state.

The emulator was exited normally with Save state unchecked, and its now
closed NAND copied to `nand_after_official_install.img` before restarting.
SHA256: `EE8DF2487324CC572F4C6E1F45A391BA5A0ED076F5F9E4D230A3C66EBB587FCB`.
This retained post-install image is distinct from the original baseline and
from the continuing writable experiment NAND. A normal fresh boot was then
started to test persistence and Desktop's native initialization batch.

### 2026-09-04: post-install reboot naturally hosts native NavPlugin; card checks pass

On the fresh boot of the officially installed clone:
- t+23.367367s: Desktop enumerates and dispatches `NavPlugin.dll`.
- t+23.367383s: normal LoadLibraryW from Desktop caller LR 0x0004407C.
- t+23.511353s: Desktop invokes resolved target 0x4244794C; the native
  InitPlugin probe confirms entry at t+23.511361s. Host returns normally
  at t+23.525548s with r0=0x001729C0.
- t+32.010..32.018s: native NavPlugin subscribes to EVM events 0x36, 0x2E,
  0x57, 0x29, 0x31, 0x23, 0x1F, 0x53, 0x2A, and 0x52.
- t+48.842467s: native log `MapDataExists (FOUND) - \SDMemory\Data\`.
- t+48.870045s: native `MapDataVersionOK (OK)`, map version 20120813.
- t+49.384059s: native `CheckSDCardSecurity (OK)`.
- t+49.442884s: ActionScript reports navigation region NA.

This resolves the previously absent native-host prerequisite experimentally:
installing the authentic Global Navigation App, persisting its changes, and
starting Desktop anew activates the valid baseline native NavPlugin without
renaming binaries, hand-writing registry, injecting lifecycle events, or
forcing validation returns. The early one-time probe at t+0.136s still says
its signature scan is absent; it predates module loading and cannot be used
as a post-load negative. The FlashLite factory wrapper's result=0 likewise
does not negate the subsequent native EVM subscriptions and validation.

The full post-install log remains in the running experiment's bin/cerf.log
pending capture after the observation window. Visual confirmation and the
330-second observation checkpoint are recorded below when completed.

#### Visual success and subsequent GPU3D limitation

The emulator's last saved framebuffer (`live_state.png`, timestamp
2026-09-04 21:14:43 local), inspected after the halt, clearly shows
**Navigation** at the top-right corner. A preserved copy is
`tmp/nav_install_experiment_20260904/navigation_corner_verified.png`.
The user's requested Insert Nav SD Card -> Navigation transition is thus
visually verified, in addition to the native validation logs.

The native path also progressed beyond card validation:
- t+49.651s: Desktop::LoadApplet(NavMapPlugin).
- t+53.725s: the selector calls
  `\Windows\MyGlobal\NavMapPluginMyGlobal.dll::AppletMain`, plugin 5.67.6.
- t+88.987s: AppletInfo::InitGraphics api=1 Name=NavMapPlugin.
- t+101.885s and 102.221s: UI removes NavFault and SDCardFault alerts.
- t+109.444s: native string candidates include CAN and USA.

At t+111.337s the emulator halted with fatal code 1 because Imx51Gpu3d
rejected an IB opcode at 0x9227E000, value 0xC0173D00. Guest PC was
0xC101B9C8, LR 0xC101664C. This is distinct from the earlier GPU2D fill
halt and from the known missing bottom-bar icons. No graphics change was
attempted in this navigation-provisioning experiment. The planned 330-second
stability window did **not** complete; successful navigation rendering or
routing is not claimed.

Preserved runtime evidence: `post_install_native_nav_boot.log`,
`post_install_gpu3d_crash.log`, `navigation_corner_verified.png`, and the
closed pre-reboot `nand_after_official_install.img` with recorded SHA256.
Original baseline images remain separate. Exact installed registry-value
readback (including NavUnlocked) is still not available, but persistence of
native host eligibility is directly demonstrated by the fresh boot. No
additional user UI driving is needed to establish the requested label result.
