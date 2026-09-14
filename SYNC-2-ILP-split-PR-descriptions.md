# SYNC 2 ILP split: reconstruction results and prepared PR descriptions

Reconstructed on 2026-09-14 from `sync2-ilp-signals` at `9567c222f90304f819dd8148a0d12d9acaca7ca2`, based on main `5e9622c0`. The reference branch remains unchanged. These are local branches: no code pushes and no PR creation have been performed.

## Branches and measured validation

| Branch | Tip | Proposed PR base | Build |
| --- | --- | --- | --- |
| `codex/sync2-ilp-groundwork` | `720aa2c2` | `main` | 12 succeeded, 0 failed |
| `codex/sync2-gps` | `d821b7ff` | `codex/sync2-ilp-groundwork` | 12 succeeded, 0 failed |
| `codex/sync2-climate` | `0f1dc120` | `codex/sync2-ilp-groundwork` | 12 succeeded, 0 failed |
| `codex/sync2-ambient-temperature` | `8f3d6945` | `codex/sync2-ilp-groundwork` | 12 succeeded, 0 failed |
| `codex/sync2-integration-check` | `0c8a3c1e` | Local validation only | 12 succeeded, 0 failed |

Each device has exactly one commit above the same groundwork tip. Groundwork has three commits: infrastructure and registration/persistence (`78109e96`), truthful filter completion (`cca866cf`), and diagnostics (`720aa2c2`). The combined validation branch merges all three siblings without conflicts and remains checked out for maintainer testing. All code commits include detailed changes, reasons, sources and measured validation.

```mermaid
flowchart TD
    M[main: 5e9622c0] --> F[Groundwork: 720aa2c2]
    F --> G[GPS: d821b7ff]
    F --> C[Climate: 0f1dc120]
    F --> A[Ambient: 8f3d6945]
    G --> I[Local integration: 0c8a3c1e]
    C --> I
    A --> I
```

Each standalone composition and the integrated composition passes local production-method checks covering 1,294 descriptor round trips, 4,102 codec cases, unsupported Set handling, subscription capacity and same-TID reuse, reliable duplicates/order/wrap, and partial-frame/state round trips. Device checks cover climate atomicity/temperature boundaries/seat cycles/feedback; GPS startup, UTC, coordinate bounds, custom and stopped restore, and four coherent packets carrying 24 records; ambient unreported/invalid/zero/negative values. Keyed snapshot checks cover present, absent and unknown-version device payloads, cache rebuild, and missing-device defaults. A synthetic two-owner batch verifies rejection before either handler executes. No test/probe files are committed.

Ten coordinate pairs emitted by the extracted GPS adapter pass through the original, SHA-256-checked VNIGeneralSvc.dll and GPS.dll routines under Unicorn within 0.000002 degrees. Cases cover all hemispheres, zero, near-zero signs and representable endpoints. This validates encoding and the guest decoder, not navigation delivery end to end. The earlier runtime longitude discrepancy remains for maintainer acceptance.

The tree audit confirms all 26 SVG/ICO files are byte-identical to the frozen reference. Device model implementations and widgets, VMCU transport, and descriptor/catalogue data are unchanged; the climate header aliases the shared result type. Resource content is identical, with entries placed at separate anchors for clean sibling merges. Intentional differences are the three private adapters replacing central projection, device registration, generic composite membership, format-20 keyed persistence with derived cache rebuild, truthful filter failures, and the diagnostics label changing from Sets to Outcomes. The old code-repository GPS document and two verification tools are excluded. GPS signal documentation already existed in this wiki and has been reconciled with automatic initialization and UTC.

