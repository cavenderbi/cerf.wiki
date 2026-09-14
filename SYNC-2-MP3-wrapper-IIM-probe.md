# SYNC 2 MP3 wrapper: IIM exception probe

## Finding

The USB playback halt at physical address `0x83F98054` comes from an intentional, exception-guarded chip probe inside Freescale's MP3 decoder wrapper. The wrapper checks the number of caught exceptions, rather than a useful value returned from offset `0x54`. CERF currently terminates the host process on this unsupported peripheral read, preventing Windows CE from running the wrapper's exception handler.

This is reconstructed guest software behavior. The public manual does not define offset `0x54`, and no physical board measurement has been made. Given that the other two probed offsets are documented registers, `0x54` is the strongly supported candidate for the one expected fault.

## Binary and runtime evidence

- ROM: `EA5T-14D544-BA.sec`.
- Module: `fsl_mp3_dec_wrapper.dll`, preferred base `0x412E0000`, image size `0x19000`.
- SHA-256: `ad33e3d3e903b15e592c141e906c0eadc4aeb4afdaecb9a0e8f3968136fdfae1`.
- Embedded build identification: `BLN_MAD-MMCODECS_MP3D_ARM_02.13.00_WINCE_CORTEX-A8`, built December 5, 2012.
- Integration branch: `codex/sync2-audio-integration-test`, commit `193bdff3`.
- Runtime log: `D:/Repositories/cerf/tmp/audio-integration-playback.log`.

The runtime accepts the APIM/Aux_ExtSource request, deallocates AM/FM, grants APIM, opens `\USB Disk\TRACK2.MP3`, and initializes the guest's 44.1-to-48 kHz resampler. The read then reaches CERF's `FreescaleIimBase::ReadWord`, falls through the register/shadow decoder, and calls `HaltUnsupportedAccess`. The fatal stack confirms this path. No host `waveOut` opening is logged.

## Call chain and result

```mermaid
flowchart TD
    A[Decoder initialization: 0x412E95A4] --> B[Mapped hardware probe: 0x412EA818]
    B --> C[Three guarded reads: 0x412EA658]
    C --> D{Exactly one caught exception?}
    D -->|Yes, mode 2| E[Set decoder state byte at +0x5D8 to 1]
    D -->|No| F[Try alternate hardware probe: 0x412EA468]
    F --> G[Preserve final probe state]
    E --> H[Decode routine: 0x412E9E84]
    G --> H
    H --> I{State byte equals 1?}
    I -->|No| J[Zero 0x240 bytes of output buffer]
    I -->|Yes| K[Skip this output-clearing step]
```

`0x412E95A4` initializes a three-byte temporary with bytes 1 and 2 equal to 0 and 1 respectively. At `0x412E967C` it calls `0x412EA818` with that temporary and mode **2**. The helper establishes access through the WMD driver, obtains a mapping using `DeviceIoControl` code `0x620004` with inputs `0x2000, 0x1234`, and serializes the probe with a mutex. This trace does not reconstruct the WMD driver's implementation; the runtime IIM access corroborates the mapped target.

The helper first calls `0x412EA658`. On failure (return 1), it tries `0x412EA468`. A successful probe XORs temporary byte 1 with byte 2, changing byte 1 from 0 to 1. Initialization copies this byte into decoder state offset `0x5D8` at `0x412E968C`; it does not use the helper's return value as the decoder initialization return code.

At `0x412EA13C`, decode routine `0x412E9E84` loads this state byte. If it is not 1, the path at `0x412EA148–0x412EA154` clears **0x240 bytes** starting at its output-buffer argument. This is a specific output-clearing operation, not proof that every eventual output byte would be silent.

## Guarded reads and exception scopes

`0x412EA658` resets the exception counter at `0x412F4760`. Each read arms a flag at `0x412F4768`; its exception handler increments the counter and clears the flag. The wrapper also sets and later clears mask `0x12` in the thread-associated structure returned by coredll ordinal 2528. The API name and meanings of those bits are not established here.

| Read instruction | Mapped offset | Physical address in this run | Exception handler |
| --- | --- | --- | --- |
| `0x412EA6B4: ldr r3,[r8,#0x54]` | `0x54` | `0x83F98054` | `0x412EA6C0` |
| `0x412EA6F4: ldr r3,[r8,#0x24]` | `0x24` | `0x83F98024` | `0x412EA700` |
| `0x412EA734: ldr r3,[r8,#0x20]` | `0x20` | `0x83F98020` | `0x412EA750` |

