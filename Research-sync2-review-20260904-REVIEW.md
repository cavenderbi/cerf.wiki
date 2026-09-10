> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_review_20260904/REVIEW.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC 2 navigation/USB adversarial review — 2026-09-04

**Verdict: changes requested before treating this collection as a clean, reproducible navigation implementation.** No GPU fixes or review are included. The existing GPU histories are inventoried only. Nothing has been deleted or behaviorally changed by this review.

Scope: fafo `52ac57ba` relative to the merge base with main; current uncommitted navigation probes; navigation/USB topic branches; the source actually used by the official installation experiment. This is a targeted review, not certification of the unrelated 74-file aggregate diff. The source archive is an as-found collection, not a claim that every archived file was compiled. The successful experiment executable/build/log paths are retained separately.

Method: Ponytail's [review skill](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail-review/SKILL.md) for deletion candidates, plus a separate correctness pass. Its complexity review explicitly excludes correctness and does not apply changes. No plugin or lifecycle hooks were installed.

## Correctness findings

### R1 — P1: baseline protection is bypassed by the Media Hub

`cerf/boards/ford_sync2/ford_sync2_usb_sd_bridge.cpp:88` opens `D:\Repositories\cerf\sdimg\sdcard_a4.img`, ignoring `DeviceConfig.sd_card_image`. Line 100 also opens hardcoded restore media. `DiskImage::Open` uses GENERIC_READ|GENERIC_WRITE and OPEN_ALWAYS. Configuring a new device or a copied NAND therefore does not isolate either medium; WRITE(10) can modify the shared image, and an absent file can be created empty. This is exactly why the installation experiment required a temporary path guard.

Minimum remedy: use the existing configured per-device image resolution used by eSDHC2, with an explicitly selected installer medium. Do not invent a second media configuration hierarchy, silently mount global restore media, or alter USB descriptors. Verify two device configurations open only their respective copied images and a write changes only its target copy. Pending implementation, do not boot the consolidated fafo source against baseline media.

### R2 — P1: the supposed SD replay consumes a different live event

`codex/sync2-nav-sd-status-bridge:cerf/boards/ford_sync2/ford_sync2_nav_sd_status_bridge.cpp:54` overwrites the outgoing readiness event 0x9C58 with 0x9C61 and writes word 3. There is no second publication preserving the original readiness message, no image identity gate, and no validation of writable message extent. This is guest behavior mutation, not passive tracing or a hardware-level insertion.

The file is absent from fafo but PRESENT AND ACTIVE in the actual experiment source. Both pre-install and post-install logs contain `[NAV-SD-BRIDGE] replayed SD inserted`. This invalidates the earlier claim that the experiment was injection-free. It does not invalidate the observed installation, native loading, validation results, or screenshot; installation is the observed before/after difference under the same hook.

Minimum remedy: remove this speculative service, not replace it with another event injection. Repeat the official installed-NAND boot with the existing USB model and observe the native handlers. Any remaining failure must be traced normally. Removal is pending confirmation.

### R3 — P1: a production-included probe can replace Desktop with Control Panel

Current dirty `cerf/tracing/sync_2/nkdbg/inject_run_program_probe.cpp:50-67` substitutes ctlpnl/SyncCPL for Desktop/AppConsole. `ShouldRegister` at line 33 checks only the board; the comment saying clone-only has no enforcing gate. `cerf.vcxproj:143` explicitly includes nkdbg sources in production. Consequently an ordinary build of this working tree can change guest boot. The committed predecessor also injects a restore executable after a hardcoded caller/time trigger.

Minimum remedy: remove the obsolete launch injector and its caller/include wiring; keep needed diagnostic evidence outside the production source. This code was NOT in the successful experiment source. Do not conflate current fafo working-tree contents with that executable. Verify no guest process substitution remains in normal builds.

### R4 — P1: short USB CBWs are dereferenced before length validation

`cerf/peripherals/usb/usb_mass_storage_device.cpp:244-248` reads data[0..3] before checking len==31. The actual caller in `imx51_usboh3_host.cpp:266-268` allocates exactly the guest qTD's total bytes and passes them through. A zero-to-three-byte OUT while AwaitingCbw reaches an invalid host read instead of the intended rejection. This is reachable by malformed guest transfer descriptors, not merely a theoretical null API caller.

Minimum remedy: validate length before any read, then validate CBW/CDB fields. Check zero, one, three, thirty, and thirty-one-byte transfers using the actual transport entry point. This finding is static; no malformed-transfer exploit was run.

### R5 — P2: CBW transfer length controls an unbounded host allocation

`usb_mass_storage_device.cpp:258-263` reserves the guest's 32-bit cbw_data_len before validating CDB length, command, or expected payload. A valid-size CBW can request nearly 4 GiB on this Win32 executable even for an unsupported command; allocation failure can terminate the emulator. The two-byte WRITE(10) block count provides an independent expected-length bound, but it is checked only after accumulating OUT data.

Minimum remedy: reject inconsistent/unsupported directions and lengths before allocation; bound each supported command using its decoded transfer size and validate cbwcb_len. Preserve protocol errors rather than silently truncating writes. Check oversized and mismatched commands without allocating their requested size.

