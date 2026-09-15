# SYNC 2 audio playback integration

On 2026-09-14, the integration branch produced music PCM from the USB MP3 image and Windows completed playback buffers. This verifies the software output path; nobody was physically present to judge speaker output or listening quality.

## Branches

All CPU and SDMA fixes below branch from `main` (`6391141f`). Their commits are applied to `codex/sync2-audio-integration-test`, now `cce81858`, alongside the existing ILP, entertainment, audio, and automatic ignition implementations.

| Branch | Standalone commits | Integration commits | Purpose |
| --- | --- | --- | --- |
| `codex/sync2-iim-probe-fix` | `c44818bf` | `933f5480` | Correct guest external-abort behavior for the MP3 wrapper's IIM probe |
| `codex/neon-vector-mulh` | `cc5d4eee` | `422738f6` | Implement vector VQDMULH and VQRDMULH |
| `codex/neon-vld1-all-lanes` | `057ed636`, `d1facbc5` | `bdbdfe5d`, `43e9ecf4` | Implement VLD1 single-element replication loads and regression coverage |
| `codex/sdma-active-status` | `56107d1f` | `cce81858` | Preserve channel-enable status while an asynchronous host sink owns playback |

The [MP3 wrapper IIM trace](SYNC-2-MP3-wrapper-IIM-probe) explains the first two blockers.

## VLD1 decoder blocker

After the vector multiply fix, execution stopped at `412EF498`, opcode `F4E30CAD`, a VLD1 all-lanes load. The new implementation loads one element, replicates it across one or two D registers, and applies the encoding's base-register update. Invalid encodings and alignment/translation failures raise the guest exception without partially modifying vector registers or the base register.

`tools/check_neon_load_all.py` links an actual x86 execution fixture against the Release Win32 build. It passed 54 replication combinations plus alignment faults, translation faults, and invalid encodings. The actual MP3 decoder subsequently ran beyond both NEON blockers.

## SDMA status was the final observed mute trigger

The audio player was already claiming the correct hardware event: channel 6, event 29, SSI1 transmit. Guest `DDKSdmaOpenChan` request numbers are not the hardware event indices. The event mapping did not need changing.

Production-default logging excludes `Periph`, so absence of an audio-open message in the earlier logs was inconclusive. Enabling `--log=Boot,Periph,Nkdbg,Caution` showed the channel claim and successful Windows `waveOutOpen` at 48 kHz, two channels, 16 bits.

Headless Ghidra analyzed the extracted `wavedev2_cs42448.dll` in local project `D:/Repositories/cerf/tmp/power_audio_re_20260914/wavedev`:

| Function | Observed behavior |
| --- | --- |
| `c1672fe0` | Calls `DDKSdmaStartChan`, enables the output route, and marks the driver stream active |
| `c1673fbc` | Reads the eight buffer-descriptor statuses, consumes completed output buffers, and replenishes the ring |
| `c1674290` | Checks bit `1 << channel` in the mapped SDMA register at offset `0x08`; if clear while the driver thinks output is active, logs `HALT IST underrun` and invokes the mute/stop path |
| `c16732b4` | Logs `Muting output stream`, disables output, and adjusts the driver's ring bookkeeping |

MCIMX51RM revision 1, section 52.12.3.3, Table 52-14 (printed page 52-50; PDF page 2278) identifies offset `0x08` as `STOP_STAT`. Reads return the HE channel-enable bits; writing one clears HE and HSTART for that channel. Table 52-15 on the following page describes HSTART setting HE.

CERF previously left `stop_stat_` zero when a host sink claimed a channel. The guest therefore diagnosed a stopped DMA channel immediately, even before Windows finished opening the audio device. This caused repeated halt/start/mute messages. The focused fix sets HE when a sink claims the channel, retaining it while that sink owns playback. Existing STOP_STAT writes and reset clear it. A buffer-completion interrupt alone does not stop the owned stream.