The scope table at `0x412F1050` contains three records. Their guarded ranges are `[0x412EA6AC,0x412EA6BC)`, `[0x412EA6F0,0x412EA6FC)`, and `[0x412EA730,0x412EA74C)`. The corresponding filters at `0x412EA808`, `0x412EA7FC`, and `0x412EA7F0` all return 1, selecting their exception handlers. This confirms that the otherwise disconnected handler blocks in Ghidra are real exception paths.

At `0x412EA7B8–0x412EA7C0`, mode 2 requires the exception count to equal **1**. Values read from `0x54` and `0x24` do not determine this branch. Mode 0 additionally considers `PREV[7:3]`; that is not the observed decoder call's mode.

The alternate probe at `0x412EA468` reads `PREV` repeatedly and may read offset `0x1100`. It is a distinct fallback, not evidence that making all IIM reads return zero would work. With successful constant-zero `PREV` reads, its repetition condition fails and it returns failure.

## Why the decompiler alone was misleading

The initial decompilation omitted the `0x54` and `0x24` loads because their ordinary-path values are overwritten, and it did not connect the exception handlers to the normal flow. ARM disassembly plus the scope table preserve the actual behavior. Do not infer the absence of these reads from `mp3_fault.c` alone.

The crash log reports guest PC `0x412EA6A0`; the actual instruction reading offset `0x54` is `0x412EA6B4`. A repair must preserve the faulting instruction's precise PC so CE can select the correct guarded scope. The origin of the logged-PC discrepancy is not fully traced here.

## Hardware manual and implementation consequence

The local `references/imx51/MCIMX51RM.pdf` is the i.MX51 reference manual, revision 1. Table 41-2 (PDF pages 1141–1142) documents `PREV` at offset `0x20`, `SREV` at `0x24`, and control registers through `SaharaEn5` at `0x50`; it does not define `0x54`. Section 41.2.3.9/10 (PDF page 1151) describes the two revision registers. AUDMUX and SSI audio routing/transfer are separate blocks in chapters 17 and 56.

The implementation models a guest-visible fault for this IIM probe access and serves the documented revision-register reads so CE can execute its existing exception handler. Returning zero for every read gives zero caught exceptions; making all three reads fault gives three. Both fail the observed one-exception contract. The scope should remain specific to grounded device behavior; this trace does not justify converting every unknown peripheral access into an abort.

The trace itself did not patch production code or the guest binary. The subsequent implementation and its validation are described below.

## Implemented fix (2026-09-14)

Code commit `c44818bf` on `codex/sync2-iim-probe-fix` branches directly from main commit `6391141f`. Its worktree is `D:/Repositories/cerf/tmp/sync2-iim-probe-fix`. It has no dependency on ILP, entertainment, audio, or automatic-ignition branches and changes no saved-state layout.

The production diff adds 48 lines and removes 10 across seven files:

- `Imx51Iim::ReadCausesExternalAbort` identifies the reserved word at `0x83F98054` (including byte/halfword lanes) as a modeled external read abort. This is the behavior inferred from the wrapper's exception contract; the manual's omission of offset `0x54` alone is not a hardware measurement proving that behavior.
- `PeripheralDispatcher::TryRead` returns failure only for an explicitly modeled peripheral read abort. Other unsupported accesses retain their existing fatal behavior. The existing direct dispatcher/DMA interfaces are unchanged.
- `ArmRoutedAccess` sets DFAR and DFSR through the existing `ArmMmu::RaiseAbort`, clears pending MMIO, and propagates failure to routed/wide callers. Its JIT load helper returns success in EDX and data in EAX; both word/byte and halfword/signed emitters test success before committing the destination or writeback. The existing abort tail supplies the decoded instruction's address, not the stale PC in the CPU state.
- IIM `SREV` reads as `0x10`, corresponding to i.MX51 silicon 3.0 in Linux's [`get_mx51_srev`](https://kernel.googlesource.com/pub/scm/linux/kernel/git/stable/linux-stable-rc/+/b8dcdab36f5394a09b66516057cccf61a81a3877/arch/arm/mach-imx/cpu-imx5.c). `PREV` reads as a stable zero placeholder. Its actual product/vendor value is not established; the observed mode-2 path only requires a successful read. Mode 0 and the unstable-PREV fallback are not claimed to be implemented.

A physical-address mapper rejection alone would have been insufficient: valid reads can cache the same IIM page as MMIO, after which accesses bypass the mapper. Checking at peripheral dispatch covers both cold walks and cached routes.

### Validation

The complete Release Win32 production build passed with MSVC `14.44.35207`. `tools/check_iim_probe.py` then compiled and linked `tools/tests/iim_probe.cpp` against that build's production objects. Run it from an x86 MSVC developer prompt after building:

```text
python tools/check_iim_probe.py
```

The harness wires the CPU services without booting a ROM or starting the UI. It executes the real emitted x86 load paths, the real page walker/dispatcher/IIM implementation, and the ARM CPU's data-abort entry logic. Checks passed for:

