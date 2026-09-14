# SYNC 2 ILP groundwork and device PR split plan

Status: reconstructed and validated locally on 2026-09-14. Groundwork is `720aa2c2`; its GPS, climate, and ambient-temperature siblings are `d821b7ff`, `0f1dc120`, and `8f3d6945`. Combined validation branch `codex/sync2-integration-check` is `0c8a3c1e` and remains checked out for maintainer testing. No PRs have been opened and no code branches have been pushed. See [the reconstruction results and prepared PR descriptions](SYNC-2-ILP-split-PR-descriptions).

## Reference and scope

The rebased reference is `sync2-ilp-signals` at `9567c222`. Its merge base with `main` is `5e9622c0fbae55e407ed0f402d7b5e5b25b73bf2`. The comparison contains 13 commits and 51 changed paths. Treat this exact tip as the behavior reference; do not rewrite it or move the existing tag while reconstructing the PRs.

The agreed device boundaries are GPS/Location, climate, and ambient temperature. Climate includes the current front/rear HVAC, seat and steering-wheel heater controls; extracting additional hardware models is outside this history split. Location remains static latitude/longitude editing with automatic Glass House initialization and host UTC, without a map or movement.

## PR topology

Create sibling device PRs against one common groundwork branch. GPS must not depend on climate, and climate must not depend on the ambient sensor.

```mermaid
flowchart TD
    M[main] --> F[PR 1: VMCU and ILP groundwork]
    F --> G[PR 2: GPS / Location]
    F --> C[PR 3: Climate / A/C]
    F --> A[PR 4: Ambient temperature]
    G --> I[Temporary combined validation branch]
    C --> I
    A --> I
```

| PR | Proposed branch | Initial PR base | Contents |
| --- | --- | --- | --- |
| 1. Reliable VMCU transport and reusable ILP signal infrastructure | `codex/sync2-ilp-groundwork` | `main` | Watchdog support, IPCMP framing/checksum/truncation corrections, reliable receive sequencing, full-width ILP parsing and completion, signal metadata/storage/subscriptions/publication, device registration and persistence boundary, ILP diagnostics and its icons. |
| 2. GPS / Location source and controls | `codex/sync2-gps` | Groundwork branch | GPS model, automatic Glass House fix, static coordinate dialog, host UTC, position/date/time/tracking projection and composite groups, GPS refresh policy, restore behavior, icons including the rotated arcs. |
| 3. Climate / A/C controller and controls | `codex/sync2-climate` | Groundwork branch | Entire current climate model and incoming command mapping, atomic command application, automatic front/rear comfort initialization, climate projection, widget/menu, state feedback and icons. |
| 4. Outside-temperature sensor and controls | `codex/sync2-ambient-temperature` | Groundwork branch | Ambient model, availability versus invalid versus numeric zero, signal encoding, presets/units controls, independent reset, tooltip and icon variants. |

After groundwork merges, rebase/retarget each device PR onto the updated `main`. Subsequent device merge order should be unrestricted. Rebase remaining siblings when their shared base changes; do not turn them into a GPS-to-climate-to-ambient chain.

## Work needed before the split is clean

The final source tree is already separated into component files, but shared services still depend on every component:

- `ford_sync2_ilp_channel.cpp` includes all device headers, maps incoming climate requests, uses the climate result enum, calls the common projection, and saves/restores every model in a fixed sequence.
- `ford_sync2_ilp_projection.cpp` contains all three devices' encoding and refresh rules.
- `ford_sync2_ilp_signals.cpp` hard-codes GPS composite membership and refresh treatment into otherwise shared packet/storage code.
- Resources and icon-state changes for all four widgets are interleaved in common commits and `cerf.rc`.
- The current state-format-19 layout incorporates every component; it cannot simply be reused for independently present device branches.

A file-only split or a series of whole-commit cherry-picks would leave build dependencies and hide device behavior in groundwork.

### Groundwork boundary

Keep transport and ILP mechanics independent of concrete device types. Move transaction outcome types out of the climate controller's ownership. Introduce one narrow ILP registration contract, using the existing service lifecycle, for component refresh/watchdog participation, an optional incoming Set handler, and keyed state save/restore. Registration must complete during normal service startup before guest execution, without opening or registering a widget to activate hardware behavior. `CerfEmulator::Bootstrap` already ensures each selected service is ready.

