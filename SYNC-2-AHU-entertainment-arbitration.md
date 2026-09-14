# SYNC 2 AHU entertainment arbitration: completed static traces

The guest-side protocol is now understood well enough to implement a small, stateful front-entertainment AHU peer on `sync2-ilp-signals`. This is a completed static trace of that implementation scope, not an end-to-end tested fix or a complete recreation of a physical radio. The remaining work is implementation and guest validation. Rear audio, competing telephone/navigation/emergency priorities, and physical AHU scheduling policy are outside the first implementation.

This page supersedes the unresolved audio-field and restore-order questions in [the original investigation](SYNC-2-maintenance-startup-and-audio-activation). It does not change the maintenance-screen or VMCU power-byte findings there. Dates: 2026-09-13 local / 2026-09-14 UTC.

## What was missing

The guest sends `AudioRequest_Rq`, including operation 5 (`Getallresourceupdates`), and expects both arbitration replies and resource-status notifications from an AHU. CERF's ILP branch handles climate writes but rejects these audio fields. Consequently RAC never obtains the resource information needed to finish restore; repeated UI entertainment-on requests reach its `PoweringUp` handler.

`0x020000EF` is diagnostic operation, not entertainment-on. Entertainment activation is a controller/restore/arbitration sequence, not a single boolean signal to acknowledge.

## Wire fields and grouping

All numeric values below are decimal unless prefixed with `0x`. Signal IDs are hexadecimal.

| Request signal | Meaning |
| --- | --- |
| 0x02000081 | Operation |
| 0x02000080 | Requester system |
| 0x0200007F | Audio source |
| 0x0200007E | Requester priority |

`VNISending!0x433AE050` builds these four records together. The initial query is operation 5, system 0, source 12, priority 14. Its helper receives the enum value and sign extension; this trace does not equate that request container's integer representation with the incoming response record's one-byte value.

| Response signal | Meaning |
| --- | --- |
| 0x02000092 | Resource-update priority |
| 0x02000093 | Resource-update source |
| 0x02000094 | Resource-update system |
| 0x02000095 | Resource-update status |
| 0x02000096 | Arbitration-reply priority |
| 0x02000097 | Arbitration-reply source |
| 0x02000098 | Arbitration-reply system |
| 0x02000099 | Arbitration-reply operation |
| 0x0200009A | Reply selector |

Evidence: `VNIAudioSvc!0xC14E865C`, `0xC14E834C`; `RACService2!0x428B07B0`, `0x428BD144`, `0x428BD1F0`, `0x428A31D8`.

The receiving record has signal ID at +0, state at +4, a **one-byte value read at +8**, and grouping timestamp at +16. States 2, 3, and 4 are accepted by this listener. Nine accumulator slots begin at listener+0x2C0; count is +0x2E4. Timestamp changes or duplicate fields flush the previous accumulation. Receiving nine fields flushes immediately. A complete nine-field batch per logical reply is the straightforward implementation; emit unchanged neutral fields too, rather than suppressing them as unchanged state.

For an arbitration reply, set 0x92..0x95 to `[14,12,0,0]`. For a resource update, set 0x96..0x99 to `[14,12,0,0]`. The consumer logs nonneutral unused counterparts; these checks are diagnostic rather than a general rejection rule. Use one timestamp for all nine fields in each batch and preserve whole-batch order.

Selector 4 produces EVM event 28001 (`0x6D61`), four bytes `[94,93,92,95]`, expanded by RAC into `[system,source,priority,status]`.

Selectors 1–3 produce EVM event 28000 (`0x6D60`), five bytes `[9A,99,98,97,96]`, expanded by RAC into `[operation,system,source,priority,selector]`. **Operation precedes system.** Resource lookup uses `(system << 16) | (source << 8) | priority`; get-all and release-all have dedicated request objects.

Do not send Granted for source 12/NotReq: VNIAudioSvc rejects it unless priority is 13/ManualAudioMute. That exception is not a normal entertainment source.

## Enumerations

