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

The next implementation should model a guest-visible fault for this unsupported IIM access, allow CE's existing exception handler to execute, and serve the documented revision-register reads. Returning zero for every read gives zero caught exceptions; making all three reads fault gives three. Both fail the observed one-exception contract. The scope should remain specific to grounded device behavior; this trace does not justify converting every unknown peripheral access into an abort.

CERF already has ARM external-abort machinery for other memory failures, but a correct peripheral-to-guest exception route, precise PC propagation, revision values, and resumed decoder behavior still require implementation and runtime validation. No production code or guest binary was patched during this trace.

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
