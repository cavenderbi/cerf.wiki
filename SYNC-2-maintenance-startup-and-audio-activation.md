# SYNC 2 maintenance startup and audio activation — 2026-09-13

## Outcome

The maintenance-screen selection is understood. It is the Flash application's normal loading screen during a new shell instance, not evidence that SYNC has detected corruption. A separate VMCU power-byte defect is proven. The audio failure is localized to an absent AHU arbitration peer. The follow-up [completed static audio traces](SYNC-2-AHU-entertainment-arbitration) now specify the field mappings, restore sequence, readiness producer, and response recipes for a bounded front-entertainment implementation; runtime validation remains outstanding.

No production code was changed, no guest was started, and no disk image was copied or modified in this investigation. Existing unrelated working-tree changes were left untouched.

## Evidence and reproducibility

Original requested path `tmp/ilp/_gps/_final.log` was absent; the first investigation read `tmp/ilp_gps_final.log`, a run ending at approximately 75.88 host seconds. That file was replaced externally during the follow-up with another run ending at approximately 204.34 seconds. A snapshot of the later file is `D:/Repositories/cerf/tmp/power_audio_re_20260914/observed_log_snapshot.log`. Do not use line numbers from the earlier answer against the replaced file.

Headless Ghidra processed the extracted original guest DLLs with read-only/noanalysis passes after import into isolated projects. Raw decompilation and tool outputs are under `D:/Repositories/cerf/tmp/power_audio_re_20260914/`. The existing VNIGeneralSvc project was read without saving changes. JPEXS independently re-exported the original AppConsole SWF into `swf_verify/scripts/__Packages/` there.

The SWF source was the existing restored Ford skin at `D:/Repositories/cerf/tmp/worktree_cleanup_20260904/directories/cerf-sdcard-mount-5e34f9/tmp/restore_payload/8inchSkins/Ford/Sync/Apps/AppConsole/AppConsole.swf`. Its provenance is the existing restored skin, not a fresh extraction from the currently mounted NAND. The fresh export agrees with the existing ActionScript export.

Guest module SHA-256:

| Module | SHA-256 |
| --- | --- |
| VNIGeneralSvc.dll | F769EBE8A04FEFF2948DDECF52F0ADB8007FB2A2B61D6C40828C7C2FCF95043F |
| RACService2.dll | BDB18B82BC3E99016F695D9C37DD7857845918B25AA8408A878C43BF408BF593 |
| VNIAudioSvc.dll | C4C25B44710A715BAA9A833759F64D1663465D4FDC2712D08CE56AE96CE5F945 |
| VNISending.dll | 24E5A06BA126509A93ACA8FA6518E2E158243C19A7594950F5B00C0623F792B3 |

## Maintenance screen: actual trigger

`AppConsole.as` initialization calls `initChildApps()`. That method creates `WelcomeScreen` and calls `SetText()`. `WelcomeScreen.as` defines `APPS_LOADING_TEXT = "Performing Scheduled System Maintenance..."`; `SetText()` optionally localizes it with `Resource.AppConsole.Console.20` and calls `SetLoadingScreenText()`, which selects that text unconditionally. The constructor shows the welcome screen except for its provisioning special case. `SetLoadProgress(1, ...)` switches from the startup logo to the welcome screen. Progress is based on loaded clips and `ApplicationSettings.StartupAppCount`, default 28. `LoadingComplete()` calls `CloseWelcomeScreen()` and then `ShowColdBootStartupScreen()`.

There is no voltage-error, reboot-reason, or corruption test in this text-selection path. The earlier suggestion that the voltage fault caused this particular screen was unproven and is superseded by this trace.

```mermaid
flowchart LR
    A[Fresh AppConsole instance] --> B[initChildApps]
    B --> C[WelcomeScreen.SetText]
    C --> D[Maintenance text and loading progress]
    D --> E[LoadingComplete]
    E --> F[CloseWelcomeScreen]
    F --> G[Startup home screen]
```

CERF's `cerf/state/state_boot_gate.cpp` returns directly to cold boot if `state.img` does not exist. Developer builds default to cold boot; production defaults to full resume when a state is available. `--boot=resume` cannot restore a missing state. `Hibernation::OnShutdown()` joins a worker; it does not automatically save state. The selected runtime device had no `state.img` when inspected. The logs report cold reset, not restoration.

Therefore the intended fix for repeatedly seeing this screen on ordinary vehicle-style wake is a correct retained-state/suspend/resume lifecycle, using CERF's existing state machinery where appropriate. Hiding the screen or inventing a reboot reason does not implement that lifecycle. A first cold boot can still show it legitimately. Saved-state creation/resumption has not been exercised in this investigation.

## Proven independent power-byte defect

