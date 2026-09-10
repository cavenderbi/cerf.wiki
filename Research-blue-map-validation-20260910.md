> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/blue_map_validation_20260910.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC 2 map UI validation — 2026-09-10

Tested the existing `sync2-ilp-signals` checkout. No branches or worktrees were created. The pre-existing bitmap-copy commit b0920f1f was cherry-picked as 3a288bac because the ILP checkout lacked that fix; it restored the home-screen icons. The 3D GPU implementation through 8db3a75f was unchanged.

## Observed results

- Opened the full navigation map without selecting a GPS preset. The American Rd, surrounding roads, land, building geometry and vehicle marker rendered in Dearborn. TeleNav reported 42.31541, -83.21043.
- Selected the Dearborn preset through the vehicle menu while the map was open. All 24 preset values reached SetReportedValue; the map remained in Dearborn, with south heading and position 42.31541, -83.21044.
- The 300-second run ended at its configured timeout, with no GPU fatal error. All 59 logged TeleNav positions retained the correct Dearborn latitude.
- The log did contain one EmergencyAssist invalid-GPS warning at 263.426299 seconds. The original latitude 58.66667 was not reproduced. GPS delivery is not declared fixed.
- A zoom-out press was attempted, but no scale change was observed. Zoom validation is not claimed.

Evidence: `blue_map_long_press_20260910.log`, `blue_map_validation_20260910.json`, `blue_map_default_render_20260910.png`, `blue_map_preset_render_20260910.png`, and `blue_map_last_frame_20260910.png` in this directory.

## Input test fixture and cleanup

Computer-use click and drag each held the emulated pen for only about 17–19 ms. Temporary host-side logging measured the transitions. A temporary 250 ms delay before pen release let the guest register the navigation press: the log shows Home -> Nav at 92.844973 seconds. This changed the simulated input duration only; it was not a GPU or guest-code patch.

All temporary timing and logging code was removed. The clean Release Win32 development build then completed with 12 successes and zero failures (`blue_map_clean_build_20260910.log`). No temporary code was committed. The only new commit is the existing bitmap-copy fix imported as 3a288bac.

Tests used independent copies of the device configuration, SEC, NAND, SD and installer media. Original media file names, lengths and modification timestamps were unchanged after testing. The disposable test-device directory was removed after the run. Screenshots and logs remain under ignored tmp. Pre-existing submodule changes, .claude/settings.local.json and docs/sync2_instrument_cluster.md were left intact.
