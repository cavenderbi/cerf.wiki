> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_clean_validation_20260904/ledger_append.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.


### 2026-09-04: clean PR runtime verification and obsolete-source removal

The production Release/Win32 executable built from code commit f5c44623
(`codex/sync2-usb-navigation-pr`) was cold-booted with --disable-network and
--timeout=330. SHA256:
`a633fc900d814b125dff76456734369d89d8fc07ab62498df3fb1d25766fe94f`.
The PR source contains no SD event rewrite, process injector, guest registry
provisioning, or NavPlugin return override. Native guest NKDBG logging provides
the evidence; no replacement diagnostic hook was needed.

Source NAND: `tmp/nav_install_experiment_20260904/nand_after_official_install.img`,
SHA256 `EE8DF2487324CC572F4C6E1F45A391BA5A0ED076F5F9E4D230A3C66EBB587FCB`.
This is the closed NAND after the official installation, before the historical
reboot. New NAND, SEC, A4 and installer copies were placed only under
`tmp/sync2_usb_navigation_pr/build/Release/Win32/devices/sync2_clean_nav`.
`rom.sd_card_image=sdcard_a4_clone.img` and
`rom.usb_disk_image=installer_media.img` resolve within that device directory.
The complete source/copy manifest is in
`tmp/sync2_clean_validation_20260904/clone_manifest.json`.

Observed in `tmp/sync2_clean_validation_20260904/clean_boot.log`:

- 26.210501s: Plugins.NavPlugin.GetInstance starts.
- 40.227212s: native MapDataExists FOUND at `\SDMemory\Data\`.
- 40.241584s: native MapDataVersionOK OK, version 20120813.
- 40.649243s: native CheckSDCardSecurity OK.
- 44.302576s: MyGlobal AppletMain enters, navigation version 5.67.6.
- `navigation_clean_pr.png`: inspected framebuffer reads Navigation.
- 96.090356s: emulator halts on the known GPU3D opcode C0173D00.

This resolves the inherited-event-hook concern for installed-NAND boot, native
card validation and the requested header label. The 330-second stability window
did not complete; map rendering/routing is unverified. No GPU fix was attempted.
The installation itself was not repeated with this clean executable, and the
run does not isolate individual registry values as independently sufficient.
The official installer remains the demonstrated source of persistent native
host eligibility; file presence alone is not asserted to activate NavPlugin.

Post-run SHA256 verification in `baseline_after.json` exactly matches the
recorded original NAND C2147B90..., SEC E7603ABF..., and A4 FA9D4FB0... hashes.
Rollback is to discard only this disposable validation device; original images
and the closed installed-NAND source remain separate.

The authorized obsolete-source cleanup archived and changed 36 files across
fafo, writable-store, detached registry/review copies, and the orphan experiment
source. It removes launch injection and caller diagnostics, speculative SD
event replacement, offset registry seeding and parser wiring, guest-additions
Nav provisioning, and the unverified map-data address probe. Shared extraction,
VMCU/watchdog, unrelated edits, image files, historical binaries and archived
source evidence were retained. Historical binaries were not rebuilt and must
not be confused with the clean PR executable.

Exact pre-cleanup files and before/after hashes:
`tmp/sync2_review_20260904/obsolete_source_backup/manifest.json`.
These retained-working-copy removals are local housekeeping, outside the
main-based code PR. Searches of the affected source roots found no remaining
references to the retired injection/provisioning mechanisms. The code PR's
existing production build and focused USB tests remain applicable; only its
runtime documentation changed after that build.

Local unposted PR description, including evidence attachment placeholders:
`tmp/sync2_review_20260904/PR_DESCRIPTION.md`.
