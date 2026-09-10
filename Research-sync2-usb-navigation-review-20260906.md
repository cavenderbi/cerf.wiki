> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2-usb-navigation-review-20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# sync2-usb-navigation review — 2026-09-06

Reviewed HEAD `89883e55`, including the eight local commits ahead of `cavenderbi/cerf/sync2-usb-navigation`, and the complete implementation relative to `origin/main`. PR: https://github.com/gweslab/cerf/pull/20. No tracked source changes were made.

The PR has 17 review threads: 16 actionable comments and the CID-schema discussion excluded by request. Fifteen actionable comments are addressed in the local code. The qTD completion comment has its requested token/interrupt changes, but still has a correctness gap described below. GitHub threads remain unresolved; this review did not post comments or change their status.

## Remaining correctness findings

1. **[P1] Separate BOT data and status transfers.** `cerf/peripherals/usb/usb_mass_storage_device.cpp:352`: `QueueCsw` appends the 13-byte CSW to the same buffer as SCSI response data; `OnBulkIn` reads across that boundary. An INQUIRY producing 36 bytes with a 64-byte host data request returns 49 bytes, consuming the entire CSW as data. The subsequent status request returns zero bytes. Failed commands with no response data have the same problem. Keep data and CSW boundaries explicit and implement the short-data/error transition before making the CSW available. Reference: USB Mass Storage BOT 1.0 §§5.2 and 6.7.2, inspected in `tmp/usbmassbulk10.txt`.

2. **[P2] Route only through enabled hub ports.** `cerf/peripherals/usb/usb_hub.cpp:170`: `FindByAddress` searches every attached child, irrespective of port status. With both slots occupied and only USB port 2 reset, address zero resolves to the unreset SD reader on port 1. SET_ADDRESS and descriptor traffic can therefore target the wrong device. Gate downstream routing on port state. Reference: USB 2.0 §9.1.2 enumeration steps 1–5, inspected in `tmp/usb20_spec.txt`.

3. **[P2] Keep control replies per device/control pipe.** `cerf/socs/imx51/imx51_usboh3_host.cpp:264`: each SETUP replaces the controller-wide `ctrl_reply_` and offset. When two queue heads complete SETUP before either queues its IN stage, the second device overwrites the first reply. The test returns the USB disk descriptor to the hub request and zero bytes to the disk request. The mutex serializes calls but does not isolate state between transfers. Store reply progress by control pipe and reset/save/restore it with that owner.

4. **[P2] Honor qTD current-page and buffer capacity.** `cerf/socs/imx51/imx51_usboh3_host.cpp:240`: gather/scatter always start at buffer pointer zero and ignore the token's C_Page. A four-byte OUT with C_Page=1 reads page 0 (`AA`) instead of page 1 (`BB`) and retires successfully. Separately, a 24,576-byte IN into five 4,096-byte pages copies only 20,480 bytes but reports zero residual and no error. Use C_Page/current offset to select the actual starting buffer and reject unsupported buffer spans before consuming a transfer. This leaves the broader qTD real-completion concern open despite the new token preservation and STALL support. Reference: EHCI 1.0 Table 3-16 and §4.10.6, inspected in `tmp/ehci_full.txt`.

## PR comment audit