```mermaid
sequenceDiagram
    participant Guest as Guest wave driver
    participant DMA as CERF SDMA
    participant Audio as Host audio sink
    Guest->>DMA: HSTART channel 6
    DMA->>Audio: Claim SSI1 transmit ring
    DMA->>DMA: Set HE[6]
    Guest->>DMA: Read STOP_STAT
    DMA-->>Guest: HE[6] = 1
    Audio->>Audio: Play PCM through waveOut
    Audio->>DMA: Buffer completed
    DMA-->>Guest: Clear descriptor ownership and raise interrupt
    Guest->>DMA: Refill descriptor
```

`tools/check_sdma_active_status.py` passed against the combined Release Win32 objects. It checks initial idle status, active status after a claim, repeated starts, descriptor completion and interrupt acknowledgement, stopping a different channel, explicit stop, restart, and reset.

## Playback evidence

The unchanged test device uses the existing `sdimg/usb_music_small.img`, containing the Boston MP3s. No large image was copied. The dedicated test NAND was reused.

- `tmp/audio-sdma-status-playback.log`: successful channel claim and waveOut open; track position advanced to 159 seconds, with no `HALT IST` or `Muting output stream` recurrence.
- `tmp/audio-pcm-probe-playback.log`: a temporary, uncommitted integration-only probe captured PCM submitted to Windows and counted completion callbacks. Windows completed 1,920,000 bytes at 41.264 seconds; capture reached the same amount at 41.305 seconds. The successful device-open log rules out the silent timer fallback in this run.
- `tmp/audio-sdma-capture.wav`: ten seconds, 480,000 stereo frames, 48 kHz, 16-bit PCM. More than 99.98% of samples are nonzero; channel RMS values are approximately 6092 and 6193.
- `tmp/check_audio_capture.py`: comparison with an independent FFmpeg decode of `02 Higher Power.mp3` gave approximately 0.907 normalized correlation in the coarse, downsampled matching window. This identifies music corresponding to the source; it is not a claim of bit-exact decoding or a listening-quality assessment.

The capture code was removed after verification. It is not in any code commit. The final executable is rebuilt from the clean integration branch. Raw trace/capture artifacts remain local under `D:/Repositories/cerf/tmp`; documentation resides only in this wiki.

Final clean-build retest: `tmp/audio-final-clean-playback.log` (with no capture probe) records channel 6/event 29 claimed at 30.269 seconds and successful waveOut open at 30.418 seconds. Track position reached 42 seconds with no halt/mute recurrence. The integration working tree was clean.

## Reproduction

Build Release Win32 using MSVC 14.44.35207, `CerfMode=production`, and `CerfExtraDefines=CERF_DEV_MODE=0`. Run the existing `sync2_audio_test` device from the integration build directory:

```text
cerf.exe --device=sync2_audio_test --log=Boot,Periph,Nkdbg,Caution --log-file=D:/Repositories/cerf/tmp/audio-playback.log --flush-outputs --timeout=600
```

Run each `tools/check_*.py` regression from an x86 MSVC developer prompt after building. The checks reuse the build's exact linker dependencies and do not boot a ROM or copy a disk image.

Raw Ghidra outputs: `tmp/audio-halt-refs.txt`, `tmp/audio-mute-refs.txt`, `tmp/audio-dma-path.c`, and `tmp/audio-dma-start.c`. The Java `FindStringRefs` script finds the diagnostics; `DecompMany` produces the function bodies listed above. Read-only follow-up passes use `-process wavedev2_cs42448.dll -readOnly -noanalysis` in the `wavedev` project.

## Audible hum investigation (2026-09-14)

Status: reproduced in PCM; no root-cause fix established yet. The user reports a square-wave-like hum only while sound plays. Earlier source correlation established recognizable music, not clean decoding.

A temporary integration-only probe captured the bytes immediately before `WaveOutSink::Play`, plus submission time, descriptor address, buffer address, count, and ownership. The bounded test used `sync_2_runtime_nav`, the newly created `tmp/usb_music_small.img`, and the existing NAND without copying any disk image. Runtime log `tmp/audio-hum-run.log` identifies `02 Higher Power.mp3` at t+139.278351 and SSI1/channel 6/event 29 with eight descriptors at t+141.144727. Windows opened 48 kHz stereo 16-bit at t+141.329832. The process exited at its 180-second timeout.

