# SYNC 2 component split and incoming command plan

Status: component split and supported CGEA 1.2 command execution implemented. Normal build and focused production-method checks pass; touchscreen acceptance remains for user testing.
Date: 2026-09-13.
Source baseline: `aa349aa4f86c272a08aa83a760d374d7910d3ded`.

## Outcome

Replace the combined vehicle-signal control panel with independently owned component models and component widgets. Close the command loop: a supported request from SYNC must reach its component, change the appropriate state, and report the resulting state back through ILP. The host widget and the guest must observe the same state.

The first behavioral acceptance case is changing the front climate temperature from the SYNC touchscreen and seeing the accepted setting reflected in both SYNC and the climate widget. Moving controls into separate menus alone does not complete this work.

## Current implementation and concrete defects

These findings describe the source baseline above, not every branch or earlier research snapshot.

| Area | Current behavior | Required change |
| --- | --- | --- |
| Incoming type-2 writes | `HandleIlpInbound` sends a zero-status completion before parsing the record list. | Separate transport acknowledgment from ILP request acceptance; validate and dispatch before indicating accepted application work. Verify the exact guest completion contract first. |
| Command execution | `NoteHeadWrite` only logs, capped at 512 entries. | Dispatch supported commands to the owning component. Logging limits must never limit execution or failure accounting. |
| Record parsing | Width lookup covers 17 climate command IDs. Unknown widths and truncated values break the loop; the unknown/truncated case logs a fabricated value of zero. Values accumulate into `uint32_t`. | Separate descriptor knowledge from behavioral support, preserve real values, validate complete framing, and use the protocol's verified scalar width limits. |
| Feedback | Pending reported values are drained from the watchdog-channel path. | Publish command-driven changes on an appropriate emulation event, without waiting for an unrelated watchdog pet. Preserve established periodic GPS behavior. |
| UI ownership | One widget contains raw signal writes, climate formatting, the GPS preset, outside temperature, and global reporting reset. | Move semantic state and behavior into components; widgets call component methods. |
| Persistence | The vehicle widget saves ILP values, pending flags and subscriptions. Widget restore finds owners by display name. | Save component and ILP state independently of widget existence, names, and ordering. |

A decoded command is not proof that an actuator was modeled. A successful ILP completion is also distinct from a subsequent status indication. Command IDs must not be echoed into the reported-value table as though they were status IDs.

## Component boundaries

Keep one VMCU UART/IPC transport. Split components by independently meaningful state and behavior, not by every signal or every button.

| Owner | Responsibilities |
| --- | --- |
| Climate controller | Supported zone setpoints, fan, power, A/C, modes, and seat/steering heat controls currently exposed by the widget; decode supported requests into controller operations and publish verified status signals. Initial grouping is a software boundary, not a claim that all functions occupy one physical ECU. |
| GPS source | A coherent fix, validity, date/time, heading, speed and tracking fields; preset application and availability; coordinated field encoding/publication. Preserve the existing Dearborn preset behavior during extraction. |
| Ambient temperature source | Outside temperature and unavailable/invalid readings. Its widget controls the source; ILP handles the encoding. |
| ILP service | Descriptor widths, wire decoding/encoding, request dispatch, subscriptions, TIDs, pending notifications and delivery bookkeeping. It owns protocol state, not physical climate or GPS state. |
| VMCU peer | Existing UART/IPC framing, reliable-channel behavior and channel dispatch. No climate decisions. |
| Component widgets | Read component snapshots and submit meaningful controls. Save only presentation preferences. |
| Signal diagnostics | Raw ID/value inspection and explicit unsupported-command diagnostics. Any retained raw override must be visibly identified and have defined precedence; it must not silently compete with a modeled component. |

Other domains, such as radio/ACM, vehicle power, and physical controls, receive owners when their behavior is implemented. Inventory their incoming commands now and account for unsupported requests explicitly. Do not add empty component classes merely to partition the signal list.

Use existing `Service`, `HostWidget`, UART endpoint, and state mechanisms. Start with direct typed component calls and a small explicit command dispatch table; no new generic device framework or event bus is required.

```mermaid
flowchart LR
    Guest[SYNC guest] <--> Wire[VMCU UART and IPC]
    Wire <--> ILP[ILP commands and subscriptions]
    ILP <--> Climate[Climate controller]
    ILP <--> GPS[GPS source]
    ILP <--> Ambient[Ambient temperature source]
    Climate <--> CW[Climate widget]
    GPS <--> GW[GPS widget]
    Ambient <--> AW[Ambient temperature widget]
    ILP --> Diag[Signal diagnostics]
```

## Incoming command contract

### 1. Establish the command map

For the exact target ROM, trace each exposed control from its guest caller through `VNISending.dll`, `SetSignalsAssoc`, the receiving status consumer, and the displayed property.

Record a wiki matrix with: command ID; width; valid values; absolute setting versus increment/decrement versus press/release; component; resulting status IDs and encodings; mode/zone prerequisites; evidence address and binary hash; observed request and response.