| Operation | Meaning |
| --- | --- |
| 0 | Inactive |
| 1 | Requestaudioresource |
| 2 | Releaseaudioresource |
| 3 | Releaseallaudioresouces (guest spelling) |
| 4 | Getresourceupdate |
| 5 | Getallresourceupdates |

| Selector 0x9A | Guest name |
| --- | --- |
| 0 | Inactive; no audio event emitted by this listener |
| 1 | RequestAccepted |
| 2 | RequestAcceptedWoCtrl |
| 3 | RequestDenied |
| 4 | RessourceUpdateStatus (guest spelling) |

| Resource status 0x95 | Meaning |
| --- | --- |
| 0 | NoResourceupdate |
| 1 | Deallocated |
| 2 | Allocated |
| 3 | Stacked |
| 4 | Granted |
| 5 | GrantedNoControlOfAudioSrc |

System 0 is Front; 1 is Rear. Evidence: enum functions `0x428BCF78`, `0x428BCFF4`, `0x428A0800`, and formatter `0x428BD144`.

| Source | Guest name | Priority | Guest name |
| --- | --- | --- | --- |
| 0 | AmfmRadio | 0 | EmergencyServ |
| 1 | FrontDisc | 1 | TelService |
| 2 | SDARS_DAB | 2 | AutoAnswer |
| 3 | InDashCdChanger | 3 | Ta |
| 4 | VoiceRecogniser | 4 | PttMutevoice |
| 5 | TelematicUnit | 5 | NavUserVoiceCmd |
| 6 | BluetoothPhone | 6 | NavSysVoiceCmd |
| 7 | RearDisc | 7 | Radio |
| 8 | APIM | 8 | Disc |
| 9 | FrontAuxInput | 9 | Alarm |
| 10 | Navigation | 10 | Ptynews |
| 11 | RearAux | 11 | Aux_ExtSource |
| 12 | NotReq | 12 | BT_BTNavAndTelMute/MobileNavAndTelMute |
| 13 | BTAudio | 13 | ManualAudioMute |
| 14 | USB | 14 | NotReq |
| 15 | iPod | — | — |

Names come from `0x42897DB0` and `0x42897EA0`, with pointer strings resolved in switch-case order. Do not assume that the presence of USB/BTAudio source enums means every guest media request uses those wire sources. `0x428B849C` maps many internal auxiliary resource IDs to AHU source 8/APIM; USB/Bluetooth selection within APIM remains a separate guest media function.

## Startup and readiness

`0x4289F160` and `0x4289F114` form the restore-stage driver. Return 0 waits; 1 advances; 2 finishes restore. Stage numbers are not execution order: the sequence is active (1), requested (4), power-mode policy (2), last source (3), then fallback.

1. `0x428B6730` sets restore stage 1 and requests all resource updates.
2. `0x428B6790` handles that stage's arbitration events. Internal event types 2 or 4 provide an active resource. Sources 0–3, or priority 11, qualify as entertainment. Other active sources cause a release-all before continuing. Failure to resolve the active resource locally falls back to source 0, priority 7 (`0x4289E7C0`). Internal event type 1 advances only with source 12 and priority 14. Denied/timeout events 7/8 advance only when their operation is 5.
3. `0x428B6FF0` checks `Audio.ActivateSystemResource` for a request-driven activation and resets that property to NotReq after reading it. `0x428B6EB0` accepts AM/FM 0 or SDARS 2 at priority 7, disc 1 at priority 8, or APIM 8 at priority 11 with auxiliary-resource validation. Invalid requests continue restore rather than manufacturing a source.
4. `0x428B70A4` applies the power-mode/last-activation policy. It can finish with activation disabled; automatic power-up must not always force entertainment on.
5. `0x428B6D10` tries the saved source, including auxiliary/disc readiness checks. If no usable choice remains, `0x4289F160` selects Front/AMFM/Radio = `[0,0,7]`.
6. Completion closes a pending auxiliary handle (`0x428B69FC`), resets the restore stage, and broadcasts the result through `0x4289EE28`. The PoweringUp completion adapter is **0x428B1C60**, present in the state table at 0x42884980. It passes result+0x3C to `0x428B6230`.
7. **0x428B6230 sets controller+0x1D to 1.** This is the readiness producer. Result+0x3D distinguishes an already-active resource from a source needing activation. Already active leads directly to Activated and publication of its source/priority; a usable selected source starts a resource request and publishes Activating; a disabled or failed selection leads to Deactivated.
8. `0x428B1B60` (PoweringUp) and `0x428B1160` (Activating) require readiness and arbitration event field 14 equal to 4/Granted before setting controller state 3/Activated and publishing active=true. An accepted command by itself does not satisfy this condition.