No emulator was started and no disk images were copied or modified. Unrelated working files were preserved. Runtime touchscreen/navigation acceptance remains with the maintainer. The GPU OOALPHA halt remains [issue 8](https://github.com/cavenderbi/cerf/issues/8), outside all four proposed PRs.

## PR 1: Reliable VMCU transport and independent ILP groundwork

Base: `main`. Head: `codex/sync2-ilp-groundwork`.

SYNC 2 needs reliable VMCU transport and truthful ILP completions before individual hardware devices can be reviewed independently. This change preserves watchdog/PM/OID/diagnostic routing, validates IPCMP checksums and complete payloads, handles reliable sequence numbers and duplicates, and decodes full-width ILP Set records using the full descriptor table. Unsupported requests receive the documented CERF-defined failure byte 1 rather than silently succeeding.

A small registration record lets services provide publication refresh, optional Set ownership, watchdog participation and keyed state payloads during normal startup. No concrete GPS, climate or ambient implementation is present in this branch. The signal catalogue describes known IDs without inventing values for absent owners. Entire Set packets are validated and checked for one owner before dispatch, so unknown or mixed-owner batches cannot partially mutate state.

Format 20 introduces stable device keys, payload versions and length framing using existing state-stream operations. Unknown payloads are skipped; missing payloads use startup defaults. Published values are rebuilt from present owners instead of restoring disappeared hardware from cache. Formats 18/19 are intentionally incompatible. Diagnostics supplies traffic/outcome counters, a dismissible rejection indicator and signal inspection without initializing devices.

A separate fix makes filter completion conditional on successful retention. The captured run filled four SigID-0 subscriber slots and rejected TID 447 while still sending success. Same-TID reuse remains supported; a fifth distinct subscriber now receives failure. The four-slot limit remains a documented capacity constraint, not a claimed solution to every dropped navigation update.

Validation: standalone build 12/0; local parser/codec/dispatch/subscription/transport/state checks described above. The fifth-filter regression was observed failing before the fix and passing afterward. No runtime acceptance is claimed.

Sources: guest EA5T-14D544-BA.sec IPCMP.dll `sub_C0E23130`, `sub_C0E22C40`, `sub_C0E229B0`; ipc.dll `sub_C093D258`, `sub_C093B890`, `sub_C093BE18`; wdg.dll `sub_C09519B0`; ipc_ilprot.dll `sub_C08DD274`, `sub_C08DCE54`, `sub_C08DC334`, `sub_C08DD9A0`, `sub_C08D9A10`, `sub_C08DB2BC`. Existing `CerfEmulator::Bootstrap` and `HostWidgetRegistry` framing supply the lifecycle and persistence pattern. See [the approved plan](SYNC-2-ILP-stacked-PR-plan) and [completion policy](SYNC-2-component-split-and-command-handling).

## PR 2: Independent GPS source and static Location controls

Base: `codex/sync2-ilp-groundwork`. Head: `codex/sync2-gps`.

Initialize Location at the former Ford Glass House, One American Road, Dearborn (42.3154100, -83.2104400), and keep the GPS date/time synchronized with host UTC. A native dialog edits latitude/longitude together; reset returns to the headquarters and Stop reporting remains authoritative across restore. Invalid coordinates are rejected without mutating the fix. No map, geocoding or movement is introduced.

The GPS adapter owns position/date/time/tracking projection, coherent groups, revision tracking and watchdog refresh. Its keyed payload preserves custom coordinates and stopped state; active restored fixes receive current UTC. The widget retains the state icons and clockwise-rotated satellite arcs. This branch includes no climate or ambient implementation.

Validation: standalone build 12/0; GPS state and publication checks; ten production-projection coordinate pairs accepted by the original guest decoder within 0.000002 degrees. Full navigation delivery and the earlier runtime longitude discrepancy remain unverified by this work. GPU issue 8 is separate.

Sources: VNIGeneralSvc.dll `sub_C1598F60`, `sub_C1597CEC`, `sub_C15980E0`, `sub_C1598504`; GPS.dll `sub_414C3B54`, `sub_414C3E28`, `sub_414C3ED0`, compass table `414C81C8`; SyncClockSvc.dll `sub_40166F34`, `sub_4016A090`. [OpenStreetMap building footprint](https://www.openstreetmap.org/way/59150914), [Ford headquarters history](https://www.fromtheroad.ford.com/us/en/articles/2025/the-many-homes-of-ford-on-the-american-road), [signal layouts](sync2-gps-signals), and [Location policy](SYNC-2-component-split-and-command-handling#automatic-location-and-coordinate-control).

## PR 3: Independent climate controller with incoming commands

Base: `codex/sync2-ilp-groundwork`. Head: `codex/sync2-climate`.

Incoming climate commands now belong to the climate controller and update authoritative state atomically, with immediate signal feedback. The adapter owns eight command IDs and 32 reported fields. Supported releases, temperature steps, dual-zone coupling, rear controls and seat cycles retain their existing behavior. Unsupported, invalid or unavailable operations fail without applying a supported subset.

Front/rear HVAC, seat controls and steering-wheel heat remain one device boundary. Fresh startup sets all four zones to 21 C, power on and blower 1, with other comfort controls zero/off and overrides unavailable. These are CERF scenario defaults. Saved custom and explicitly cleared state remain authoritative; missing payloads use startup defaults. The widget, independent controls and four icon variants are included. Neither GPS nor ambient implementation is required.

Validation: standalone build 12/0; local startup, atomic batch, unavailable state, temperature endpoint, dual coupling, seat-cycle, multiple-TID feedback and keyed persistence checks. Runtime touchscreen acceptance remains pending.

Sources: VNISending.dll `sub_433AACDC`, `sub_433AADB0`, `sub_433A57A4`, `sub_433A58FC..sub_433A5A50`; VNIClimateSvc.dll `sub_C15366B0`; FEClimate.dll `sub_40EB7C28`, `sub_40EB9930`, `sub_40EBABCC`; Climate.swf `ClimatePluginConst`; [Ford owner guide](https://www.fordservicecontent.com/Ford_Content/catalog/owner_guides/10mksog1e.pdf) and [implementation/startup policy](SYNC-2-component-split-and-command-handling).

## PR 4: Independent outside-temperature sensor and feedback

Base: `codex/sync2-ilp-groundwork`. Head: `codex/sync2-ambient-temperature`.

Represent ambient temperature independently, preserving the distinction between no report, a reported invalid reading and a valid zero. The adapter encodes signal `0x02000205`, owns revision tracking and registers the keyed sensor payload. The sensor starts unreported; no new default temperature is invented. It accepts host controls but registers no incoming Set owner.

The widget retains presets, unit selection, clear/reset behavior, tooltips and five state icons. Missing payloads leave the sensor unreported; restored availability and invalid/numeric state remain independent of climate and GPS.

Validation: standalone build 12/0; local unreported/invalid/zero/negative projection and keyed restore checks, plus the shared protocol/transport checks. Runtime acceptance remains with the maintainer.

Sources: EA5T-14D544-BA.sec VNIGeneralSvc.dll `sub_C1595D40`, [component implementation and artwork policy](SYNC-2-component-split-and-command-handling), and [the approved ownership/persistence plan](SYNC-2-ILP-stacked-PR-plan).