`ford_sync2_vmcu_peer.cpp` sends `SendPmSetState(0x00, 0x10)` and incorrectly comments that `0x10` means InfotainmentPowered. VNIGeneralSvc `0xC158F27C` proves this layout:

| Bits | Meaning |
| --- | --- |
| 7–5 | PowerStatus classification |
| 4 (0x10) | VoltageError |
| 3 (0x08) | TempError |
| 2 (0x04) | InfotainmentPowered |
| 1 (0x02) | LoadShedActive |

For CCPU state 0, PowerStatus classifications 2 through 6 yield APIM mode 4; other classifications yield APIM mode 5. Thus merely replacing 0x10 with 0x04 removes the voltage error but leaves classification 0 and APIM mode 5. The earlier physical capture's classification 5 / powered 1 / no faults encodes 0xA4, but choosing that as an always-running simulation scenario is distinct from proving every physical power transition.

The log matches the defect: raw 0x10 becomes VoltageError=1, InfotainmentPowered=0, PowerStatus=0, APIM_Mode=5. The 10-second delayed infotainment event in `0xC158EF24` is a separate wait/release mechanism; it must not be assumed to disappear just by correcting this byte.

## Audio: request and missing response

The earlier run shows three `StartAudioSwitch [Source=ON_OFF][paramValue1=1]` button events at approximately 70.51, 72.13, and 72.97 seconds. Each reaches RAC's `Activation requested while powering up` branch. These are repeated UI activation requests, not proof of a unique repeatedly transmitted entertainment-on wire signal.

RAC enters PoweringUp and reports no updates from AHU, then requests all resource updates. `VNISending.dll!Audio_Manager_Interface::AudioRequest_Rq` at `0x433AE050` sends:

| Signal | Meaning | Observed initial request |
| --- | --- | --- |
| 0x02000081 | Operation | 5, Getallresourceupdates |
| 0x02000080 | Requester system | 0, Front |
| 0x0200007F | Audio source | 12, NotReq |
| 0x0200007E | Requester priority | 14, NotReq |

The current ILP write dispatcher recognizes climate commands only. These audio fields take its Unsupported path (`mapped=0`, completion outcome 3), and the guest reports `SendSignals() failed (13)`. Transport completion is not a successful AHU response.

VNIAudioSvc `0xC14E865C` receives signals `0x02000092` through `0x0200009A`, stores them in nine accumulator fields, groups by the record timestamp at offset 16, flushes on duplicate fields or timestamp changes, and flushes after nine records. It accepts record states 2, 3, and 4 at this stage. Missing fields are reset to -1.

`0xC14E834C` constructs resource-update event 28001 (0x6D61) when selector 0x9A is 4 and fields 0x92–0x95 are present; payload order is 0x94, 0x93, 0x92, 0x95. Selectors 1–3 use 0x96–0x99 to construct arbitration event 28000. The consumer explicitly rejects a NotReq-source/Granted combination except for its special priority case. Arbitrary zeros or a generic success reply are therefore unsafe substitutes for a coherent AHU model.

RAC `0x428B1B60` transitions out of PoweringUp on an arbitration callback only when its additional readiness flag is set and the callback status satisfies its state test. `0x428B1AD8` handles the all-resources-released route separately. These paths demonstrate that accepting outgoing ILP writes alone is insufficient.

### A misleading repeated signal ruled out

The frequently repeated 0x020000EF is **Diagnostic_Operation_Rq**, not entertainment-on. `VNISending.dll!Bezel_Diagnostics_Interface::MFD_Bezel_Diagnostic_Rq` at `0x433ACC14` emits 0xF1 = Bezel_Diag_State_Rq, 0xEF = Diagnostic_Operation_Rq, and 0xF2 = Bezel_Diag_Module_Rq. Its repeated sends should not be used as the audio power-on identification.

## Historical audio gaps (resolved by the follow-up static trace)

- Resolve the complete request/response enum mappings, field widths, and the readiness flag's producer through the remaining RAC arbitration/restore callbacks.
- Specify coherent inactive, activating, active, release, denied, and timeout behavior for the simulated AHU. Do not claim full vehicle behavior from a single steady-state capture.
- Implement the response transaction grouping and timestamps through the existing ILP path, then verify the original guest leaves PoweringUp and handles on/off/source changes.
- Verify first cold boot and subsequent retained-state resume separately; preserving an existing disk image is not the same as preserving the running guest.

The list above records the initial investigation boundary. The [completed follow-up](SYNC-2-AHU-entertainment-arbitration) resolves the static protocol and restore questions for front entertainment and separates them from implementation/runtime validation. No tested audio fix is claimed.

## Additional arbitration enum evidence

A final read-only pass resolved the original RAC string tables through `0x428A0800` and `0x428BCF78`:

| Request operation | Meaning |
| --- | --- |
| 0 | Inactive |
| 1 | Requestaudioresource |
| 2 | Releaseaudioresource |
| 3 | Releaseallaudioresouces (guest spelling) |
| 4 | Getresourceupdate |
| 5 | Getallresourceupdates |

| Resource update status | Meaning |
| --- | --- |
| 0 | NoResourceupdate |
| 1 | Deallocated |
| 2 | Allocated |
| 3 | Stacked |
| 4 | Granted |
| 5 | GrantedNoControlOfAudioSrc |

`RACService2!0x428B6230` sets the readiness byte at object+0x1D and branches between restoring an active resource and deactivated/activating paths. This is additional evidence about the restore-completion path; it does not yet establish every callback ordering. Raw outputs: `rac_readiness.c`, `audio_enum_names.txt`, and `rac_power_and_enums.c`. The attempted function at 0x428B1E48 was not recovered and is not counted as evidence.

The [follow-up trace](SYNC-2-AHU-entertainment-arbitration) resolves the arbitration reply selectors, default-source selection, callback gates, and a proposed coherent notification sequence. Guest execution of the implemented sequence remains to be checked. The maintenance-screen conclusion is independent of those remaining audio questions.

## Ignition-off, suspend, and wake trace (2026-09-14)

This read-only follow-up traces the original guest's suspend contract. It does not claim measured standby current, the VMCU's long-parking power-cut policy, or a tested CERF suspend implementation.

### Guest power manager

`pm.dll!0xC0289424` handles the ignition event: a cleared ignition flag selects internal event 10. `HandleSetPMState` at `0xC028ABD4` also maps incoming state bytes 6 and 7 to event 10; state 8 sets additional reboot-related state and falls through to the same event. State 0 requests infotainment, 1 VHM, 9 displayonly, and 4 waitsuspend through a separate event. These are protocol values, not the internal state numbers.

`0xC0287BCC` transitions active infotainment/displayonly/VHM through `waitsuspend`, then the timeout event enters `suspend`. `0xC0287A48` reads `HKLM\SYSTEM\CurrentControlSet\Control\Power\Timeouts`: WaitSuspendTimeout defaults to 15000 ms (ULDR override 20000), WaitOnTimeout defaults to infinite, WaitOnMinTimeout to zero, FailSafeTimeout1 to 10000, and FailSafeTimeout2 to 30000. These are compiled defaults; no claim is made that the running registry uses all defaults. In particular, 15 seconds is a guest preparation timeout, not proof of the real vehicle's key-off-to-power-cut interval.

`PlatformSetSystemPowerState` at `0xC028809C` prepares devices, calls the presuspend IOCTL, sends the suspend ACK, powers down filesystems/block devices, and calls `PowerOffSystem()`. On return it enters `waiton`, sends a wake ACK, and requests wake-source information. Normal device restoration and the resume broadcast are also explicit paths in the function.

The suspend ACK (`0xC028A088`) is four bytes: `82, cached TID, 00, ActionFlag`. The firmware labels bit 0x40 as Reboot; bit 0x20 comes from another pending-state flag whose complete meaning remains untraced. Do not treat every 0x82 as an interchangeable terminal acknowledgement. Wake ACK (`0xC0289E3C`) also uses 0x82 and handles cached requests, including deferring cached suspend completion to the suspend-ACK path. The wake-source query (`0xC028A4CC`) is `03,00`, and its worker (`0xC028B520`) retries unresolved wake/reboot source queries with a nominal 150 ms wait and a bounded retry cycle.

```mermaid
flowchart LR
    A[Infotainment / displayonly / VHM] -->|Ignition off or PM suspend request| B[waitsuspend]
    B -->|Preparation timeout| C[Prepare devices and send suspend ACK]
    C --> D[PowerOffSystem and hardware low-power entry]
    D -->|Enabled wake interrupt| E[Return through retained call stack]
    E --> F[waiton / wake ACK / wake-source query]
    F -->|VMCU state selection| A
```

### Hardware path and retention evidence

The kernel path `0x8010CD54 -> 0x8010A668 -> 0x80106A7C` saves interrupt masks, enables configured wake sources, programs low-power controls, disables and cleans caches, executes WFI at `0x80106B18`, then invalidates/re-enables caches, restores controller state, and returns. This is a resume path retaining the software execution context. The ordinary idle WFI at `0x80106A58` belongs to a different function (`0x80106500`, called by `0x80105DD4`) and must not be counted as proof of system suspend.