The existing 17-entry climate write table proves membership and widths, not a complete command-to-status relationship. Older research contains additional exported setters and historical counts; revalidate them against the target bundle. The names of `*_Send` and `*_Rq` exports are leads, not sufficient evidence of latching, toggling, or physical behavior.

Start with front temperature, then cover every control currently exposed in the climate menu. Check dual-zone behavior, LO/HI and invalid encodings, overrides, rear controls, and temperature units. A requested setpoint is not an instantaneous measurement of cabin air temperature.

### 2. Decode without silently losing records

- Validate header, count, record lengths, descriptor widths, and the effective ILP payload boundary before component mutation. Confirm whether the current deframer passes a trailer into the handler; do not use trailer bytes as missing value bytes.
- Decode verified scalar values into `uint64_t`; bound all widths and shifts. Do not expand the current whitelist while retaining its 32-bit accumulator.
- A known-width but unsupported command remains decodable: retain its ID/value and continue decoding later records.
- An unknown-width command cannot safely be skipped in this format. Report the ID, TID, offset and remaining bytes, and follow a verified transaction failure path. Never guess the next boundary or substitute zero.
- Parse the entire list before applying effects so a malformed suffix does not accidentally apply its prefix. Determine mixed supported/unsupported batch acceptance from the protocol evidence; document any remaining emulator policy separately from hardware behavior.
- Account for accepted, unsupported, invalid and truncated requests separately. A diagnostic cap may suppress duplicate text, but not execution or accounting.

### 3. Execute and acknowledge deliberately

Keep the transport ACK separate from the ILP completion and from component feedback. Verify the Set caller's status handling, rejection statuses, deadlines, and retry behavior before choosing a failure response. Do not invent a numeric rejection code or silently report success for discarded work.

Dispatch valid commands to typed operations on the appropriate component. Preserve meaningful order for repeated operations within a batch. Verify duplicate/retransmitted frame handling before enabling non-idempotent operations such as temperature increments or button toggles; a retry must not apply one physical action twice.

Updated decision, 2026-09-13: the guest treats every nonzero Set completion as failure, but a named VMCU rejection code has not been established. The user approved returning byte `1` as a documented CERF-defined generic failure, instead of halting on unsupported requests. This is emulator policy, not a claimed physical VMCU status definition. Code comments and commit messages must identify that distinction. Host widget actions must remain fully implemented.

### 4. Publish the accepted state

Update the component, encode its resulting status, and serve both GetSignalsAssoc reads and subscribed indications from that same committed state. An accepted command does not imply its request ID/value can be reused as the status response.

Send event-driven feedback through the existing emulation/transport scheduling mechanisms. Measure request-to-feedback latency and verify it is independent of watchdog timing; do not add wall-clock sleeps or arbitrary physical settling delays. Retain TID/subscriber matching and GPS grouping/refresh behavior. Clear pending work only once delivery has been accepted by the publication path, so concurrent updates or payload splitting do not discard changes.

A no-op request may still require completion or status feedback; establish that behavior from the guest contract. Component absence, unavailable readings, invalid values, and a valid zero are separate states.

```mermaid
sequenceDiagram
    participant S as SYNC
    participant V as VMCU transport
    participant I as ILP service
    participant C as Climate controller
    participant W as Climate widget
    S->>V: SetSignalsAssoc with temperature request
    V-->>S: Transport ACK
    V->>I: Verified payload
    I->>I: Decode and validate complete request
    I->>C: Apply verified temperature operation
    C-->>I: Accepted controller state
    I-->>V: ILP completion and status work
    V-->>S: Completion and subscribed status
    W->>C: Read current state
    C-->>W: Same accepted setpoint
```

The sequence is the proposed successful flow. Exact completion/status ordering and failure replies must match the verified protocol contract.

## State, concurrency, and migration

- Each component owns one semantic state. ILP owns protocol metadata and an encoded projection where needed; that projection must not become an independently editable second authority.
- Use the existing synchronization and emulation scheduling conventions for UI and guest mutations. Individual atomic fields alone do not make a multi-field GPS fix or climate update coherent. Snapshot/restore must see one consistent state.
- Move serialization through the existing board/UART endpoint ownership path used by the VMCU, with component serializers invoked once. Widgets retain only presentation settings. Inspect reset and restore order before connecting the new serializers.
- The current widget blob is named `Vehicle signals`; simply renaming/removing it would skip its hardware state on restore. Prefer a deliberate state-format version change with the existing incompatible-state rejection unless a small, tested legacy importer is practical. Make that choice explicit before the ownership migration ships; never silently resume with default vehicle state.
- Preserve current availability and reported values during extraction. Do not create new physical defaults from unreported values.
- Apply changes on the existing branch with focused normal commits. No additional worktrees or branches are required for this plan.

## Implementation sequence and exit criteria

