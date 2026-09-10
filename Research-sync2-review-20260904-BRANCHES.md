> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_review_20260904/BRANCHES.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Branch preservation and deletion candidates

All refs are preserved in all_refs.bundle. Nothing has been deleted. Counts are against fafo 52ac57ba; equivalent means git cherry patch equivalence, not behavioral identity.

| Branch | Head | Not reachable | Equivalent patches | Unique patches |
| --- | --- | ---: | ---: | ---: |
| `claude/intelligent-turing-27fa10` | `2a0d5a63` | 2 | 0 | 2 |
| `claude/sync2-corruption-investigation-5dbbf2` | `2a0d5a63` | 2 | 0 | 2 |
| `claude/sync2-gps-composites` | `b4060dcb` | 5 | 0 | 5 |
| `claude/sync2-ilp-vehicle-signals-3f1c3b` | `b2bb9005` | 4 | 0 | 4 |
| `claude/sync2-writable-store-v2` | `7ad949af` | 0 | 0 | 0 |
| `codex/sync2-gps-investigation` | `90ac68c1` | 18 | 10 | 8 |
| `codex/sync2-media-hub-cid` | `eab69888` | 17 | 10 | 7 |
| `codex/sync2-nav-evm-trace` | `e9cf5738` | 16 | 10 | 6 |
| `codex/sync2-nav-map-validation-trace` | `90ac68c1` | 18 | 10 | 8 |
| `codex/sync2-nav-runtime-provisioning` | `92e52078` | 15 | 9 | 6 |
| `codex/sync2-nav-sd-status-bridge` | `90ac68c1` | 18 | 10 | 8 |
| `codex/sync2-usb-host-stabilization` | `e74794a5` | 14 | 8 | 6 |
| `fafo` | `52ac57ba` | 0 | 0 | 0 |
| `fix-build-script` | `2b1d3616` | 0 | 0 | 0 |
| `main` | `2312557a` | 6 | 0 | 6 |
| `scratch-wireless-navtest` | `087b53a9` | 0 | 0 | 0 |
| `sync2-audio` | `fa8753d2` | 2 | 0 | 2 |
| `sync2-audio-entertainment` | `fef115f2` | 35 | 9 | 21 |
| `sync2-bt-hci` | `50b5f162` | 2 | 0 | 2 |
| `sync2-camera-i2c` | `f95048d7` | 1 | 0 | 1 |
| `sync2-esdhc2-sd-protocol` | `fdf84499` | 0 | 0 | 0 |
| `sync2-gpu2d-ipu-render-fixes` | `ed05816a` | 5 | 4 | 1 |
| `sync2-gpu2d-perf-picks` | `233514e7` | 4 | 0 | 4 |
| `sync2-ipod` | `8ba6be63` | 4 | 0 | 4 |
| `sync2-jit-cycle-fidelity` | `ba57136b` | 1 | 0 | 1 |
| `sync2-nav-registry-provision` | `087b53a9` | 0 | 0 | 0 |
| `sync2-nav-ui` | `e9573604` | 8 | 0 | 8 |
| `sync2-usb-host-foundation` | `6690ca07` | 7 | 1 | 6 |
| `sync2-watchdog-pet` | `d52dd8cc` | 1 | 0 | 1 |
| `sync2-wireless` | `087b53a9` | 0 | 0 | 0 |
| `usb-sync2-host-stack` | `2c9bbb6f` | 9 | 9 | 0 |

## Exact duplicate tips
- `2a0d5a63`: `claude/intelligent-turing-27fa10`, `claude/sync2-corruption-investigation-5dbbf2`
- `90ac68c1`: `codex/sync2-gps-investigation`, `codex/sync2-nav-map-validation-trace`, `codex/sync2-nav-sd-status-bridge`
- `087b53a9`: `scratch-wireless-navtest`, `sync2-nav-registry-provision`, `sync2-wireless`

## Preserve before considering worktree deletion
- writable-store worktree has 10 dirty/untracked files plus a dirty extraction submodule.
- registry-provision worktree has 6 dirty/untracked files. Branch-tip equality does not preserve these.
- Three extraction submodule working copies have 28 changed/untracked files apiece; compare manifests before removing any.
- tmp/sync2_pr_stack has an orphaned Git pointer and 104 source-file differences from current root. It contains the successful experiment source; do not delete it or its images.
- GPU, audio, wireless, GPS, iPod and JIT histories are inventoried, not merged or reviewed here.
