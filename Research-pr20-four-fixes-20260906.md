> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/pr20-four-fixes-20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Four USB review fixes

CID configuration is unchanged. Tests are uncommitted.

## Reproduced before fixing

- INQUIRY returned 49 bytes (36 data plus 13 CSW) in its data request.
- With both hub slots occupied, address zero routed to an unreset port.
- Interleaved control replies returned the disk descriptor to the hub.
- C_Page=1 read AA from page zero instead of BB from page one.
- An oversized qTD transferred only five pages but reported zero residual.

## Commits and verification

- 82d26a94: route only through enabled downstream hub ports.
  Includes reset order and ClearFeature(PORT_ENABLE) routing checks.
- 58ec4dca: move EP0 reply data/progress into UsbDevice. Each device
  serializes its own reply; reset, status completion, new and rejected SETUP
  clear it. Interleaving, partial-reply restore and flasher regressions pass.
- 09eddc20: select the qTD page using C_Page and the offset in pointer zero;
  traverse noncontiguous pages; reject oversized spans before device access
  with Halted/DataBufferError and full residual. IN/OUT crossing tests pass.
- 36a71d45: explicit DataIn/ReplyReady boundaries prevent CSW consumption as data.
  Short and empty IN data terminate with endpoint halt, recovered through
  ClearFeature before CSW. SCSI allocation limits are respected; host-shorter
  responses report phase error. Partial data and partial CSW restore pass.
  State image version is 18.

Final build: 12 succeeded, 0 failed.
Final focused tests: all 18 original plus 10 review/edge-case checks pass.

Run from Windows PowerShell in D:/Repositories/cerf:

```powershell
& .\tmp\run_usb_controller_test.ps1
& .\tmp\run_usb_review_20260906_test.ps1
```

The review runner now contains only review checks; duplicated original cases
were removed from its source. The original 18 cases remain in their runner.
BOT restore creates its own tiny disposable image under tmp.

Runtime smoke test: tmp/pr20-four-fixes-dual.log (45 seconds), both slots
populated with independent disposable copies of sdimg/sdcard_a4.img.
USB Disk mounted at 16.273695s and SDMemory at 16.286107s in the same boot.
No fatal or targeted USB protocol-error matches. The process exited at its
requested 45-second timeout (124).
Full-machine hibernation and navigation acceptance are not covered by these
focused checks.

The test profile was restored and both large disposable image copies deleted.
The original SD image and user-owned .claude/settings.local.json are untouched.
The guest logged a null dialogType handler for DriverAssist.RVCAssets late in
the boot; this run does not establish general HMI correctness.