Controller states from `0x428B4424`: 1 Deactivated, 2 Activating, 3 Activated, 4 Deactivating, 5 PoweringUp, 6 PoweringDown, 7 EmergencyAssist, 8 Valet. These numbers differ from the activation publication values and the resource-state enum; never interchange them.

```mermaid
sequenceDiagram
    participant RAC as Guest RAC
    participant VNI as VNIAudioSvc / ILP
    participant AHU as CERF simulated AHU
    RAC->>AHU: Getallresourceupdates (5)
    AHU->>VNI: Accepted batch, echo query
    AHU->>VNI: Resource batch: current grant or empty marker
    VNI->>RAC: Typed arbitration / resource events
    RAC->>RAC: Restore active, requested, saved, or default source
    RAC->>RAC: Restore completion sets readiness
    opt A selected source needs activation
        RAC->>AHU: Requestaudioresource (1), selected tuple
        AHU->>VNI: Accepted batch, echo request
        AHU->>VNI: Granted resource batch for selected tuple
        VNI->>RAC: Granted arbitration status
        RAC->>RAC: Activated, active=true
    end
```

The diagram is an implementation sequence supported by the consumers, not a captured physical AHU exchange. Exact host delivery timing and callback interleavings still need a guest run.

## Acceptance, release, and failure semantics

`0x428A31D8` routes selector 1 to state callback +0x0C (accepted), 2 to +0x10 (accepted without control), and 3 to +0x14 (denied). It clears the arbitrator's pending byte +0x70 before invoking the callback. Requesting's accepted handler `0x428B762C` checks the reply operation against the pending operation and sets internal state RequestAccepted. Releasing's `0x428B7A0C` similarly sets ReleaseAccepted. Neither implies resource grant/deallocation.

Query/release-all state tables at 0x42885C98/0x42885CC8, registered by `0x428A3C54`, have accepted handlers `0x428B8354`/`0x428B8400`: both finish the request object's state, without inventing an active resource. Denied and timeout callbacks use separate paths. Thus acknowledge first, then report coherent resource state.

`0x428A3A54` maps resource statuses 1–5 to deallocated, allocated, stacked, granted, and granted-without-control handlers. **0x428A3914 recognizes source 12, priority 14, status 1 as the all-resources-released marker.** It deallocates orphaned resources through `0x428A365C` and, when pending byte +0x70 is clear, broadcasts all-resources-released through `0x428A1C7C`. This is a concrete reason to send the acceptance before the empty marker.

Entertainment-off while Activated calls `0x428B1524`, selects Deactivating in ordinary mode, and invokes `0x428B43A4` to release all and publish inactive. `0x428B19B4` finishes Deactivating on the all-resources-released callback. Power-mode off uses `0x428B15DC` and PoweringDown; emergency/valet modes have separate state branches. Entertainment-on from Deactivated calls `0x428B3E3C`, clears readiness, and starts request-driven restore.

For source replacement, the peer must report changes to the old resource as well as the new grant. RAC contains mitigations for an old grant left orphaned (`0x428A33A8`), but those are not a reason to omit truthful deallocation notifications. Full priority stacking policy is not inferred from enum names alone.

Denied replies must echo the actual operation/system/source/priority and leave the peer's resource state unchanged. Timeout is a guest timer path (`0x428A37F4`), not an invented wire selector. Test it by withholding a response. Do not use denied or timeout as the ordinary startup completion mechanism even though restore can recover from them.

## Concrete response recipes for the first peer

