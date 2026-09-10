# Your first CERF contribution

[Onboarding](Onboarding) · Next: [SYNC 2 walkthrough](Architecture-SYNC-2-walkthrough)

## Establish the working baseline

Read the checkout's [README](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/README.md), [CLAUDE.md](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/CLAUDE.md), and [workflow](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/agent_docs/workflow.md) before editing. This guide explains architecture; repository rules remain the place to check current contribution requirements. Check `git status` and record the revision so existing local work does not get mixed into your change.

The host build is Windows, MSVC, C++20, and Win32. Inspect [setup.ps1](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/setup.ps1) for initial machine setup and [build.ps1](https://github.com/cavenderbi/cerf/blob/47b5d356a24a38ac6b0c4b87d95a845246cb0c1c/build.ps1) for the actual build pipeline. Visual Studio's desktop C++ workload and vcpkg integration are relevant; the first dependency build can take substantially longer than an incremental compile. Guest CE binaries have a separate toolchain described on the display/Guest Additions page.

From the repository root, the documented host entry point is:

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1 -Mode dev
```

Output is `build/Release/Win32/cerf.exe`. Development mode includes investigation facilities that production builds can exclude. Let the build/run locking scripts coordinate access; do not remove a lock or force-kill a process just because another task is using it. The repository's source-size hook also constrains C++ file size.

## Make a useful reproduction

Use `claude_cerf_runner.ps1` for contributor/agent launches, following the checkout's rules. It coordinates with builds and other runs. The mandatory arguments are timeout, log file, and device; other emulator arguments are forwarded. For example, with an available `ford_sync_2` bundle:

```powershell
powershell -ExecutionPolicy Bypass -File claude_cerf_runner.ps1 --timeout=20 --log-file=tmp/onboarding-sync2-cold.log --device=ford_sync_2 --boot=cold
```

This is a command template, not evidence that twenty seconds reaches a particular SYNC screen. Choose the shortest duration shown by existing logs to reach your target. Use disposable device/media copies when the guest operation will change persistent state. A cold boot ignores the resume image but does not reset all external disk contents.

Confirm that the requested log file exists, then read it. Stdout is flood-controlled and is not a reliable diagnostic record. For a fatal error, also inspect `cerf.crash.log` beside the executable. Exit 124 represents the requested timeout path; it does not by itself mean the scenario passed. State the guest-visible result and the log evidence.

Raw logs and captures may still go in gitignored `tmp/`. New written documentation and investigation reports go in this wiki. The imported documentation copies were removed from `tmp/`; historical source paths in the inventory are provenance.

## Investigate before changing behavior

1. Identify the observable failure and the last known correct boundary: boot entry, instruction, MMIO request, interrupt, surface, packet, or disk operation.
2. Follow that boundary into its owning implementation using the source map. Verify the actual board, CPU strategy, integration setting, and boot mode.
3. Gather the permitted reference and guest-driver evidence required by the repository before implementing register, BSP, or MMU behavior. Use a tool for numeric conversions and bit-mask calculations.
4. Make the smallest change that addresses the established cause. Keep temporary diagnostics separate from functional behavior.
5. Build, rerun the same reproduction, and compare both the target behavior and adjacent behavior affected by the change. Broaden checks when the changed layer is shared.

The repository prohibits using the Microsoft Device Emulator and Platform Builder/Windows CE Shared Source trees as implementation references. Follow its current reference-licensing and evidence rules rather than treating an accessible source tree as permitted evidence.

## Choose the right observation point

| Symptom | First boundaries to inspect |
| --- | --- |
| No first guest instruction | Configuration, selected service, ROM placement, cold entry, saved-state gate |
| Guest data abort or wrong load | Instruction VA, MMU fault/translation, physical backing, access width |
| Device never completes | Register request, worker/timer completion, device status, interrupt chain |
| Corrupt or blank display | Produced surface bytes, IPU/LCD descriptors, frame renderer, host presentation |
| Input offset or missing | Canvas transform, selected pointer provider, calibration, guest interrupt |
| Resume hangs or differs | Freeze participation, serialized fields, post-restore relationships, external media |
| Host shutdown hangs | Worker stop signal, waits under locks, joins, peer lifetime |

PC traces and kernel diagnostics can reveal guest control flow. Use side-effect-free inspection helpers for observation; a diagnostic read should not consume a FIFO or mutate the guest MMU. Trace address/ROM matching is a diagnostic scope, not a reason to hardcode ROM-specific functional behavior. Production builds can omit device-specific trace hooks, so record the build mode.

## Finish with reviewable evidence

A change report should name the trigger, before/after behavior, owning subsystem, reference grounding, revision, device/ROM, boot mode, Guest Additions setting, command, and relevant result. Include persistent-media assumptions for storage-related work. Commit emulator changes in the code repository and documentation in the separate wiki checkout. Link the two when appropriate; use Mermaid for diagrams.