`0x8010D8C8` maps physical CCM base 0x73FD4000 into global 0x80DB74EC. `0x8010A668` writes that base +0x54, sets VSTBY (bit 8), SBYOS (bit 6), standby count to 01, and selects low-power mode 2 (STOP), except when its global selector equals 1 (WAIT). It also programs TZIC wake banks. The reference manual, Table 7-26, identifies VSTBY as requesting standby voltage from the external PMIC and SBYOS as oscillator shutdown during STOP, with corresponding restoration on exit. This directly supports reduced-power operation rather than leaving the running module fully active. Exact rails and current still require board/VMCU evidence or measurements.

The memory controller manual describes self-refresh during low-power operation (section 30.8.3.1). The traced same-stack return requires memory preservation, but this pass has not exhaustively traced each board memory-controller handshake or external power rail; do not turn that requirement into a measured hardware claim.

Kernel provenance: the existing Ghidra project imported `tmp/kernel_region_extracted/fs/Windows/nk.exe` (SHA256 793e30f5d257a80ff86b2708f4f1a27362a719399c46a51affb30651645f52a2), while the other extraction has whole-file hash 1b02d7f2af8bcac549496df74e1707474f491181affd3bea53906d362f12a191. A direct comparison verified that all four raw PE section contents are identical, including .text (SHA256 87154e3a4f09bd7f5d449690e550d2a5d074622c8ee4eb187925147ec8985416). The different reconstructed PE headers do not invalidate the code comparison.

### Newly verified CERF gaps

1. **CCM register map/reset placement is wrong.** The original kernel uses +0x54 for CLPCR and the manual confirms it. CERF `cerf/socs/imx51/imx51_ccm.cpp` places the CLPCR reset at +0x4C and the CIMR reset at +0x54. Table 7-3 (printed page 7-6, PDF page 226), visually checked in the original PDF, gives the following offsets:

| Register | Hardware offset | CERF labelled reset offset |
| --- | --- | --- |
| CSCDR2 | 0x38 | 0x34 |
| CSCDR3 | 0x3C | 0x38 |
| CSCDR4 | 0x40 | 0x3C |
| CDHIPR | 0x48 | comment says 0x44 |
| CDCR | 0x4C | 0x48 |
| CLPCR | 0x54 | 0x4C |
| CIMR | 0x5C | 0x54 |
| CCOSR | 0x60 | 0x58 |
| CGPR | 0x64 | 0x5C |
| CCGR0..6 | 0x68..0x80 | 0x60..0x78 |
| CMEOR | 0x84 | 0x80 |

The backend stores writes by address, so this is not a write-translation bug: it is incorrect reset placement/metadata plus missing low-power semantics. It is independently provable and should be repaired before implementing suspend. Its runtime effects need testing; it has not been established as the cause of the maintenance text.

2. **Suspend/wake is not implemented for i.MX51.** CCM and GPC are storage-only models. TZIC wake registers are explicitly inert. `ArmInterruptChannel::WfiHelper` waits at most one host millisecond and returns even without a qualifying wake interrupt; it does not consult i.MX51 low-power state. A suspend WFI therefore has no durable sleep behavior in the current model.
3. **The VMCU peer is always-on.** It pushes state 0 once, ignores 0x82 completion semantics, and has no inactivity timer. Its hardcoded wake source 0x80/0x80 can cause a guest log to say suspend occurred; that message alone does not prove CERF actually suspended.

### Fix scope now supported by evidence

The cold-loader screen explanation stands. A supported lifecycle fix should correct the CCM map, provide deliberate ignition/PM-state transitions in the existing VMCU peer, honor suspend completion/action flags, and make i.MX51 low-power entry wait for a legitimate enabled wake source while preserving execution state. Host save/restore may preserve that session across emulator exits, but a host snapshot is distinct from the guest's suspend protocol. Do not suppress the welcome-screen resource or use snapshots as evidence that suspend works.

The immediate CCM map defect is understood from both binary and manual. The lifecycle architecture is now grounded, but end-to-end behavior remains unimplemented and untested. Remaining details include the additional ACK flag, concrete external wake injection/order, relevant GPC handshakes, and VMCU policy beyond what the guest expresses. Validation must distinguish first cold boot, an in-process ignition-off/on cycle, and host-exit/restoration; it must show execution returning after the suspend WFI without rerunning cold shell initialization. The separate audio-arbitration gaps above remain separate work.

Raw tracing artifacts remain in the ignored `tmp/power_audio_re_20260914` tool-output directory: `pm_lifecycle.c`, `pm_handshake.c`, `pm_state_names.txt`, `pm_ack_labels.txt`, `pm_getwake.c`, `nk_suspend.c`, `nk_suspend_caller.c`, `nk_oempower.c`, `nk_power_init.c`, `nk_suspend_hooks.c`, `nk_globals_refs.txt`, `compare_nk.py`, and the manual-page rendering. No guest image was copied or modified; no production source was changed in this follow-up.