Each row below is **nine one-byte values ordered by signal 0x92 through 0x9A**. `P`, `S`, `Y`, and `O` mean request priority, source, system, and operation.

| Purpose | Nine-field values |
| --- | --- |
| Accept request | `[14,12,0,0, P,S,Y,O,1]` |
| Deny unsupported request | `[14,12,0,0, P,S,Y,O,3]` |
| Report granted tuple | `[P,S,Y,4, 14,12,0,0,4]` |
| Report deallocated tuple | `[P,S,Y,1, 14,12,0,0,4]` |
| Report no front resources | `[14,12,0,1, 14,12,0,0,4]` |

A lean initial peer starts with no allocated resource. On operation 5, accept then report current resources, or the empty marker. On operation 1 for a supported front-entertainment tuple, accept, update its state, report any replaced tuple's deallocation, and report the new grant. On operation 2, accept and deallocate the matching resource; if none remain, report the empty marker. On operation 3, accept, clear resource state, and report the empty marker. Operation 4 reports the addressed resource's actual status. Operation 0 is inactive and must not activate entertainment. Unsupported scenarios get a denial rather than a fabricated grant.

These are **proposed CERF behaviors grounded in the traced contract**, not claims that all real AHUs use exactly this notification count or order. Matching and repeat-request semantics must be made explicit in implementation, including an already-deallocated release and a query for an unallocated tuple. Only valid, supported tuples should be accepted.

## Implementation boundary and validation

Branch from `sync2-ilp-signals` (observed HEAD 44ed63a0). The audio work does not require the automatic-ignition branch wholesale. The independent steady-running VMCU correction to 0xA4 must be present for a meaningful normal-power guest test. Put the peer behind the existing ILP dispatcher and notification path; do not patch guest readiness or activation state.

Persist the simulated resource tuple with CERF saved state so resumed guest and peer agree. Reset it for an actual cold session. Audio signal handling does not require image matching or an image clone.

Validation still required after implementation:

- Four request fields complete successfully; responses arrive as complete timestamp-coherent batches and produce both EVM event types with the documented byte order.
- An initially empty peer allows restore to finish without the no-AHU retry loop; a restored active peer reports its actual grant without resetting entertainment.
- On/off/on reaches Activated/Deactivated/Activated, with the readiness flag produced by guest restore and no repeated PoweringUp activation trap.
- Source changes deallocate the old tuple and grant the selected tuple; APIM media routing is tested separately from arbitration success.
- Repeated queries/requests, missing fields, denied requests, and a withheld reply exercise their distinct paths without contradictory grants.
- Saved-state resume retains agreement; a cold boot is tested independently. Audible audio is not established merely by an Activated UI.

No production audio code changed and no guest was run for this static follow-up. Physical priority policy, rear-system behavior, disc/auxiliary hardware readiness, and exact runtime scheduling remain outside the proven first-peer scope. They are not prerequisites for starting the bounded front-entertainment implementation.

## Reproduction and evidence index

Ghidra 12.1.2, existing `audio.gpr` project at `D:/Repositories/cerf/tmp/power_audio_re_20260914`, original extracted modules at `tmp/fresh_extract3/fs/Windows`. Every follow-up used `-readOnly -noanalysis`; Java cache writes were permitted, program changes were discarded. No image was copied or modified.

| Module | SHA-256 |
| --- | --- |
| RACService2.dll | bdb18b82bc3e99016f695d9c37dd7857845918b25aa8408a878c43bf408bf593 |
| VNIAudioSvc.dll | c4c25b44710a715baa9a833759f64d1663465d4fdc2712d08ce56ae96ce5f945 |
| VNISending.dll | 24e5a06ba126509a93aca8fa6518e2e158243c19a7594950f5b00c0623f792b3 |

Use the module addresses on this page with matching binaries. Raw local Ghidra outputs in that directory:

| Question | Outputs |
| --- | --- |
| Request and response layouts | `audio_request_setter.c`, `audio_signal_mapping.c`, `audio_receive.c`, `rac_finish.c` |
| Enum names and tuple formatting | `rac_protocol_final.c`, `final_enum_names.txt`, `rac_completion.c`, `reply_names.txt`, `internal_status_names.txt` |
| Restore stage driver and completion | `rac_sequence.c`, `rac_empty_release.c`, `rac_completion.c`, `ready_disasm.txt`, `readiness_registration.txt` |
| Arbitration and resource dispatch | `rac_arb_final.c`, `rac_sequence.c`, `arb_disasm.txt`, `resource_disasm.txt` |
| Release/empty marker and state tables | `rac_empty_release.c`, `rac_all_callback.c`, `rac_resource_states.c`, `rac_query_states.c`, `resource_vtables.txt`, `query_small.c`, `rac_arbitrator_constructor.c` |

The raw files are local reproducibility artifacts, not published wiki attachments. `scripts/DecompMany.java` decompiles functions by entry address; `PointerStrings.java` dereferences UTF-16 string pointers; `MultiRefs.java` records xrefs and module hash; `DisasmRange.java` records defined instructions. Tool logs with corresponding names record headless completion. A typical pass is:

```powershell
& 'C:\Users\brand\Tools\ghidra_12.1.2_PUBLIC\support\analyzeHeadless.bat' `
  'D:\Repositories\cerf\tmp\power_audio_re_20260914' audio `
  -process RACService2.dll -readOnly -noanalysis `
  -scriptPath 'D:\Repositories\cerf\tmp\power_audio_re_20260914\scripts' `
  -postScript DecompMany.java 'D:/Repositories/cerf/tmp/power_audio_re_20260914/rac_sequence.c' `
  428A3A54 4289F274 4289F114 428B70A4
