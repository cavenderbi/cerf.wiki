# SYNC 2 entertainment ILP gaps after clean playback

Investigation: 2026-09-14. Audio playback is now audibly clean after the scalar VDUP correction. These ILP gaps concern the simulated vehicle modules around entertainment, rather than the PCM decoder.

## Evidence and scope

The current `tmp/ilp_gps_final.log` was being written and had replaced the earlier hum run. A read-only snapshot was retained as `tmp/audio-hum-re/ilp-entertainment-observed.log`, SHA-256 `ed99e1f3f267a6759dde555bd47f1efc23d62d38262b026f9f2d7555c91311ea`, ending at host t+266.081893. It contains 550 unmapped records across 110 signal IDs, 421 unsupported transactions, and four accepted transactions. Counts describe this snapshot only; a transaction may contain several records.

Code was inspected at integration commit `96f8ce40`. `FordSync2IlpChannel::HandleSet` identifies an owning simulated device for every record. A missing owner, duplicate owner, missing apply callback, or batch spanning owners makes the transaction unsupported. Result enum 3 is Unsupported. `Complete` sends a failure reply; the guest subsequently logs `CVNISignalSender: SendSignals() failed (13)`. Thus the repeated failures are not unanswered transport packets. The semantic receivers are absent.

The entertainment device currently owns only `0x0200007E`–`0x02000081`, the four audio-resource arbitration request fields. Its response composite is `0x02000092`–`0x0200009A`. Supporting arbitration does not implement the radio, satellite tuner, audio settings, media-status consumer, telephone-status consumer, or navigation repeater.

## Confirmed high-frequency signals

Names below were verified in the extracted EA5T `VNISending.dll` exports and ARM disassembly. Widths come from the BCF-derived `kAssociation2Bits` table at the inspected commit, indexed by SigID minus `0x02000000`.

| Signal | Snapshot count | Width | Verified sender / meaning |
| --- | ---: | ---: | --- |
| `0x02000212` | 225 | 16 bits | `Media_Player_Server_Interface::TrackPlaytime_St`, entry `433A863C`, literal load `433A8648` |
| `0x02000174` | 81 | 1 bit | `Navigation_Repeater_Interface::RouteActive_St`, ID constructed at `433A7C10` |
| `0x0200003B` | 53 | 8 bits | First argument of `SDARS_Interface::CurrentCatList_Rq`, entry `433AEF48`, ID at `433AEF70` |
| `0x0200003A` | 53 | 8 bits | Second argument of the same `CurrentCatList_Rq`, ID at `433AEF90` |
| `0x0200003D` | 7 | 1 bit | `SDARS_Interface::GetESN_Rq`, entry `433A6378`, ID at `433A6388` |

The media-status family also includes:

| Signal | Width | Verified sender |
| --- | ---: | --- |
| `0x02000213` | 16 bits | `TotalPlaytime_St`, entry `433A8604`, ID loaded at `433A8610` |
| `0x02000214` | 16 bits | `NumberOfTracks_St`, entry `433A85CC`, ID constructed at `433A85DC` |
| `0x02000215` | 32 bits | `ActiveTrackNum1_St`, entry `433A8594`, ID loaded at `433A85A0` |

Each media-status export passes its input, sign extension, and the signal ID to sender helper `433A4E14`; the helper calls `433B283C`. These are guest-to-vehicle reports, not commands asking CERF to play a song. Their 32-bit API parameter does not override the individual wire widths. Preserve the full 32-bit track-number representation, including possible sentinel values, until their meanings are traced.

`CurrentCatList_Rq` saves the two arguments in R4/R5, appends `0x3B` with R4 at `433AEF84`, appends `0x3A` with R5 at `433AEF9C`, and submits the collection at `433AEFA8`. Handle the pair as one transaction. The argument names, category-list response format, completion condition, and retry policy are not established by this sender trace. Do not label them request/ack toggles or suppress retries merely by accepting the packet.

## Other observed families

Verified direct sender names and earlier traces identify these additional gaps:

- Audio controls: balance `0x8B`, bass `0x8D`, treble `0x8C`, fade `0x8A`, speed-compensated volume `0x89`, volume `0x91`, shaker `0x8F`, surround upmix `0xF5`, audio demo `0xF3`, and visualizer `0xF4`, all in association `0x02000000`. These require defined AHU/DSP behavior and corresponding reported state; transport success alone does not implement the setting.
- AM/FM, CD, and SDARS: station/preset selection, seek, repeat/shuffle, disc information, category lists, and ESN requests. These belong to the relevant source device, not to the resource-arbitration state machine.
- Diagnostics: `0x020000F1`, `0x020000EF`, `0x020000F2` are the bezel diagnostic state/operation/module tuple from `VNISending!433ACC14`, as previously traced. They are not entertainment-on.
- Phone reports: `0x02000128`–`0x0200012F` cover phone, Bluetooth/network, microphone mute, battery, signal strength, default phone, and new SMS status. These are distinct from passing Bluetooth hardware through to the guest.
- Navigation: route-active and waypoint/error/time/distance reports belong to the navigation repeater.
- Non-entertainment traffic includes ambient lighting, vehicle display units/language, rain sensor, stability-control/hill-start settings, rear-camera distance bars, illumination, and charge-port lighting. The unmapped inventory is not exclusively entertainment.