| Step | Work | Exit criterion |
| --- | --- | --- |
| 1. Evidence and failing checks | Build the command matrix and capture/replay the temperature request; audit framing, completion and retry rules. | A repeatable check demonstrates the current log-only behavior and names the verified command/status pair. |
| 2. Ownership and parsing foundation | Introduce the climate owner; separate descriptor lookup from handlers; preflight request decoding; establish synchronization and state-format policy. | Valid records retain exact values, malformed requests cannot mutate components, unsupported records are accounted for, and state ownership has no dependency on a widget. |
| 3. Close the climate loop | Implement temperature first, then the remaining exposed climate operations; add event-driven feedback and command outcomes. Route existing climate controls through the same owner. | Temperature request, controller state, ILP response, guest property and host display agree. Every existing climate control has an evidenced, tested behavior. |
| 4. Finish the split | Extract GPS and ambient temperature; register separate component widgets; reduce the old vehicle panel to explicit diagnostics or remove it once controls are migrated. | Separate controls operate on separate owners; GPS composites remain coherent; global raw resets cannot unexpectedly disable unrelated components. |
| 5. End-to-end verification | Complete parser, model, persistence, concurrency and Computer Use checks. | Acceptance matrix below passes; temporary tracing/tap helpers are removed; the normal build passes. |

The dropped-command fix is delivered in steps 2–3, before the cosmetic split is considered finished. The full split is complete only after steps 4–5.

## Acceptance matrix

| Test | Required evidence |
| --- | --- |
| Temperature round trip | Tap temperature up/down in SYNC. Capture the actual command, accepted setpoint, resulting status IDs, downstream guest property and visible new temperature. Repeat from the host widget and observe SYNC. |
| Climate behavior | Exercise each exposed control, zone/mode interaction, valid range endpoint, LO/HI, and relevant invalid/unavailable case. Commands beyond the log cap still execute. |
| Parser and batches | Replay actual packets plus truncation, count mismatch, unknown-width IDs, known-width unsupported IDs before/after valid records, 1–8-byte scalars and maximum verified payload boundaries. No fabricated zeros or silently lost suffixes. |
| Retries and delivery | Duplicate/retried commands do not double-apply relative actions. Test subscriber TIDs, multiple subscribers, repeated values, reads after writes, payload splitting and updates arriving during publication. |
| Latency | Request feedback occurs without waiting for the next watchdog message; record the measured delay. Preserve GPS refresh timing. |
| UI independence | Guest commands still work with component widgets unregistered. Widget values refresh when state changes even if the number of reported signals stays constant. |
| Persistence | Restore component state, subscriptions and pending work consistently. Verify explicit rejection or tested migration of old widget-owned snapshots. Cover reset and partial-frame behavior affected by the change. |
| Regression | Navigation fix validity, date/time, compass, ambient temperature, link setup and existing non-climate channels retain their previous behavior. |

Use small replay checks around the real production parser/model/encoder, not duplicated implementations. End-to-end validation must prove the guest consumes the returned status; a sent-packet log alone is insufficient. Keep test executables and runtime artifacts out of production commits; all narrative findings and evidence ledgers belong in this wiki.

For runtime test preparation, use symbolic links to existing large `.img` files only when the entire access path is read-only. Never boot a writable image through a symlink to the original. If the test needs writable NAND or another image, ask the user before making a separate writable copy. No images are copied or modified for this planning task.

## Evidence and unresolved decisions

Current source anchors:

- [Incoming ILP decoding and completion](https://github.com/cavenderbi/cerf/blob/aa349aa4f86c272a08aa83a760d374d7910d3ded/cerf/boards/ford_sync2/ford_sync2_vmcu_peer.cpp#L268)
- [Signal storage, head-write logging and publication](https://github.com/cavenderbi/cerf/blob/aa349aa4f86c272a08aa83a760d374d7910d3ded/cerf/boards/ford_sync2/ford_sync2_ilp_signals.cpp#L87)
- [Descriptor and climate command tables](https://github.com/cavenderbi/cerf/blob/aa349aa4f86c272a08aa83a760d374d7910d3ded/cerf/boards/ford_sync2/ford_sync2_ilp_signal_tables.h#L263)
- [Combined widget and persistence](https://github.com/cavenderbi/cerf/blob/aa349aa4f86c272a08aa83a760d374d7910d3ded/cerf/boards/ford_sync2/ford_sync2_vehicle_widget.cpp#L355)
- [Widget serialization by display name](https://github.com/cavenderbi/cerf/blob/aa349aa4f86c272a08aa83a760d374d7910d3ded/cerf/host/host_widget_registry.cpp#L98)

Prior research to revalidate against the target ROM:

- [ILP request, completion and width evidence](Research-ilp-research-20260907-protocol)
- [Climate status consumers and historical command inventory](Research-sync2-signal-semantics)
- [Non-GPS semantics and evidence limits](Research-ilp-research-20260907-non-gps-semantics-report)
- [GPS signal behavior](sync2-gps-signals)

Implementation gates remain: exact command-to-status semantics, failure status and mixed-batch behavior, retransmission semantics for relative commands, the state-format migration choice, and any claimed physical ECU boundaries. These are bounded tasks in steps 1–2, not permission to guess behavior.

## Implementation checkpoint — 2026-09-13

Code commit [19194063](https://github.com/cavenderbi/cerf/commit/19194063) fixes receive truncation, incomplete RLE literal acceptance, and checksum/trailer handling. It deliberately preserves the existing watchdog publication and channel dispatch. It does **not** implement command execution or the component split.

The production-method replay reproduced these failures before the change:

| Check | Before | After |
| --- | --- | --- |
| 63-byte Set payload | 62 application bytes | 63 exact bytes |
| 10-byte registration payload | 13 bytes, including trailer | 10 exact bytes |
| Truncated literal | Acknowledged, then unexpected-channel fatal | No ACK or dispatch |
| Corrupt checksum | Acknowledged and dispatched | No ACK or dispatch |
| Deterministic corpus | 24,610 failures across 24,612 cases | Zero failures |

The full build passed with 12 targets successful. A disposable NAND boot reached `Climate CGEA12: climateStateInitialization` at host log time 41.064390 seconds, then completed a normal shutdown at approximately 141.7 seconds. This verifies boot continuity, not a temperature round trip. Computer Use was stopped with the physical Escape key before touchscreen acceptance checks were completed. The single approved temporary writable NAND copy was deleted after the process exited; the source NAND was not mounted for writing. SD and USB images were unmounted, and the ROM used a symbolic link.

### Additional verified command evidence

- `VNISending.dll` `433AACDC` sends driver setpoint SID `020001DD`, followed by `FE` as release. `433AADB0` sends front button SID `020001E5`; its pulse form follows the requested value with zero. `433AAEB8` and `433AAFE8` similarly release CGEA1.3 button requests to zero. Do not interpret releases as another adjustment.
- `FEClimate.dll` `40EBAF48` checks the lower temperature boundary before sending driver/passenger down codes `8`/`10`, and the upper boundary before sending up codes `7`/`9`. `40EBA8F4` returns upper endpoints `3C` or `AB`; `40EBA914` returns lower endpoints `1E` or `77`, selected from the current value's Celsius/Fahrenheit domain.
- The extracted Ford `Climate.swf`, `Plugins.ClimatePluginConst` and `Climate.Control.ClimateControl_CGEA_1_2`, explicitly map Dual to `6`, Auto to `13`, A/C to `5`, Max A/C to `14`, recirculation to `15`, front/rear defrost to `16`/`17`, power to `18`, and MyTemp to `19`. Its front fan up/down codes are `11`/`12`. Rear temperature/fan requests use `1`/`2`; rear power/control/auto use `1`/`2`/`3` on the rear button signal. Seat heat/cool requests use driver `1`/`2` and passenger `3`/`4` on the seat command signal.
- There is a discrepancy to preserve in the evidence: the inspected native voice branch sends `6` for Auto, whereas the touchscreen labels `6` Dual. Do not assume that voice dispatch and touchscreen constants are interchangeable. Actual touchscreen request capture remains required.
- `ClimateBaseView` interprets seat statuses `0` as off, `1..3` as heat levels, `4..6` as cool levels, and `7` as disabled. A/C, recirculation and steering heat use `0` off, `1` on, `2` disabled. Front fan display levels are `1..7`; values `8..31` are invalid display levels. These observations establish status meaning, not an unevidenced physical controller's cycling or default state.
- `ipc.dll` `C093D258`, especially `C093D630..C093D6C0`, compares reliable RX sequence with expected sequence and its modulo-128 predecessor. A duplicate is acknowledged without normal data delivery; only the expected sequence reaches delivery. `C093B890` increments the expected sequence only when requested. These are the sources for future retry suppression.
- `ipc_ilprot.dll` `C08DC334` copies the completion status to the waiting slot; `C08DD9A0` fails the Set call when that byte is nonzero. No named physical rejection byte has been established. The approved generic byte `1` is CERF policy only.

Analyzed binary SHA-256 hashes:

| Binary | SHA-256 |
| --- | --- |
| IPCMP.dll | `9f2875681d50c637fb10eced818acb18c34b59b6bd9af6aad6c8c81bcd9cc8af` |
| ipc.dll, base C0930000 | `80455c2532f2b8ea95fdc7f37d97cf54f1c289548380a628e39c401abf1aa537` |
| VNISending.dll | `24e5a06ba126509a93aca8fa6518e2e158243c19a7594950f5b00c0623f792b3` |
| FEClimate.dll | `96b2d536ecea951010353020febb2cb83b823f49cc481efdf40fa9526e836c3d` |
| VNIClimateSvc.dll | `54d11c7e31d4a16e09849db8a52d1711d2bb0fa5cfbfb20e9a6d7b059cc7b82d` |
| Ford Climate.swf, extracted restore payload | `062e83c69ecf9b0d98cc28ad795b7d242bcebe7c1ec72fcb9f99b5ef1c0eabe0` |

SWF inspection used the official [JPEXS 26.2.1 release](https://github.com/jindrapetrik/jpexs-decompiler/releases/tag/version26.2.1), exporting ActionScript for research only. No decompiler or guest source is incorporated into CERF. The extracted skin's correspondence to the running NAND still needs exact-file verification before treating all its semantics as runtime-proven.

### Remaining work

Implement the ILP channel boundary, complete width lookup and all-or-nothing parse validation, explicit outcomes and accounting, duplicate suppression, climate state and supported operations, immediate status feedback, separate GPS/ambient owners and widgets, and widget-independent serialization with a deliberate state version bump. Complete the acceptance matrix above. A prepared but unwired channel extraction was removed from the production working tree at this checkpoint; no empty component service was committed.

## Component implementation — 2026-09-13

Implementation commit: `3e304d8e` on `sync2-ilp-signals`.

The split now has independent climate, GPS and ambient-temperature state owners, plus separate **Climate**, **GPS**, **Outside temperature**, and read-only **ILP diagnostics** widgets. The previous Vehicle signals widget is removed. These are software responsibility boundaries, not an assertion about the number of physical ECUs in a Ford vehicle.

The climate owner commits a complete candidate state only after every request in a Set batch succeeds. A malformed suffix, unsupported command, invalid value, or unavailable relative-operation prerequisite rejects the entire batch without changing the prefix. This atomic rejection is CERF policy: guest completion exposes one result per transaction, and no hardware partial-commit rule has been established. Completion failure byte `1` remains explicitly emulator-defined. A transport ACK acknowledges receipt; successful ILP completion follows validation and execution; subscribed state follows completion on the same command path.

The ILP channel owns requests, TX sequence, watchdog publication scheduling and outcome counters. The signal service retains encoded reads, subscriptions, TIDs and pending work. Only the projection writes encoded status values. Widgets read coherent component snapshots and submit changes while the existing JIT runner is paused and the emulation freeze guard is held. No new timer, worker or event bus is introduced. Revision-based widget refresh detects value changes even when the number of available fields stays constant.

### Implemented CGEA 1.2 commands

All IDs below are hexadecimal. They use the full descriptor-width lookup; the listed climate command fields are one byte. Zero is a release for the button families and does not repeat an operation. Absolute rear fan zero is a real setting, not a release.

| Request SID | Operation | Resulting state |
| --- | --- | --- |
| `020001DD` | Absolute driver temperature `01..B4`; `FE` release | Driver status `020001BE`; clears driver override `020001DB`. Passenger `020001BD` follows when Dual is known off. |
| `020001E5`, values 7/8 | Driver warmer/cooler | Same setpoint/override/dual behavior; LO/HI saturation in the current encoded unit domain. |
| `020001E5`, values 9/10 | Passenger warmer/cooler | Passenger status `020001BD`; requires an available setpoint. |
| `020001E5`, values 11/12 | Front fan increase/decrease | `020001C8`, bounded 0–7; clears `020001DA` override. |
| `020001E5`, values 1–4 | Panel, panel/floor, floor, floor/windshield | Selects the corresponding `02000200`, `020001FF`, `020001FE`, `020001FD` indicator and clears the other three; clears Auto and Auto-airflow indicators. |
| `020001E5`, values 5/6/13–18 | A/C, Dual, Auto, Max A/C, recirculation, front defrost, rear defrost, power | Toggles their modeled indicators. Auto also updates Auto-fan and Auto-airflow. Disabling Dual copies the available driver setting to passenger. |
| `020001DE`, values 1–4 | Driver heat/cool, passenger heat/cool | Seat statuses `020001E9` / `020001E8`: high, medium, low, off; switching heat/cool starts at high. Unavailable/disabled status rejects the request. |
| `020001DC`, value 1 | Steering heat button | Toggles `020001EA` when status is known and enabled. |
| `020001E0`, values 1/2 | Rear temperature increase/decrease | Adjusts available rear-left setpoint `020001BC`. |
| `020001E2`, values 1/2 | Rear fan increase/decrease | Adjusts `020001F1`, bounded 0–7. |
| `020001E3`, values 1/2/3 | Rear power, rear controls, rear Auto | Toggles `020001F0`, `02000201`, `020001F3`. |
| `020001E4`, values 0–7 | Absolute rear fan bars | Sets `020001F1`. |

Temperature encodings and limits come from FEClimate.dll `40EBABCC`, `40EBA8F4`, `40EBA914`; front relative directions also appear in `40EBAF48`. The native front-button wrapper is `40EB6D9C`. Request SID dispatch comes from VNISending.dll `433AACDC`, `433AADB0`, `433A57A4`, and `433A58FC..433A5A50`. Status/property binding comes from VNIClimateSvc.dll `C15366B0` and FEClimate.dll `40EB7C28` / `40EB9930`.

The extracted Climate.swf `Plugins.ClimatePluginConst`, `ClimateControl_CGEA_1_2.SendEvents`, and `ClimateBaseView` establish touchscreen button values, releases and status levels. The [2010 Lincoln MKS manual, printed p.141](https://www.fordservicecontent.com/Ford_Content/catalog/owner_guides/10mksog1e.pdf) supplies the three-level heated/cooled-seat cycle. The [2013 Flex manual, printed pp.156–157 and 519–520](https://www.fordservicecontent.com/Ford_Content/catalog/owner_guides/13flxom1e.pdf) describes shared driver/passenger temperature and the touchscreen airflow selections. These owner manuals do not establish every physical VMCU interlock or response timing.

### Availability, host controls and explicit limitations

Fresh climate-controller startup automatically applies the CERF comfort scenario described under [Automatic climate initialization](#automatic-climate-initialization). All four temperature setpoints start at 21 °C, power is on, and front fan is 1. The host menu can reapply it with **Reset climate: all zones 21 °C, power on**. Restored state and explicit unavailable values remain authoritative. These are emulator scenario defaults, not discovered vehicle power-on values.

All previously exposed climate status values remain editable through the owning component. Menus provide meaningful temperature, button, seat and fan choices; **Raw status override** retains the descriptor's full raw domain. Rear-right temperature remains labelled raw because its display conversion was not established by the same formatter path. Raw settings change the component itself rather than creating a parallel ILP authority; later accepted commands can replace those values. Setting the Auto field also sets its two companion Auto indicators. Driver and fan overrides remain explicit fields; accepted guest driver/fan changes clear them.

MyTemp is exposed as an indicator, not a fabricated stored-temperature implementation. Incoming MyTemp recall/hold, front-button variants 20–22, manual rear-temperature request `020001E1`, CGEA 1.3 command IDs, and other vehicle domains are unsupported and fail explicitly. The native voice dispatch and extracted skin have unresolved Auto/Dual mapping differences; this implementation follows the CGEA 1.2 touchscreen constants and does not claim full voice-command validation. The skin-to-running-NAND identity remains unverified as recorded in the earlier checkpoint.

Mode commands currently update modeled control indicators; automatic fan regulation, engine-dependent seat interlocks, coupled Max A/C/defrost actuator changes and thermal dynamics are not modeled. Unknown or disabled prerequisites are not silently converted to a guessed previous setting.

GPS now initializes automatically to the former Ford Glass House headquarters, supports static coordinate editing, and follows host UTC as described under [Automatic Location and coordinate control](#automatic-location-and-coordinate-control). The existing south heading, tracking fields and composite groups remain in use with watchdog refresh. Ambient temperature preserves the existing presets and distinguishes not reported, reported invalid, and a valid zero. Stopping one source does not reset another. Stopping reporting does not synthesize an undocumented withdrawal packet: guest caches follow their existing expiry behavior.

### Parsing, diagnostics and persistence

Descriptor lookup now covers all 1,294 descriptors from SyncGen2.bcf sections 1/3/5 (43/122/1,129 entries; arrays at file offsets `A4`, `21C`, `630`). Widths derive from descriptor bits 26–31 plus one; descriptor knowledge does not imply command support. The source BCF SHA-256 is `74f5105b36f4791ee23e1306429e3c3ad5e56df5159f0ec58925ecd0364acb8c`.

Set decoding validates the complete header, 63-byte limit, count, every identifier and 1–8-byte value, and exact end-of-payload before dispatch. Values retain all 64 bits. Known-width unsupported records remain decoded, including later records; unknown widths reject the transaction at the exact offset. `ipc_ilprot.dll C08DD274` defines the builder; `C08DC334` / `C08DD9A0` establish completion handling. Counters distinguish accepted, unsupported, invalid and unavailable Set transactions; the malformed counter also covers malformed non-Set ILP packets. Mapped-write diagnostic text is capped, but execution and counters continue; unmapped IDs remain logged with their real values.

Reliable receive state now tracks the next expected seven-bit sequence per channel. Duplicate or out-of-order frames receive the current expected-sequence ACK without executing their payload. Sequence wrap follows `ipc.dll C093D258` / `C093B890`. An oversized frame is discarded through its next delimiter, not restarted at an arbitrary suffix.

The VMCU endpoint now serializes ILP and all three components once, independently of widget registration or display names. Subscriptions, pending values, TX/RX sequences, watchdog count, and partial/discarded-frame state are included. Widgets serialize only units preferences. State image format is deliberately bumped from 18 to **19**, using the existing incompatible-version rejection. There is no legacy importer; old snapshots must be replaced. Projection is rebuilt from restored components on the next event, which may conservatively republish restored values.

### Validation and handoff

Run `./build.ps1` for the normal build. Run `./tools/sync2_component_check.ps1` for the focused check; it extracts the actual production declarations and method bodies into an ignored temporary compilation unit, with memory-backed state and fake UART/runner adapters. It adds no production test hooks or runtime dependencies.

The normal build passes: **12 succeeded, 0 failed**. The focused check passes **1,294 descriptor round trips and 4,102 codec cases**, plus maximum-size Set payloads, truncated/trailing/unknown-width input, atomic mixed-batch rejection, temperature endpoints, seat cycles, TID-preserving completions, multiple subscribers, reads after writes, immediate feedback without watchdog, execution beyond the log cap, duplicate/out-of-order/wrapped sequences, GPS composite publication, saved component/subscription/pending/partial-frame state, and independent component resets.

These checks do not replace guest acceptance. The user is handling touchscreen testing. Still pending: visible temperature round trip, every control on the actual skin, voice mappings, measured guest feedback latency, full emulator snapshot/resume, and navigation/ambient runtime regression. No additional emulator boot, NAND copy, or disk-image modification was performed for this split handoff.

## State-aware widget icons

Implementation commit: `89ee78f4` on `sync2-ilp-signals`.

The component widgets now load the authored SVG artwork through CERF's existing compiled ICO resources and `HostIconCache`, replacing the old circle/chip placeholders. Each resource contains independently rendered 16/20/24/32/48/64/256-pixel images. The art follows the existing `board.svg`, `microphone.svg` and `sd_map.svg` palette and outlines. The GPS signal arcs are rotated **90 degrees clockwise**, in both available and unavailable variants, so they radiate outward from the satellite.

| Component | Display rule |
| --- | --- |
| Climate | Neutral metallic fan when power is known on; blue fan when power is on and A/C or Max A/C is enabled; muted fan when power is off; slash when power is unreported. Off/unknown power takes priority over any retained A/C value. |
| GPS | Blue/gold satellite with solid arcs when a fix is present; muted satellite with dashed arcs when no fix is reported. |
| Outside temperature | Blue liquid below 0 Celsius, neutral liquid at exactly 0 Celsius, warm liquid above 0 Celsius. Invalid reading uses an empty thermometer and question-mark badge; not reported uses an empty thermometer with a slash. |
| ILP diagnostics | Linked chips with CERF's existing RX/TX activity indicators. An amber exclamation badge appears after an unsupported, invalid, unavailable or malformed request and remains until dismissed. |

These are **presentation policies**, not new firmware semantics. In particular, blue climate means **A/C enabled**, as the tooltip states; it does not prove that a compressor is actively cooling. The model has no physical heating-output state, so the widget does not infer an orange heating icon from a requested temperature. The thermometer's zero-Celsius palette boundary is a display convention; its drawn liquid height is symbolic, not a second numeric gauge. Invalid, unreported and a valid zero remain distinct.

The ILP channel now exposes received/sent message counters in addition to its existing outcome counters. Receipt increments for every payload delivered to the ILP channel, including non-Set requests and malformed input. Sent counts increment after UART enqueue of ILP replies/indications. The widget observes those counters from its existing UI poll and uses `HostWidget::MarkRx` / `MarkTx`; it introduces no timer, worker or protocol-to-widget dependency. CERF's existing activity dots are red for RX and green for TX, and fade through the status bar's normal polling mechanism. Transport ACKs and duplicate frames suppressed before ILP dispatch do not count as new ILP messages.

**Dismiss rejection indicator** acknowledges the failures visible when the menu was built. It clears only the badge, preserving every diagnostic counter. A later rejection lights the badge again, including one that arrives while the menu is open. Diagnostic counters and dismissal are process-lifetime UI information; hardware snapshot layout remains version 19. Existing component revisions continue to trigger icon and tooltip refresh after guest requests, host controls and restore.

Validation: normal build **12 succeeded, 0 failed**; the focused production-method check passes, including the real climate/ambient icon selectors and ILP message counters. All **13 resources** were inspected in the built `cerf.exe` and each contains **7 image sizes**. SVGs were visually reviewed at enlarged and native 16/24-pixel sizes on light and dark backgrounds. Runtime touchscreen testing remains with the user.

Implementation references: `cerf/host/host_icon_cache.cpp`, `cerf/host/host_widget.cpp`, `cerf/host/host_status_bar.cpp`, `tools/make_icons.py`, and the climate/GPS/ambient snapshots and ILP outcomes described above. Art-source references are also retained in the SVG comments; the state-selector comments link to this presentation policy.

## Automatic climate initialization

The September 13, 2026 run (`tmp/ilp_gps_final.log`) decoded eight recognized requests that failed with `Unavailable`: fan up/down, front/rear defrost, steering heat, and three power toggles. Requiring a manual preset before ordinary touchscreen use left those controls ineffective on a fresh controller.

The controller now calls its existing `SetComfortPreset()` from `OnReady()`. CERF's `CerfEmulator::Get` / `TryGet` call `Service::EnsureReady` before returning a service; that lifecycle runs `OnReady` once. Thus the initial scenario is ready before the first climate projection or command, without widget ownership, a new initialization flag, or command-time retries.

The automatic scenario establishes all four front/rear temperature setpoints at 21 °C, climate power on, and front blower level 1. Other existing preset control fields are zero/off, including rear power and rear fan. Driver-temperature and blower overrides remain unavailable. Known rear setpoints do not imply that rear heating is powered on. These values are an explicit CERF simulation policy, not a claim about a physical vehicle's startup state.

The manual preset uses the same values and is labeled **Reset climate: all zones 21 °C, power on**. Restore still loads every saved value and availability bit after service readiness. A cleared or partially unavailable snapshot therefore stays cleared or partially unavailable. An explicit host clear is also preserved; reads, projections and later commands do not silently initialize it again. The snapshot layout remains unchanged.

Sources: the observed run above; `cerf/core/service.h` (`EnsureReady`); `cerf/core/cerf_emulator.h` (`Get`, `TryGet`); `ford_sync2_ilp_channel.cpp` (`RestoreState`); the existing comfort preset and its `EA5T-14D544-BA.sec`, `FEClimate.dll sub_40EBABCC` Celsius-encoding citation. The default selections are CERF policy.

The focused production-method check verifies startup setpoints and their ILP projection, the previously unavailable button operations, rear temperature adjustment, and restoration of explicitly unavailable state over initialized state. Runtime touchscreen acceptance remains with the user.

Implementation commit: `2b80c476`. Normal build: **12 succeeded, 0 failed**. The focused check passes **1,294 descriptor round trips and 4,102 codec cases**, plus the startup/restore assertions above. Its new test extension remains local and is excluded from the production commit.

## Automatic Location and coordinate control

Location now initializes at service readiness to the existing Ford Glass House position (42.3154100, -83.2104400), the former headquarters at **One American Road, Dearborn**. The starting location is an explicit CERF scenario. The icon and menu are labeled **Location**. The menu offers **Edit latitude / longitude...**, **Reset to Ford Glass House, One American Road**, and **Stop reporting GPS**.

The native coordinate dialog accepts decimal degrees with a period, using negative latitude for south and negative longitude for west. Apply changes both coordinates together through the existing pause/freeze/publication path; Cancel leaves them unchanged. Applying coordinates also resumes reporting after an explicit stop. The reset checkmark is shown only for the actual headquarters coordinates, and the tooltip displays the actual coordinates and UTC time instead of a fixed Dearborn description. No map, network access, geocoding or movement simulation is introduced.

Coordinates retain seven decimal places in the component. The guest protocol transmits whole degrees plus minutes in ten-thousandths; its validator supports degrees -89..89 and -179..179 with minutes below 60. Exact latitude endpoints +/-90 and longitude endpoints +/-180 therefore cannot be entered. Non-finite numbers, out-of-range values and rounded values that reach these endpoints are rejected without changing the position. The existing fixed hemisphere fields now follow the selected coordinate signs, including positions within one degree of the equator or prime meridian.

GPS date/time follows the host **UTC system clock**, refreshed through the existing projection/watchdog path and the widget's existing UI polling. Host clock corrections are reflected; no new timer or worker is added. Clock refresh never creates a stopped GPS fix. Restoring a snapshot preserves its coordinates and reporting state; a reported fix immediately receives current host UTC instead of replaying its old timestamp. An explicitly stopped fix remains stopped. The original combined implementation retained state format 19. The subsequent independent-device split uses format 20 with a keyed, versioned GPS payload; formats 18/19 are rejected. The renamed widget has no private snapshot payload. See [the split results](SYNC-2-ILP-split-PR-descriptions).

### Evidence and verification

- Address: Ford's [The Many Homes of Ford on the American Road](https://www.fromtheroad.ford.com/us/en/articles/2025/the-many-homes-of-ford-on-the-american-road). The existing location cites [OpenStreetMap way 59150914](https://www.openstreetmap.org/way/59150914).
- Coordinate fields, ranges, zero-degree hemisphere handling and publication: `EA5T-14D544-BA.sec`, `VNIGeneralSvc.dll sub_C1598F60`; decimal-coordinate consumer `GPS.dll sub_414C3B54`. Date/time encoding remains from `VNIGeneralSvc.dll sub_C1597CEC` and `sub_C15980E0`. Heading/tracking remains from `sub_C1598504`.
- Native UI: [Win32 dialog-box documentation](https://learn.microsoft.com/windows/win32/dlgbox/using-dialog-boxes), CERF's existing `CompactFlashMenu` dialog behavior, `HostDarkMode::ApplyToDialog`, and `FordSync2IlpChannel::ApplyHostChange`.
- Focused checks pass 1,294 descriptor round trips and 4,102 codec cases, plus GPS startup, system UTC, coordinate bounds, NaN/infinity rejection, custom-location restore and preservation of stopped state.
- Ten coordinate pairs from the production projection pass through the original guest `VNIGeneralSvc.dll` and `GPS.dll` functions under Unicorn, covering all hemispheres, zero, crossings close to zero, and values near the coordinate limits. Both guest modules are hash checked by the local verification harness. Latitude/longitude decode within 0.000002 degrees of the selected values.
- Normal build passes: **12 succeeded, 0 failed**. Test/probe changes stay local and are not committed. No emulator run or image modifications were performed; touchscreen and full navigation acceptance remain with the user. The earlier runtime longitude discrepancy has not been retested end to end.

Implementation commit: `44ed63a0` on `sync2-ilp-signals`.