| Comment | Local disposition and evidence |
|---|---|
| [Branch-only migration](https://github.com/gweslab/cerf/pull/20#discussion_r3941265126) | Addressed: obsolete migration removed from config_loader.cpp. |
| [Magic numbers, first location](https://github.com/gweslab/cerf/pull/20#discussion_r3941300702) | Addressed: named slot and state constants in board USB classes. |
| [Magic numbers, second location](https://github.com/gweslab/cerf/pull/20#discussion_r3941301496) | Addressed: factories use named StateKind constants. |
| [Scripted reconnect/sleep](https://github.com/gweslab/cerf/pull/20#discussion_r3941309588) | Addressed: reconnect timers removed; connection flags reported independently of schedule enable. |
| [Missing launch image fatal](https://github.com/gweslab/cerf/pull/20#discussion_r3941317586) | Addressed: media slots log and skip unavailable launch images. |
| [Concurrent schedule execution](https://github.com/gweslab/cerf/pull/20#discussion_r3941359002) | Addressed: timer owns schedule execution; controller mutex guards timer, MMIO, media access, and controller save/restore. |
| [Host-clock timing/clamp](https://github.com/gweslab/cerf/pull/20#discussion_r3941359007) | Addressed: VirtualTimerList/VirtualClock replace the elapsed-host-time Tick loop; clamp removed. |
| [Unconditional 1 kHz worker](https://github.com/gweslab/cerf/pull/20#discussion_r3941359010) | Addressed: dedicated worker removed; timer gated on attachment, mode, RS, and enabled schedules. |
| [Rejected SETUP reports success](https://github.com/gweslab/cerf/pull/20#discussion_r3941359012) | Addressed: false HandleSetup return halts the qTD and reports USBERRINT. Focused test passes. |
| [qTD token/completion semantics](https://github.com/gweslab/cerf/pull/20#discussion_r3941359018) | Partially addressed: token read-modify-write, IOC/error behavior, rejected OUT data, and pending NAK behavior are fixed. Buffer selection/capacity can still produce false successful completion; finding 4. |
| [Unsupported hub features accepted](https://github.com/gweslab/cerf/pull/20#discussion_r3941359021) | Addressed: unsupported feature selectors log and reject. Focused test passes. |
| [Malformed CBW silently dropped](https://github.com/gweslab/cerf/pull/20#discussion_r3941359024) | Addressed: log and halt both endpoints; invalid-CBW halt persists until reset recovery. Focused test passes. Other BOT data/status handling remains finding 1. |
| [VID/PID provenance](https://github.com/gweslab/cerf/pull/20#discussion_r3941359028) | Addressed: captured hub/reader/accessory identities cited and separated; descriptor identity tests pass. Evidence in docs/sync2/usb_identity.md. |
| [Synthetic INQUIRY strings](https://github.com/gweslab/cerf/pull/20#discussion_r3941359030) | Addressed: identity document scopes the finding to the inspected guest attach routine, which uses bytes 0–1. Existing decompilation at tmp/pr20-disk-inquiry.c agrees. |
| [SnapshotSection used for UI reads](https://github.com/gweslab/cerf/pull/20#discussion_r3941359037) | Addressed: controller LockHostPort used for media status and initialization. |
| [File/class naming and inline implementations](https://github.com/gweslab/cerf/pull/20#discussion_r3941359040) | Addressed: FordSync2MediaSlots service separated from FordSync2MediaHub; board device implementations moved to matching .cpp files. |
| [CID schema](https://github.com/gweslab/cerf/pull/20#discussion_r3941359043) | Excluded: pending discussion, as requested. |

## Validation

- Release/Win32 build: 12 succeeded, 0 failed. Initial sandbox attempt could not read installed vcpkg configuration; authorized elevated retry succeeded. Log: `tmp/pr20-review-20260906-build.log`.
- Existing 18 focused cases pass again after the build.
- Five added cases reproduce four findings: `review-bot-short`, `review-hub-routing`, `review-control-interleave`, `review-qtd-current-page`, `review-qtd-capacity` all fail their expected-behavior checks.
- Repro source: `tmp/usb_review_20260906_test.cpp`; runner: `tmp/run_usb_review_20260906_test.ps1`. Each case's output is in `tmp/usb-<case>.out` and `.err`.
- Re-run from Windows PowerShell: `& .\tmp\run_usb_review_20260906_test.ps1 -Cases 'review-bot-short','review-hub-routing','review-qtd-capacity','review-qtd-current-page','review-control-interleave'`.
- `git diff --check origin/main...HEAD` passes. No tracked files changed; pre-existing `.claude/settings.local.json` preserved.
- No full guest boot, fresh navigation installation, or full-machine hibernation run was repeated in this review. Findings are reproduced in the focused harness, not asserted to have occurred during the previously recorded guest boots.
- No material over-engineering cuts identified; the outstanding findings concern correctness.