An automated exported-function/literal scan is retained in `tmp/audio-hum-re/ilp_inventory.py` and `ilp-inventory.json` as candidate discovery only. It can attribute an unexported body to the preceding export, miss callee-saved constants across calls, or identify incidental constants. Only manually verified mappings are authoritative above. These scripts are raw investigation artifacts, not shipped code.

## Targeted implementation order

1. **Media-status receiver:** four explicit fields `0x02000212`–`0x02000215`, owned by a vehicle-facing media-status endpoint. Retain latest reports with validity, preserve wire widths and sentinel representations, and persist through the existing versioned device state boundary. Validate an entire write batch before changing state. Accept these reports without echoing them back as vehicle commands or altering decoder/host-audio settings. A diagnostic view should make the retained values observable. Verify during play, pause, skip, and state restore.
2. **Audio settings:** trace each request's matching inbound status field and value encoding, then implement a small coherent set such as volume/balance/fade. Confirm where gain belongs before touching PCM; avoid applying gain twice if the guest already performs it.
3. **SDARS capability and request completion:** trace the receiving VNI service and HMI consumer for the category-list pair and ESN request. Establish a truthful absent/unavailable or empty-list response and its completion sequence before adding a tuner backend. Acknowledge plus no result could leave exactly the same retry loop.
4. **Separate status consumers:** navigation and phone reports should be distinct owners. Bezel diagnostics and physical vehicle settings require their own contracts.

The transport deliberately rejects batches spanning owners. Before registering any new owner, inspect observed batches and guest grouping so a new ownership split does not reject a formerly coherent transaction. Do not broaden ownership to a whole numeric range or blanket-accept all known-width writes.

This pass establishes the sender identities and implementation boundaries; it does not claim complete SDARS response semantics. No behavior change was made during this research. The root worktree changed concurrently during inspection, so code conclusions are pinned to the commit above.

## Implemented media-status widget

`sync2-entertainment` commit `294b7dfc` adds the independent `media_status` endpoint and a music-note status-bar/Actions widget. Integration cherry-pick: `9afc8361`. The endpoint owns only `0x02000212`–`0x02000215`; it accepts validated batches atomically, retains the reported values and per-field validity, and persists them through device snapshot version 1. It does not publish these outgoing reports back to SYNC or modify PCM playback. The three 16-bit fields and full 32-bit track number are preserved without invented sentinel meanings.

The widget uses three distinct music-note icons: gray with a clock while no reports have arrived, amber with a partial badge when some fields are known, and green with a check when all four have been received. CERF's normal receive-activity flash indicates arriving reports, including repeats. The menu and tooltip expose the latest track number/count and playtime values. Playtime remains in the guest's reported representation; this sender trace does not establish a conversion. There is no invented playing/paused state or timeout-based inference: these four signals contain no explicit playback-state flag. Values mean latest reported state, not freshness or active sound output.

`tools/check_sync2_entertainment.py` now exercises the real receiver and channel together with the existing arbitration tests. It verifies waiting/partial/received icon selection, unknown-field display, duplicate/mixed-owner rejection without partial mutation, full-width values, redraw detection, persistence, and invalid snapshot masks. These checks passed, and the new production source compiled under MSVC 14.44. The icon SVGs were rendered with CERF's existing resvg pipeline into all seven ICO sizes and visually inspected.

The integration build completed successfully: 12 succeeded, zero failed. The executable includes the widget and its resources; no end-to-end guest playback test of the widget was run in this pass.

## Compact USB progress view

`sync2-entertainment` commit `d92b01cd` (integration `96b48300`) replaces the detailed menu presentation with a small read-only USB popover: a source label, elapsed/total time, and a native progress bar. Clicking the music note opens it; it refreshes from received reports every 250 ms and dismisses on focus loss or Escape. The context menu and tooltip also show decoded times. USB is the explicitly scoped source for now, not inferred from the APIM arbitration source. Playing/paused remains unreported rather than guessed.

Timing is decoded as reported value minus 100 for both fields. The log paired positions 34 through 58 with values 134 through 158 in all 25 observations; the user identified the active Higher Power recording as 5:08 (308 seconds), matching duration report 408. Thus 158/408 is displayed as 0:58 / 5:08. Missing reports and values below 100 display --:--; zero duration has an empty bar, and progress above duration is clamped to a full bar. Raw reports remain unchanged in persistent state.

The updated receiver/UI-model regression passed, covering conversion, unknown values, zero duration, clamping, full-width persistence, and the prior channel validations. The native popup compiled and the integration executable linked successfully. Computer Use timed out awaiting app approval for the standalone visual preview, so the popup layout and focus dismissal have not been visually verified in this pass.