## Ponytail deletion list — proposals only

- `cerf/tracing/sync_2/nkdbg/inject_run_program_probe.cpp:L1` and `.h:L1`: delete: obsolete launch injection (160+35 lines in dirty snapshot). Use ordinary guest UI; remove caller/include wiring too.
- `registry_seed/cerf/boot/ford_sync2_nav_registry_seed.cpp:L1`, `.h:L1`, and `tools/patch_sync2_nav_registry.py:L1`: native: offset-based provisioning experiment (130+10+61 lines). Use the verified official installer; remove only its parser integration, retaining unrelated shared extraction work.
- `codex/sync2-nav-sd-status-bridge:cerf/boards/ford_sync2/ford_sync2_nav_sd_status_bridge.cpp:L1`: delete: speculative event replacement (67 lines). Nothing replaces it pending a clean native-path rerun.

**net: -463 lines possible.** This is across separate preserved source candidates, not a promise of a 463-line reduction in one branch. Wiring removals and the additional candidates below are deliberately not counted.

Additional related cleanup, pending confirmation:

- Remove the `guest_additions.sync2_nav_provision` registry-writing mechanism from commit 2839db0b after preserving evidence. It forces NavUnlocked/NavInstalled but does not perform official native registration or payload installation. **Do not revert the entire commit**: it also carries independently grounded VMCU NAV_APP_ENABLED and watchdog changes.
- Archive the unverified `mapdata_exists_probe.cpp` hook at 0x4247472C; the ledger already disclaims that address. Preserve the now-validated native method probes when reducing diagnostics.
- Archive the completed SyncCPL eligibility/lifecycle diagnostics from getprocaddress_probe.cpp rather than keeping per-call string decoding in every boot.
- Retain CID passthrough, USB reset/BOT fixes, actual writable NAND support, and the durable ledger. The successful install does not prove these unnecessary. Do not delete calibration/debounce or shared extraction logic merely because the navigation blocker moved.

## Consolidation and approval groups

Everything collected is rooted at `D:\Repositories\cerf\tmp\sync2_review_20260904`:

- `consolidated/`: branch `codex/sync2-consolidated-review`, starts at fafo; durable navigation findings and this review are collected there. No competing WIP or GPU code has been silently merged. It is a review checkout, not a validated release.
- `all_refs.bundle`: verified complete bundle of the 56 refs visible before creating the consolidation branch. Older stash entries have separate patches/index patches/untracked archives in `stashes/` (4 entries).
- `branch_patches/`, `branches.json`, `BRANCHES.md`: per-branch diffs, reachability and git-cherry patch equivalence for all 31 original local branches.
- `snapshots/`: binary patches, changed/untracked file copies, and SHA256 manifests for the four original worktrees and their extraction submodules. Local settings remain private in the ignored package and are not committed.
- `successful_experiment_source.zip`: 1,918 source/project files from the actual temporary build tree, with manifest. `snapshots/orphan_pr_stack` identifies its 104 source differences against the main working tree; these are NOT all new feature changes.
- `experiment/`: installation/reboot logs, screenshot, build/media scripts and baseline/post-install hash reports. Large proprietary images stay at their already-recorded protected paths; they are not copied into Git.

**Approval A — redundant branch names only:** candidates `codex/sync2-gps-investigation` and `codex/sync2-nav-map-validation-trace` share exact head 90ac68c1 with retained `codex/sync2-nav-sd-status-bridge`; `scratch-wireless-navtest` shares 087b53a9 with retained `sync2-wireless`; `fix-build-script` is already an ancestor of fafo; `usb-sync2-host-stack` has all 9 unique-history patches equivalent to fafo. Keep their bundle/archive. Delete only refs after confirmation, not code or files.

**Approval B — obsolete navigation mechanisms:** the three counted deletion candidates and the guest-additions provisioning mechanism above. Their removal requires scoped wiring changes and a clean run; the review does not execute it.

**Hold — no worktree deletion yet:** writable-store and registry-provision worktrees have unique uncommitted state. Three extraction submodule manifests are byte-identical (28 files each), but their containing trees have other work. All original worktrees remain. The orphaned tmp/sync2_pr_stack remains because it contains the actual successful build and device images.

**Hold — related is not duplicate:** the remaining topic branches have unique patches or histories; six upstream main commits are not in fafo. GPU aliases at 2a0d5a63 are recorded but left outside this cleanup scope. Do not mass-delete all branches merely because names look redundant or remotes say gone.

## Validation and limits

Verified bundle integrity; captured binary patches and SHA256 file manifests; compared exact branch heads, ancestry, and patch equivalence; compared extraction submodule manifests. Reviewed the actual USB caller and production project inclusion, not only isolated snippets. Preserved the source and logs that exposed the inherited event rewrite and corrected the durable ledger.

No production source fixes were applied, no emulator was booted during this review, and no GPU code was changed. No C++ build or new transport test was run for this read-only source review. The prior official-install runtime success remains qualified by the inherited event hook and the separately recorded graphics halt. A clean rerun is required after approved cleanup.