```

Only complete functions corroborated by disassembly, formatters, or tables are used above. Mid-function attempts at 0x428A32F4, 0x428A3B24, 0x4289E03C, and 0x428B77C0 contain uninitialized-register artifacts and are excluded. Their recovered valid entries include 0x428A31D8, 0x428A3A54, and 0x4289DFD8. The PoweringUp completion adapter is 0x428B1C60, not the earlier guessed 0x428B1BAC. Ghidra's local `unaff_*` names and inferred prototypes alone are not proof of calling-convention details.

## Independent entertainment implementation (2026-09-14)

Implementation commit `c132173a` on local branch `codex/sync2-entertainment` starts at `sync2-ilp-groundwork` commit `d0f5b591`. It implements the bounded front AHU peer described above without merging climate, GPS, automatic ignition, or SSI/SDMA playback.

`FordSync2Entertainment` registers as the `entertainment` ILP device during normal service startup. It owns exactly request signals 0x0200007E..0x02000081 and rejects missing, duplicate, out-of-range, and mixed-owner transactions before changing resource state. The shared transport completion remains distinct from AHU acceptance/denial. Supported front tuples are AM/FM and SDARS at Radio priority, front disc and in-dash changer at Disc priority, and APIM at Aux_ExtSource priority. Other valid tuples receive an AHU denial. The initial state has no resource.

The peer acknowledges operations and reports actual resource state using the complete nine-field frames above. Repeated requests are idempotent; replacing a source deallocates the old tuple before granting the new one; releasing an absent tuple cannot release a different owner. Release-all reports the empty marker. Queries do not create a grant. Operation 0 changes nothing.

Two small shared publishing changes support the device: `PublishPending` is available to registered devices to flush ordered events separately, and `RegisterComposite(ids, false)` disables cyclic replay for an event composite. The default remains cyclic for existing components. The entertainment adapter waits until all nine filters are retained before flushing pending replies, so acceptance and status cannot be collapsed or sent as partial composites. It does not require host widget initialization.

The device snapshot stores its current source/priority and pending nine-byte replies. Pending replies are bounded at 48; a command that cannot fit fails before state mutation rather than losing previously accepted replies. Restore validates the resource tuple and pending payloads. The shared catalogue gains the nine response descriptors, verified against `SyncGen2.bcf`; the global state format changes from 20 to 21 because the subscription layout changes. Older saved states are incompatible with this branch.

`tools/check_sync2_entertainment.py` compiles the production entertainment model, adapter, ILP parser, signal publisher, and snapshot dispatch with an in-memory host. It checks exact frame bytes/order, subscription deferral, startup query, repeated grants, replacement, release, query, denial, malformed/duplicate/partial requests, no watchdog replay, snapshot preservation/rejection, and queue overflow. Run it from a Visual Studio developer prompt with Python. This is a host-side behavior check, not execution of the guest binaries.

Guest on/off/source-selection and audible playback are not runtime-validated by this check. The groundwork branch still emits the old 0x10 VMCU power byte; a normal-power integration run must include the separate automatic-ignition correction to 0xA4. No guest image was copied or modified for this implementation.

Validation: the real-source behavior check passed, and Release/Win32 production cerf.exe compiled and linked successfully. The code branch has not been pushed. No guest runtime or audible-playback result is claimed.

## Integration smoke test — 2026-09-14

Branch `codex/sync2-audio-integration-test`, commit `193bdff3`, combines `sync2-entertainment`, `sync2-audio-entertainment`, and `sync2-auto-ignition`. Release/Win32 production `cerf.exe` compiled and linked with MSVC 14.44.35207. The combined snapshot format is 22.

The existing `D:/Repositories/cerf/sdimg/usb_music_small.img` was empty. With user approval, it was recreated as a 64 MiB MBR/FAT32 test disk containing two unchanged MP3s from `D:/Music_MP3/Boston/Greatest Hits`: “Tell Me” and “Higher Power.” File hashes matched after FAT read-back. This was a new test image, not a copy of another disk image. The test device used the existing EA5T-14D544-BA.sec ROM directly and created its own fresh NAND. The first run flashed successfully but had a hidden host window; it was stopped and restarted with a visible window. Consequently this run does not validate orderly ignition-off/resume.

Observed in `D:/Repositories/cerf/tmp/audio-integration-playback.log`:

| Stage | Evidence | Result |
| --- | --- | --- |
| USB attachment | Host opens the 64 MiB image; AUTOUSBMSC accepts VID:PID 13fe:6400 and attaches `\\USB Disk` at t+4.105 s | Passed |
| Source enumeration | `CMedia::get_AUXSourceList 0=USB1:CERFMUS` at t+30.344 s | Passed |
| Indexing notification | `WM_INDEXING_DONE`, source 0, indexFlags 0x0002, followed by metadata-build start and “Indexing done” at t+52.316–52.358 s | Received; track selection still unverified |
| Front arbitration | AM/FM/Radio request accepted and resource granted at t+25.463 s; RAC transitions to Activated | Passed for this initial tuple |
| USB playback | Later manual selection requests APIM/Aux_ExtSource at t+306.984 s; request accepted, AM/FM deallocated, and APIM granted at t+307.040–307.042 s. DirectShow opens `TRACK2.MP3` at t+309.227 s | Reached decoder startup |
| Host audio | No `[iMX51-Audio] claim` or `waveOut opened` entry | Not demonstrated |

A separate transport symptom appears during the run: watchdog channel 4 rejects ACK sequence 1 while expecting range [0–0], and later `WdgPetWatchdog` reports send timeouts (`GLE=1460`). The cause of this symptom and of the unsuccessful automated touches has not been established by this smoke test. Neither is evidence that the PCM playback implementation itself failed. Manual selection subsequently reached playback: the MP3 decoder loaded, the audio router opened line 5, and the 44.1-to-48 kHz resampler initialized. At t+310.866 s CERF halted on an IIM read at physical address `0x83F98054`. No host audio stream opened. The later [MP3 wrapper trace](SYNC-2-MP3-wrapper-IIM-probe) identifies an intentional guest exception probe; audible output is not claimed.

Build log: `D:/Repositories/cerf/tmp/audio-integration-build.log`. Initial flash log: `D:/Repositories/cerf/tmp/audio-integration-guest.log`. Disposable device: `D:/Repositories/cerf/tmp/sync2-audio-integration-test/build/Release/Win32/devices/sync2_audio_test`. No production code was changed for this smoke test.