### Captured evidence

- `tmp/audio-hum.pcm`: 30 seconds of little-endian signed 16-bit stereo PCM, 48 kHz.
- `tmp/audio-hum.csv`: 3,000 submissions, each 1,920 bytes (10 ms).
- 64 descriptors were not owned by SDMA when sampled. The existing player substituted zero blocks and advanced its ring position. The first such block is index 457, at 4.57 seconds in the concatenated capture. This establishes inserted silence, but does not by itself establish why the guest had not rearmed those descriptors.
- A pronounced periodic sawtooth-like component already exists in the initial owned buffers, before those substitutions. In the 0.1–0.2 second capture window the dominant non-DC FFT peak is around 1,380 Hz, with harmonics. Its standard deviation is about 1,250 sample units and mean about -2,446. The corresponding early source material independently decoded by FFmpeg is nearly silent (standard deviation about 3 sample units). Exact decoder delay differs; these are not sample-aligned error measurements.
- The frequency is consistent with a roughly 32-sample period at 44.1 kHz, but that is an investigative lead, not proof of a particular decoder operation.
- Submission intervals are quantized: median 15 ms, 95th percentile 16 ms, maximum 31 ms, with some back-to-back submissions. These are handoff timestamps, not hardware playback-position measurements.

The narrow-ring duplicate-queue hypothesis does not explain this run: the guest ring contains eight descriptors and the host queues four. The tone is present in the bytes handed to Windows, so host speaker hardware or Windows output alone cannot explain it. The current evidence does not distinguish guest MP3 synthesis from subsequent guest processing/resampling or an emulation error affecting either stage. No filter, rate change, or speculative instruction fix was applied.

### Ghidra trace and next discriminating capture

Headless Ghidra 12.1.2 imported the extracted `fsl_mp3_dec_wrapper.dll` into `tmp/audio-hum-re/decoder`. Raw disassembly is `decoder.asm`; selected decompilations and callers are `trace.c` in that directory.

- `FUN_412e9e84`, called at `412e75a4`, passes its third argument through the decode path as the PCM output buffer. Its existing probe-state check at `412ea13c` conditionally clears the first 0x240 bytes, as described in the IIM probe page. This pass did not measure that state at runtime.
- `FUN_412ef628`, called at `412ef614`, contains the output synthesis/narrowing sequence. At `412ef6b4` a rounded saturating narrowing produces 32-bit lanes; at `412ef6bc` a second narrowing produces 16-bit lanes. Stores at `412ef6c8` and `412ef6cc` write lanes 2 and 3 of D31 to the output pointers, using R8 for address increments. Similar sequences recur throughout the function.
- `FUN_412f3138`, called at `412f0648`, contains further signed scalar rounded multiply-high and structured stores. Static inspection alone does not prove which routines the observed playback executed.

The next trace must compare PCM on return from `FUN_412e9e84` with the captured post-processing SSI buffers. If the tone is already present there, trace the synthesis stores and their arithmetic inputs; otherwise trace the downstream resampler/mixer. Separately capture descriptor rearm/completion timing to explain the zero substitutions. Keep these as separate targeted fixes once demonstrated.

The capture instrumentation was removed from the integration source after the run. Its raw patch is retained at `tmp/audio-hum-re/capture.patch` for reproducibility; it is temporary instrumentation and must not be committed into the production code. No behavioral code change or fix branch resulted from this investigation.

### Decoder/SSI boundary capture follow-up

The simultaneous capture now places the distortion before the guest resampler. In `tmp/audio-boundary-reinsert.log`, the return-side hook at `412e75e0` fired at t+89.547770 with output VA `0CEB0040`, length 2,304 bytes, sample rate 44,100, and two channels. The hook reads the output pointer at `[R4+12]` and length at `[R4+16]`, after the wrapper's store at `412e75dc`. Rate/channels are `[R5+0x4c]` and `[R5+0x50]`. SSI opened at 48 kHz afterward.

