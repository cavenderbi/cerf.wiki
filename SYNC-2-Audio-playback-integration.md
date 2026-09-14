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