Keep the shared signal catalogue and descriptor widths in groundwork, including known identifiers for devices not yet installed. Knowing a signal's width does not make its value available. Groundwork alone must publish no invented GPS, climate or ambient defaults.

Keep framing, payload limits, subscriptions, counters, reliable sequence handling and completion policy in the channel/signals layer. Move each component's field-to-signal mapping into its own implementation or a component-specific ILP adapter. The central projection's concrete dependencies should disappear. GPS declares its coherent groups and refresh requirements through the shared publication mechanism; groundwork should not contain a Dearborn fix or a GPS-specific polling policy.

For this split, only climate accepts guest Set requests. Validate the complete packet and ownership before invoking its handler. Unknown, unsupported or mixed-owner batches must fail without applying a supported subset. Preserve the existing emulator-defined failure byte 1 and its source/policy explanation. Do not build speculative cross-device transaction coordination.

ILP diagnostics belongs in groundwork: traffic counters, outcome counters, dismissible rejection badge, read-only signal inspection, its SVG/ICO assets and only its matching resource entries. It observes the channel; it must not initialize devices.

### Persistence boundary

Make device snapshots keyed and length framed, with a stable internal component key and payload version. Reuse CERF's existing state-stream framing operations and the pattern of the host widget registry, rather than introducing a general persistence framework. Device state remains owned by device services and is independent of display names.

Groundwork saves transport/channel/subscription state and dispatches component payloads through registration. Device PRs add their own payload without editing the channel's list of concrete models. Missing component payloads leave that component's normal startup defaults; unknown component payloads can be skipped by length. Restored components preserve explicit unavailable/stopped state.

Do not restore a disappeared device's cached signal values as though that hardware were present. After restore, rebuild published device values from the registered owners while preserving shared transport/subscription state. Device snapshots are authoritative; the published-value cache is derived.

Reserve state format **20** for the new groundwork layout, subject to rechecking the version on `main` when implementing. `main` currently uses 18 and the reference branch uses 19. A differently structured groundwork snapshot must not reuse 19 and silently misread reference-branch snapshots. Make this one explicit compatibility break in groundwork; adding the sibling device payloads should not require competing global-version bumps. Existing 18/19 snapshots would be rejected under the established compatibility policy, not silently migrated. Within the new layout, verify both present and absent component payloads.

## Ownership of existing paths and commits

| Existing material | Destination / treatment |
| --- | --- |
| `ford_sync2_vmcu_peer.{h,cpp}` changes | Groundwork. Preserve watchdog/PM/diagnostic interactions while extracting final transport behavior. |
| `ford_sync2_ilp_channel.*`, `ford_sync2_ilp_signals.*`, descriptor/catalogue headers | Groundwork after removing device dispatch, concrete model persistence and GPS grouping policy. |
| `ford_sync2_ilp_projection.*` | Distribute mappings and revision tracking among device implementations; retain only genuinely shared publication mechanics in groundwork. Do not carry an all-device projection into every child. |
| `ford_sync2_ilp_diagnostics_widget.cpp`, `ilp_diagnostics*` assets | Groundwork. |
| `ford_sync2_gps_*`, `gps*` assets, Location dialog/resource entries | GPS PR, plus GPS portions extracted from shared files. |
| `ford_sync2_climate_*`, `climate*` assets | Climate PR, plus incoming dispatch and climate portions extracted from shared files. |
| `ford_sync2_ambient_temperature*`, corresponding assets | Ambient PR, plus its extracted projection. |
| `cerf.rc` | Split by the actual asset/dialog owner. Each branch must reference only resources it supplies. |
| `state_image_format.h` | Groundwork compatibility decision. |
| `docs/sync2_gps_signals.md` | Check that all still-relevant evidence is in the wiki, reconcile its stale manual/fixed-time description, and exclude the code-repository documentation from reconstructed PR history. |
| `tools/sync2_component_check.cpp` and `.ps1` | Use/adapt as local verification tools; exclude them from the new PRs under the instruction not to commit tests/probes. |

Commit donors, rather than cherry-pick instructions:

- `fb2e1259` and `cdef61b8`: primarily groundwork watchdog and codec corrections.
- `7a2c0cd0`, `8e79b257`, `1f864354`, `4970bda6`: shared signal infrastructure mixed with device presets/grouping and old UI. Extract the final relevant hunks.
- `85957731`: intermediate monolithic UI; preserve still-relevant user-facing terminology in the final device widgets, not the obsolete widget.
- `b98c2694`: GPS corrections.
- `f9ec3752`: heavily mixed groundwork, all device models, climate execution, projection and persistence; reconstruct by ownership.
- `079d3236` and `d94dd770`: partition artwork, resource wiring, icons and diagnostics by owner.
- `8eed2c0f`: climate initialization.
- `9567c222`: GPS initialization, static coordinates, system UTC and dialog.

Do not mechanically replay temporary widgets, old inaccurate defaults, or obsolete intermediate state layouts merely to preserve commit chronology. Preserve original source citations with the final behavior and give each new commit a detailed problem/change/rationale/validation message.

## Reconstruction and validation sequence

1. Record an ownership manifest against the frozen reference, including shared-file hunks, assets, documentation and local-only tools. Leave unrelated working-tree changes and all disk images untouched.
2. Reconstruct groundwork from `main`, using final behavior as the donor. Separate transport fixes, protocol mechanics, device registration/persistence and diagnostics into reviewable commits inside this one PR. Keep those commits buildable where practical.
3. Build and check groundwork with **no** GPS, climate or ambient implementation compiled in. Unowned values must remain unavailable and unsupported incoming commands must receive truthful failures. Confirm watchdog and existing non-ILP channel behavior remains intact.
4. Create each device branch directly from the same completed groundwork tip. Bring its model, adapter/projection, widget, resources, initialization and persistence together. GPS and climate may each have separate core-behavior and UI commits; neither should require another device's files.
5. Build and run appropriate local checks for groundwork plus each device alone. Verify GPS coordinate/UTC/clear/restore behavior, climate decode/atomicity/initialization/feedback, and ambient invalid/unreported/zero behavior. Keep tests/probes local; record results in commits and PR descriptions.
6. Merge all device branches on a temporary integration branch. Resolve common resource additions and registration integration there as evidence of required adjustments, then put each correction back in its owning branch. Build/check the combined result.
7. Compare the combined tree and behavior against `9567c222`. Account explicitly for the new dependency and persistence boundaries, excluded documentation/test files, and any separately justified correctness fix; do not claim byte-identical equivalence after those intentional changes. Ensure all device icons, defaults, command mappings, state semantics and clock behavior are accounted for.
8. Prepare the four PR descriptions with an exact base, scope, references, known limitations and measured validation. Runtime touchscreen/navigation acceptance remains with the user unless separately requested. Open the PRs only in the later implementation/submission phase; this turn produces the plan.

## Known defects and review gates

The observed subscriber overflow and false-success filter completion belong to shared ILP registration, not the GPS model. Before calling groundwork merge-ready, resolve that specific defect in a separately explained commit: a filter must actually be retained or receive failure. Investigate filter/re-registration semantics before choosing a storage change; simply raising the limit of four is not a demonstrated root-cause fix. Preserve the distinction between unsupported writes and unavailable device state in diagnostics.

The GPS runtime longitude discrepancy needs end-to-end acceptance; passing the original guest coordinate decoder proves projection math, not complete delivery to navigation. Keep that limitation visible in the GPS PR rather than claiming the history split fixed it.

The GPU OOALPHA halt is tracked independently in [cavenderbi/cerf issue 8](https://github.com/cavenderbi/cerf/issues/8). Do not include a GPU renderer change in any of these PRs.

## Inspected implementation references

This plan is based on the current `main...9567c222` diff and commit graph, `ford_sync2_ilp_channel.cpp` (`HandleSet`, `HandleInbound`, `SaveState`, `RestoreState`), `ford_sync2_ilp_projection.cpp`, `ford_sync2_ilp_signals.cpp` (composites, subscriptions, persisted cache), device models/widgets, `cerf.rc`, `state_image_format.h`, `CerfEmulator::Bootstrap`, and `HostWidgetRegistry` state framing. Existing protocol and device source citations remain documented in [the component implementation notes](SYNC-2-component-split-and-command-handling).
