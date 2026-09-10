> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/navigation_combined_20260906/result.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Combined GPU / USB Navigation run

Integration branch: `codex/gpu-navigation-combined-test`, merge `70e5bdd7`.
Exact parents: GPU `cb0e1995` and USB `36a71d45`. Both source branches unchanged.
Full MSVC 14.44 Release/Win32 build passed. Executable SHA256:
`766603A2CF1F6D08861DE4AB3C6DC48D8F07EBA26D38EED3BDCBFC81D99A9E6A`.

Cold run: `--timeout=115 --device=sync2_navigation_combined --boot=cold --tab=fb --disable-network` through `claude_cerf_runner.ps1`.
The executable's log records timeout exit 124 at 115.001 seconds; no GPU rejection or crash log was produced.

This is NOT a successful Navigation rendering test. The screenshot from 111 seconds
shows the home screen with **Insert Nav SD Card** and missing bottom-bar icons.
The guest mounted `\SDMemory` at 6.612949 seconds (`cold.log:822`) and started
`Plugins.NavPlugin.GetInstance` at 20.313543 seconds (`cold.log:2272`), but the log
contains no `TN:` / TeleNav map-frame activity. The previous Navigation draw
workload was not established, so absence of its old GPU halt is not a regression pass.

Inputs are independent copies of the retained `sync_2_runtime_nav/nand.img`, its
SEC, and `sdimg/sdcard_a4.img`. The prior officially-installed NAND test image had
been deleted during the earlier user-directed cleanup; this is a different NAND
baseline. `input_hashes.json` records source/copy equality; `source_verification.json`
records unchanged sources after the run. Device configuration was copied from the
existing `sync_2` profile, including the A4 CID and launch insertion. No provisioning,
registry, USB identity, guest events, or NavPlugin return values were changed.
No older save-state was used: the combined USB implementation uses state version 18.

Artifacts: `build.log`, `cold.log`, `cold_runner.log`, `cold_*s.png`.
Temporary test scripts and results are uncommitted. The next required investigation
is why this retained profile does not start native Navigation despite mounting the
card, before judging the new GPU draws from complete-screen output.