`tmp/audio-hum-re/decoder-baseline.pcm` preserves 35.004 seconds of returned 44.1 kHz stereo PCM; `ssi-baseline.pcm` preserves 30 seconds at 48 kHz. In the decoder's 0.1–0.2 second left-channel window, mean is -2,447.48 and standard deviation is 2,962.02. Samples alternate between approximately zero and large erroneous negative values, for example `0,-5156,0,-5688,0,-6166,1,-6586`. FFT peaks include approximately 1,380 Hz and 22,050 Hz. In the SSI capture the same window has mean -2,447.60 and standard deviation 1,249.99, with the earlier 1,380 Hz sawtooth-like component. The high-frequency alternating component is already in decoder output; downstream resampling is not its point of origin. This does not yet identify a faulty CPU instruction or prove which earlier decoder stage first produced bad data.

The test device's local `cerf.json` now points its launch USB entry directly to `D:/Repositories/cerf/tmp/usb_music_small.img`, named `Music test tracks`. No image copy or symlink was needed. The first boot-mounted run did not reach playback under automated taps. Its log says indexing completed before the HMI initialized; the later UI still displayed `Indexing device`. The second run reached `Higher Power` playback after manual input was detected, without a confirmed automated eject/reinsert. A stale indexing label therefore must not be treated as proof that playback is blocked.

A further diagnostic registered PC hooks across `412ef248`–`412f0000` to collect GPR/vector snapshots and compare adjacent NEON arithmetic instructions with Unicorn 2.1.4 (Cortex-A8). The independent runner passed a narrowing-instruction smoke check, but `tmp/audio-instruction-run.log` reached its timeout without starting playback; no instruction snapshot capture or differential result exists yet. The exact instruction remains unresolved.

Raw reproducibility files are `tmp/audio-hum-re/audio_probe.cpp`, `boundary-capture.patch`, `compare_boundary.py`, and `check_steps.py`. The probe source and SSI capture modification were removed from the code tree afterward. These are temporary diagnostics, not production changes. The music-on-boot device configuration is retained.

### Maintenance-screen stall: EPIT lost wakeup (2026-09-14)

The reported live run used `tmp/ilp_gps_final.log` (not `tmp/ilp/_gps/_final.log`). It remained on scheduled system maintenance through the 1,000-second timeout. Guest timestamps stopped at 39,080 ms; the last guest log was at host t+51.610931. Host telemetry continued. There was no decoder-output hook event in this run.

Read-only process inspection, with brief thread suspension immediately followed by resume, established:

- Guest worker T29520 was in `ArmInterruptChannel::WfiHelper`, called from generated code for guest PC `80106a58`. The IRQ channel level was zero.
- EPIT1 worker T20764 was in `FreescaleEpitBase<0x73FAC000, iMX51>::MatchLoop` through `_Cnd_wait`, using an indefinite wait.
- EPIT1 CR was `023c0005` (enabled, output-compare interrupt enabled, high-frequency clock selected), SR was zero, LR was `ffffffff`, CMPR was `ed5d203f`, and baseline CNT was `ed5d6e40`. Its packed baseline remained unchanged across reads separated by tens of seconds despite the armed state.
- The busy host thread was `VirtualTimerList::ExpiryLoop` querying `VirtualClock::NowNs`; host CPU activity did not establish that the guest was making progress.

`MatchLoop` holds `cv_mtx_` when it checks `Armed()` and enters its condition-variable wait. Register writes previously changed atomic state and notified without acquiring that mutex. A rearm/clear notification could finish between the worker's unarmed check and its actual wait, leaving an armed timer asleep forever and CE idle without further system ticks.

Targeted branch `codex/epit-wakeup-race`, commit `b5defa41`, routes all EPIT notifications through a helper that acquires the wait mutex. This includes register writes, restore, and shutdown. The lock is released before joining the worker. The change applies to the shared i.MX31/i.MX51 EPIT model and does not alter timer registers or guest firmware. Integration cherry-pick: `404a5b7b` on `codex/sync2-audio-integration-test`.