- MMU disabled, cold translated access, and an IIM page already cached as MMIO.
- Word, byte, halfword, signed-byte, and signed-halfword loads, including pre/post-index writeback; successful revision loads still commit their data and writeback.
- Fault PC `0x412EA6B4` despite CPU R15 initially containing block PC `0x412EA6A0`; `LR_abt=0x412EA6BC`, abort mode/vector `0x10`, `DFSR=8`, and DFAR equal to the faulting virtual address.
- Faults preserving the load destination/base register and clearing pending MMIO; routed and wide accesses propagate failure.
- The sequence `0x54, 0x24, 0x20` returning exactly one fault, with revision/fuse-shadow reads still succeeding afterward.

This is CPU/peripheral regression validation, not a rerun of WinCE's SEH machinery or the complete MP3 decoder. It does not yet prove resumed decoder state `+0x5D8=1`, audible playback, or resolution of later audio-path issues. The combined run below subsequently exercised WinCE playback. No image was copied or modified for the standalone harness checks.

## Combined audio test (2026-09-14)

The fix was cherry-picked cleanly onto `codex/sync2-audio-integration-test` as commit `933f5480`, on top of integration merge `193bdff3`. This combines ILP groundwork, entertainment arbitration, audio playback, automatic ignition, and the IIM fix. The complete Release Win32 production build passed with MSVC `14.44.35207`; `check_sync2_entertainment.py`, `check_sync2_power.py`, and `check_iim_probe.py` all passed on the combined branch.

The run reused the existing `sync2_audio_test` device/NAND and `sdimg/usb_music_small.img`; no large image was copied. The guest automatically reselected the previously used USB track, so no playback-button input was needed. The process was launched with `--device=sync2_audio_test --flush-outputs --timeout=900` and a dedicated log.

| Host elapsed time | Evidence |
| --- | --- |
| 24.822 s | `RAC: ResourceUpdate: Front, APIM, Aux_ExtSource, Granted` |
| 25.248 s | DirectShow rendering `\USB Disk\TRACK2.MP3` |
| 26.692 s | Freescale MP3 decoder build banner |
| 26.743 s | Guest AudioRouter output opened, line 5; AUDMUX ingress 0 to egress 4; 44.1 kHz source to 48 kHz stereo 16-bit sink |
| 26.781–26.819 s | `WM_TRACK_STARTED` sent and handled |
| 26.824 s | Halt on unsupported instruction `0xF32CCB60` at `0x412EF370` |

The previous fatal read of IIM `0x83F98054` did not recur. Execution advanced into the decoder's NEON processing, but this run did not inspect the private decoder state byte at `+0x5D8`. There was no `[iMX51-Audio] claim` or `waveOut opened` message before the halt, so host PCM delivery and audible playback remain unverified.

Read-only Ghidra disassembly of the same wrapper identifies the new instruction as:

```text
412EF370  VQRDMULH.S32 q6,q6,q8
412EF374  VQRDMULH.S32 q7,q7,q10
412EF378  VQRDMULH.S32 q2,q2,q13
412EF37C  VQRDMULH.S32 q3,q3,q15
```

`ArmNeon3RegSameDecoder::Decode` explicitly routes the vector `VQDMULH`/`VQRDMULH` encoding (`opc=0xB`, `c=0`) to `PlaceNeonUnimplemented`. The existing `ArmNeon2RegScalar::HandleScalarMulhSat` covers the separate by-scalar encoding. This is a newly exposed CPU instruction gap, not a recurrence of the IIM fault. Supporting the vector form is the next prerequisite for testing farther into playback; this test did not modify that implementation.

The crash dialog also listed an earlier ILP subscriber-table-full warning; the terminating reason in the log is the unimplemented NEON instruction above. The failed test process was closed after preserving its logs.

Local evidence:

- `D:/Repositories/cerf/tmp/audio-iim-combined-build.log`
- `D:/Repositories/cerf/tmp/audio-iim-combined-playback.log`
- `D:/Repositories/cerf/tmp/audio-iim-combined-crash.log`
- `D:/Repositories/cerf/tmp/power_audio_re_20260914/mp3_combined_next_fault.txt`

## NEON vector multiply fix and retest (2026-09-14)

`codex/neon-vector-mulh` branches directly from main `6391141f`, with implementation commit `cc5d4eee`. It implements vector `VQDMULH` and `VQRDMULH` in the existing three-register SIMD decoder/emitter/handler: 16/32-bit signed lanes, D/Q forms, cumulative FPSCR.QC saturation, and in-place destination/source overlap. Invalid sizes and odd Q-register encodings still raise guest UNDEFINED. The production diff is 32 added lines and one removed across four existing files; it adds no services or saved-state fields.

