> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/maintenance_stall.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Maintenance-screen stall inspection — 2026-09-09

Requested log: D:/Repositories/cerf/tmp/ilp_gps_final.log. Inspected the running process without writing guest memory, restarting it, or changing production source. CPU-register snapshots briefly suspended only the guest execution thread and immediately resumed it after each read.

## Captured run

- Process9792, executable D:/Repositories/cerf/build/Release/Win32/cerf.exe; command line selected sync_2_runtime_nav, boot=resume, this log, timeout=1000.
- Log line5598 at host51.657564s reports guest tick39469. Later guest logs continue to report39469; the last guest line is5612 at host55.015268s. Host PERF continues with about2700–2800 JIT runs/sec and no new compilations for the rest of the run.
- No logged maintenance-screen transition or fatal guest exception identifies the trigger for that screen. It is the user's observed screen. The log's unrelated startup/time-out messages alone do not identify the stall.
- Live samples from guest-execution host thread17624 repeatedly show guest PC80106A58, LR80105E44, CPSR20000093, irq_pending=0, reset_pending=0, deep_sleep=0; guest_cycle_counter advances. `maintenance_cpu_samples.txt` and `maintenance_services.txt` preserve the samples.
- Original tmp/nk_extracted/fs/Windows/nk.exe, image base80100000, instruction80106A58 is WFI. Its caller80105DD4 sets up low-power/interrupt-controller registers and returns through80105E44. This is an idle interrupt wait, not a guest loop computing GPS values.
- At log line7023 the configured1000-second timeout expired; line7024 reports exit124. The process subsequently disappeared. This was its own configured timeout, not a diagnostic request to terminate it.

## Timer state and source evidence

RTTI identified ArmCpu at01A00AF0 (state at+64) and the service table through emulator pointer007A811C. Imx51Epit1 was at01A7E728. `maintenance_epit_layout.txt` is the compiler's layout report for the actual template, verifying member offsets:

| Member | Object offset | Captured value |
|---|---:|---|
|stop|160|0|
|cr|164|023C0005|
|sr|168|0|
|lr|172|FFFFFFFF|
|cmpr|176|ED2DE27F|
|baseline_packed|184|ED2DEAD0_D9358DB1|
|anchor_cnt|196|ED2DEAC7|
|cpu_to_highfreq|204|25|

CR has EN and OCIEN set, clock source2 and prescaler0. With the captured CPU cycle sample491846340 and the production ReadCounter arithmetic, the reconstructed current count isEA74800D. The compare requires2120 descending ticks from the anchor; reconstructed descent is45705914. Thus the captured enabled timer should already have set its compare flag under its own model, yet SR is0 and the CPU has no pending IRQ. The reconstruction combines nearby asynchronous samples, not one globally frozen snapshot; its overrun is far larger than that sampling skew.

The first attempt to read the entire TZIC object crossed a readable allocation boundary and returned an all-zero destination buffer. Those zeros are NOT valid TZIC-register evidence and are excluded from this diagnosis. EPIT memory reads succeeded and their vtables/layouts were verified. The first emulator-reference offsetof attempt also pointed to the CPU vtable; resolving RTTI and reading the x86 reference field at+4 corrected that diagnostic issue.

`cerf/socs/freescale_epit_impl.h` line394 MatchLoop holds cv_mtx_ for the Armed check and conditional wait. Line407 uses an unbounded cv_.wait when OCIF is set. WriteSr (line296) clears OCIF and notifies (line303) without holding that mutex; WriteCmpr similarly changes the rearm state and notifies without it. An acknowledge/rearm can therefore occur after Armed returned false but before the worker entered wait. The notification is lost and the worker remains asleep with SR0 and the timer armed.

## Deterministic reproduction

`check_epit_wakeup.py` extracts the actual production MatchLoop, Armed and WriteSr method bodies into `epit_wakeup_probe.cpp`. A test barrier is inserted immediately before the indefinite wait to force the notification-before-wait ordering. The adapter supplies an enabled divider, no-op timer arithmetic/IRQ callbacks, and an unlocked freeze guard; those are not claims of full hardware emulation. The test starts with OCIF1, pauses before wait, calls the real WriteSr(1), then allows the real wait to proceed. After100ms, SR0/Armedtrue but the polling count remains1. `maintenance_epit_wakeup.txt` reports `missed_wakeup=1`. Cleanup sets stop while holding the CV mutex and notifies, and the thread joins.

This establishes a reproducible lost-wakeup defect that produces the observed armed-timer/no-interrupt/CPU-WFI state. The exact historical notification ordering in the live run was not logged, and its timer worker stack was not captured before the configured timeout. The evidence identifies the timer/interrupt-progress failure and a concrete matching defect; it does not establish why the maintenance screen was originally selected.

No production changes or new device runs were made in this inspection. All diagnostic code and reports remain ignored.