`tools/check_epit_wakeup.py`, run from an x86 MSVC developer prompt after a Release build, compiles the real EPIT template into a focused test. It holds the wait mutex while a writer attempts notification, then enters the wait. Before the fix it failed the compare-rearm case with `blocked=0 woke=0`; after the fix all five tested paths passed: compare rearm, status clear, load, control, and shutdown. The fixture uses a distinct template base to avoid linking an older instantiated body from existing build objects. Integration build completed with 12 succeeded and zero failed. In `tmp/epit-wakeup-audio-test.log`, the guest continued through the full 180-second run: its reported time reached 243,587 ms at host t+179.683008 instead of remaining at 39,080 ms. This verifies continued guest scheduling beyond the observed stall; it is not a statistical stress test of every possible timer interleaving.

The decoder PC/PCM probe currently remains in the ignored `cerf/tracing/sync_2/audio_probe.cpp` while the audio investigation continues. It must be removed before the final production build. The local `tmp/audio-hum-re` sampling scripts are temporary investigation tools, not shipped code.

The follow-up arithmetic check exercised 482 instruction encodings from the synthesis address range with 30 input sets each. All 14,460 results matched Unicorn, including vector register contents and FPSCR. This narrows the investigation but does not cover memory transfers, upstream decoder stages, or actual runtime inputs. The 180-second integration run did not reach playback, so no new decoder instruction capture was produced. UI automation was obstructed by an app-picker dialog; attempting to inspect that app timed out awaiting Computer Use approval.

The next boot (`tmp/audio-trace-continue.log`) again reached the home screen and remained active through its 180-second timeout. Guest time reached 233,418 ms at host t+179.980860. Automated clicks and a drag reached the visible window but did not open entertainment or start playback. No new instruction snapshots were created; this is an input/test limitation, not evidence that decoding stalled.

A separate differential memory check extracted 235 unique VLD1–VLD4/VST1–VST4 encodings from DLL offsets `f248`–`14000` and exercised each with 30 randomized vector/memory states. All 7,050 cases matched Unicorn 2.1.4 on Cortex-A8 for D0–D31, R0–R14, and the entire 512-byte test memory region, including writeback and single-lane PCM stores. The fixture uses CERF's actual decoder, generated x86 code, and memory helpers. These are isolated instructions with aligned, identity-mapped memory; they do not cover actual guest mappings, block transfers such as VLDM/VSTM, or decoder instruction sequences. Raw runners are `tmp/audio-hum-re/check_memory.cmd`, `check_memory.py`, and `memory.cpp`. The live decoder trace remains the next discriminating test; no audio behavior change was justified by these passing checks.

### Audible hum resolved: scalar VDUP

The live 50,000-record decoder capture exposed a misdecode at `412EF4F4`, instruction `F3F48C0A` (`VDUP.32 D24,D10[0]`). With D10 zero, CERF produced `000F000F000F000F` in D24 instead of zero. Across 37,520 comparable non-memory vector instructions, all 96 mismatches were at that instruction. Scalar VDUP was routed into the unary count-leading-sign-bits decoder. The earlier arithmetic and load/store checks had not covered scalar duplication.

Branch `codex/neon-vdup-scalar`, commit `dfd9580d`, adds scalar duplication dispatch and semantics; integration cherry-pick is `96f8ce40`. The regression covers 640 size/lane/register overlap/invalid encoding combinations. The user confirmed playback has no buzz after the correction. This resolves the reported audible hum; it is not a claim that every decoder instruction is validated. The remaining failed ILP writes are investigated separately in [Entertainment ILP gaps](SYNC-2-entertainment-ILP-gaps).

The ignored decoder PC/PCM probe was removed from the production source tree after the user confirmed the buzz was gone. Its raw copy remains in `tmp/audio-hum-re/audio_probe.cpp` for reproducibility; it is not part of the widget change or a shipped diagnostic. The integration rebuild accompanying the media-status widget removes the probe from the executable.