Arithmetic follows Arm's [VQ{R}DMULH reference](https://documentation-service.arm.com/static/5f3fa899428f7a6b3328fd44), section 4.71. The handler computes the signed product with an optional rounding bias and shifts by `esize-1`; avoiding an explicit doubling keeps even the minimum-times-minimum case within signed 64-bit range. Results above the signed lane maximum saturate and set sticky QC. Rounding ties go toward positive infinity.

The full standalone Release Win32 build passed with MSVC `14.44.35207`. `tools/check_neon_mulh.py` generates an independent arbitrary-precision Python oracle and links `tools/tests/neon_mulh.cpp` with the production build objects. It executes the real decoder, emitter, and generated x86 code. All **18,592** arithmetic cases passed, covering boundary/random values, both operations and lane sizes, D/Q forms (including legal odd D registers), source/destination aliasing, untouched registers, and sticky QC/other FPSCR flags. The harness also executes the four original MP3 vector opcodes and checks ten invalid encodings against the guest UNDEFINED path.

The commit was cherry-picked onto `codex/sync2-audio-integration-test` as **`422738f6`**. The combined Release build and the same instruction harness passed. Retesting the existing `sync2_audio_test` device with the same music image automatically started `TRACK2.MP3` again; neither image was copied.

This run passed the prior `VQRDMULH` halt and reached a new unimplemented instruction at **25.368 seconds**:

```text
opcode F4E30CAD
412EF498  VLD1.32 {d16[],d17[]},[r3]!
412EF49C  VQRDMULH.S32 q5,q9,q8
412EF4A0  VQRDMULH.S32 q3,q15,q8
```

Read-only Ghidra disassembly identifies this as the single-element-to-all-lanes VLD1 form, with writeback. `ArmNeonLoadStoreDecoder::Decode` explicitly routes the `A=1, B=11xx` load family to `PlaceNeonUnimplemented`. Supporting that load is the next prerequisite; this branch does not implement it. Track-start messages were emitted, but there was still no host audio claim or `waveOut opened` message before the halt. Audible playback remains unverified. The failed test process was closed after its logs were preserved.

Local evidence:

- `D:/Repositories/cerf/tmp/neon-vector-mulh-build.log`
- `D:/Repositories/cerf/tmp/audio-neon-combined-build.log`
- `D:/Repositories/cerf/tmp/audio-neon-combined-playback.log`
- `D:/Repositories/cerf/tmp/audio-neon-combined-crash.log`
- `D:/Repositories/cerf/tmp/power_audio_re_20260914/mp3_after_mulh_fault.txt`

## Reproduction

Ghidra 12.1.2 imported and analyzed the 79,360-byte extracted wrapper into project `mp3_wrapper` under `D:/Repositories/cerf/tmp/power_audio_re_20260914`. Subsequent passes used `-process fsl_mp3_dec_wrapper.dll -readOnly -noanalysis` and the existing Java scripts in that directory's `scripts` folder.

Raw local artifacts:

- `mp3_import.log`, `mp3_fault.c`, `mp3_fault_disasm.txt`, `mp3_fault_refs.txt`: fault function and direct caller.
- `mp3_callers.c`, `mp3_callers_disasm.txt`, `mp3_callers_refs.txt`: mapping helper and initialization caller.
- `mp3_probe_chain.c`, `mp3_chain_disasm.txt`, `mp3_chain_refs.txt`: initialization, mode 2, and fallback.
- `mp3_exception_scopes.json`: scope records decoded directly from PE bytes; all three load opcodes were checked against the binary.
- `mp3_state_uses.txt`, `mp3_decode_gate.c`, `mp3_decode_gate_disasm.txt`: output-buffer consequence of the probe result.

A read-only follow-up command is:

```powershell
& 'C:\Users\brand\Tools\ghidra_12.1.2_PUBLIC\support\analyzeHeadless.bat' `
  'D:\Repositories\cerf\tmp\power_audio_re_20260914' mp3_wrapper `
  -process fsl_mp3_dec_wrapper.dll -readOnly -noanalysis `
  -scriptPath 'D:\Repositories\cerf\tmp\power_audio_re_20260914\scripts' `
  -postScript DecompMany.java 'D:/Repositories/cerf/tmp/power_audio_re_20260914/mp3_probe_chain.c' `
  412E95A4 412EA818 412EA658 412EA468 412E9E84
```

## Subsequent playback result

The VLD1 decoder blocker and the following SDMA channel-status mute loop are fixed in the integration branch. See [SYNC 2 audio playback integration](SYNC-2-Audio-playback-integration) for the completed driver trace, isolated branches, regression checks, and verified PCM output.
