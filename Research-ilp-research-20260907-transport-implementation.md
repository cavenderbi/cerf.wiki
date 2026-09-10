> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/transport_implementation.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Bounded VMCU receive fix — 2026-09-07

Branch: `codex/sync2-ilp-transport`, based on main `5bbd4f79d26f66638c73555945504a1d454acf6d`.
Worktree: `D:/Repositories/cerf/tmp/ilp_worktrees/transport`.
Commit: `e6404888` — `ford_sync2: validate complete VMCU receive frames`. Only the two peer source files are committed; the worktree is clean after commit.

## Verified defect and change

The main peer decoded into a 64-byte array and passed decoded length minus the two-byte transport header to the logical handler, without excluding the checksum trailer. A 63-byte ILP SetAssoc payload permitted by `ipc_ilprot 0xC08DD274` consequently arrived as only 62 bytes. A 10-byte registration arrived as 13 bytes. A truncated literal token received an ACK then entered a fatal handler route. A validly encoded frame with bad checksum was also ACKed and delivered.

The new decoder expands the complete accumulated RLE into a vector, rejects incomplete literal tokens, verifies the additive checksum, and removes the three-byte trailer. OnGuestTx therefore dispatches and acknowledges only after successful decode/checksum validation. No receive value/default, filter, subscription, timeout, or retransmission policy was added.

Primary evidence: fixed firmware `EA5T-14D544-BA.sec`, IPCMP.dll `0xC0E229B0` (RLE), `0xC0E22780` (receive checksum/trailer), `0xC0E23130` (transmitter). [Transport evidence](Research-ilp-research-20260907-transport-evidence) contains full-body links; [provenance](Research-ilp-research-20260907-provenance) records full code-section equality to the SEC, module hashes, exact container offsets, and reconstructed-import limitations. No web sources were used or URLs invented.

The existing 8192-byte encoded accumulator implies a maximum RLE expansion of 122880 bytes (15 decoded zeros per encoded byte). The decoder no longer introduces an arbitrary decoded prefix limit. Maximum additive sum at that bound is 31334400, within uint32. There is no new mutable persistent state. Existing overflow resynchronization and parser snapshot limitations remain unchanged.

## Regression validation

The ignored host harness compiles unmodified extracted method bodies for EncodeFrame, Deframe, and OnGuestTx. Its surrounding class only stubs the service callbacks to record ACK/delivery. This tests the production algorithms and route lengths, not a booted machine or physical unit.

Sources: `transport_harness.cpp`, `run_transport_harness.ps1`; generated include `transport_methods.inc`. The independent simple encoder uses full RLE literal tokens and additive trailer from the guest model. The existing optimized encoder is also exercised. Corpus: payload lengths 4 through 4105, all-zero/nonzero/deterministic-random patterns, both encoders. Lengths above ILP's per-channel limit exercise ordinary higher-channel transport framing, not purported ILP message validity.

| Check | Original path | Fixed path |
|---|---|---|
| Valid 63-byte ILP batch | received 62, ACK | received all 63, one ACK |
| Registration payload 10 | received 13 | received exactly 10 |
| Incomplete literal | ACK then fatal route | no ACK, no delivery, no fatal |
| Incorrect checksum | ACK and delivery | no ACK or delivery |
| Corpus 24612 cases plus targeted checks | 24610 failed checks | zero failed checks |

Logs: baseline diagnostics (local artifact: `transport_baseline.log`), baseline regression suite (local artifact: `transport_baseline_regression.log`), fixed regression suite (local artifact: `transport_fixed.log`). The first harness run aborted because its intentional fatal-path stub threw without a catch; the corrected harness catches/records that path. No production behavior was inferred from the aborted run.

Independent review: [transport_review_signals.md](Research-ilp-research-20260907-transport-review-signals), no blocking findings. All logical receive handlers were inspected; none removes the trailer itself. `git diff --check` passes. C++ source remains below the repository's 500-line limit.

Full isolated Release/Win32 production build: **passed**, MSBuild exit 0. Executable `D:/Repositories/cerf/tmp/ilp_worktrees/transport/build/Release/Win32/cerf.exe`, 8265728 bytes, completed at local 2026-09-07 14:27:13. Build uses existing vcpkg/YY-Thunks dependencies with manifest installation disabled, MSVC 14.44.35207, and outputs only to the transport worktree. `transport_build.log` is the build record. The initial sandbox attempt could not read vcpkg.user.props; approved retry used the installed configuration. No guest boot was performed.

## Remaining transport semantics

This is deliberately a nominal complete-frame fix. The existing peer still does not implement priority preemption/resume (`0xD1` stream marker), configurable delimiter selection, reliable receive duplicate suppression, outgoing retry windows, or full parser save/restore. These now have concrete guest evidence in transport_evidence.md and should be separate implementation deliverables with dedicated tests and branches.

Next actionable transport experiment: reproduce a low-priority frame interrupted by an ILP high-priority frame and resumed using `0xD1`; track active and suspended stream states through the two-delimiter completion rule. Then prove snapshot continuation before changing framing state. Do not infer hardware cadence or seed any signal values.

No guest boot, physical-unit operation, USB probe, registry/event change, NAND/SEC/SD write, navigation change, or GPU branch/PR change occurred. Tests and probes remain ignored and must not be committed.
