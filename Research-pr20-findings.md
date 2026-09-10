> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/pr20-findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# PR 20 SD investigation

Baseline: HEAD `0ee91d29` (serialize async schedule access), parent `d912e7ee`.
Tests stay in tmp; user requested no test commits.

## Controlled runtime

- `pr20-serialized-trace.log`: late SD insertion at 70s. Root connection reported;
  controller stopped, PORTSC remains 0xC1; no SETUP transfers. HMI watchdog fires.
- `pr20-parent-trace.log`: identical insertion and instrumentation using only the
  parent controller implementation. Same stopped controller and PORTSC 0xC1;
  no SETUP transfers. No HMI watchdog message during this run.
- Thus the synthetic lost-initial-notification test does not identify the cause
  of the actual runtime hang. Parent also hangs under this late-insertion setup.
- Both runs use profile sync_2_runtime_nav, an image copy tmp/pr20-sd-test.img,
  current cached guest profile/NAND, and a 100-second runner timeout.

## Exact blocked guest operation

- Guest starvation stack: hcd_hsotg.dll at C0AC4AA0.
- `pr20-hcd-resume.c` decompiles containing function C0AC4A18: sets FPR, spins
  while SUSP or FPR remain set, then restarts controller.
- MCIMX51RM PDF page 2912 (printed 60-98), Table 60-52: FPR auto-clears;
  writing zero has no effect. Explicitly differs from EHCI behavior.
- Corrected handler completes resume on write; resume unit test now passes.
- Full corrected runtime `pr20-resume-fixed-trace.log`: SDMemory mounted at
  t+75.472169s; UsbDiskAttach accepted at t+75.481687s. No HMI-blocked warning.
- Final code retains serialization, removes recursive DeliverSetup locking, and
  reports the root port while RS is enabled independently of ASE.
- Final build: 12 succeeded, 0 failed. Five fix-related tests pass; the broader
  pending-hub test still fails. All tests remain uncommitted.
- Automatic insertion and USB-DIAG instrumentation removed. The 14GB scratch
  image copy was deleted; original sdimg/sdcard_a4.img remains untouched.

## Other unit-test evidence

- Flasher reset, IN, OUT callback tests: parent passes, serialization commit
  throws resource-deadlock error. WriteWord already holds mutex when callbacks
  reenter DeliverSetup, which tries to take the same non-recursive mutex.
- port-after-ase: worker is frozen during enable/disable, then allowed to run.
  Parent reports connection; serialization commit never arms notification.
- hotplug (pending hub interrupt): fails on parent and current. Zero-length
  OnBulkIn prematurely retires qTD and advances queue head before a change.

Temporary production instrumentation must be removed before committing:
bridge jthread auto-insertion; controller USB-DIAG logs; host USB-DIAG logs.
User-owned untracked .claude/settings.local.json must be preserved.

## Timing/enumeration review follow-up

- Removed RS-dependent root connection reporting and the scripted 17-second
  startup reconnect / 100-ms media reconnect. Removed the unused forced-detach
  API, Tick hook, and associated saved state.
- Replaced the USB worker/CV/host-clock loop with VirtualTimerList, gated by
  connection, host mode, RS, and an enabled schedule. VirtualClock pauses with
  the guest; it is still host-time-derived rather than instruction-count-based.
- USB 2.0 section 11.12.1 requires NAK from an idle hub status endpoint. Added
  an explicit NAK result distinct from a zero-length packet; the qTD and QH
  remain pending and no completion IRQ is fabricated.
- Startup runtime: pr20-virtual-timing-startup.log mounts SDMemory at 11.773450s.
  With NAK fix: pr20-virtual-timing-final.log mounts SDMemory at 10.900599s.
  Both used a disposable copy of sdimg/sdcard_a4.img, no scripted reconnects.
- Eleven unit cases pass: resume, three flasher callbacks, port-after-ase,
  port-stopped, pause, periodic-stopped, hotplug, media-replace, state.
  Runtime UI media replacement and full-machine snapshot restore were not tested;
  replacement and controller/hub round-trip were covered by unit tests.
- Snapshot version bumped to 15: actual header validation hashes peripheral
  addresses, not field layouts, and cannot otherwise reject the removed fields.
- Follow-up review work is recorded below.

## PR comment fixes (2026-09-05)

- e840e042: qTD rejected requests halt, preserve token controls/residuals,
  and report USBERRINT; successful retirement follows IOC/short-packet rules.
  Four qTD tests failed before the fix and pass afterward.
- 80f70410: unsupported hub features reject instead of fake success;
  invalid CBWs halt the bulk endpoints until BOT reset recovery.
  Both focused cases failed before the fix and pass afterward.
- 2c965bc0: host media reads use the controller lock, unavailable launch
  images are logged/skipped, and branch-only ROM-field migration is removed.
- bb150e2c: distinguish FordSync2MediaSlots from FordSync2MediaHub; move
  device implementations into cpp files and name slot/state constants.
- 89883e55: real E:/MsgLog2.txt reports hub 0424:2640:08a2,
  reader 0424:4040:0203, and USB disk 13fe:6400:0100.
  E:/cerf_sync2diag.txt confirms VID/PID-based SD profile matching.
  The descriptor test failed before the fix (USB disk 0424:4040:0000).
  The fix gives disk and reader distinct captured identities.
- INQUIRY: inspected extracted AUTOUSBDISK6.DLL, MD5
  06d916866a1b3097e6ba3855073cfdf8, function c05e5adc.
  That routine consumes only response bytes 0 and 1. Synthetic strings
  remain; no claim that all possible pass-through consumers ignore them.
- Identity build: 12 succeeded, 0 failed. Eighteen regular cases pass.
  Additional identity-state test passes for SD and USB media-hub restores.
  This is not a full-machine snapshot test.
- Runtime pr20-device-errors-media-ui.log: missing launch image logged,
  SDMemory mounted at 12.444235s, no fatal/protocol-error matches.
- Runtime pr20-identity-sd.log: corrected reader accepted at 7.680234s,
  SDMemory mounted at 12.531902s.
- Runtime pr20-identity-usb.log: USB disk accepted at 9.635271s,
  USB Disk mounted at 16.152665s. Both identity runs ended at the requested
  30-second timeout (124), with no fatal/protocol-error matches.
- Test profile restored; disposable tmp/pr20-review-sd.img removed after
  testing. Original sdimg/sdcard_a4.img was not opened by CERF.
- CID schema decision remains unanswered; configuration is unchanged.
- Tests remain uncommitted in tmp/usb_controller_test.cpp and
  tmp/run_usb_controller_test.ps1. Run the script for 18 regular cases.
  The separate -Cases identity-state requires a disposable image at
  tmp/pr20-review-sd.img (copy sdimg/sdcard_a4.img first).
