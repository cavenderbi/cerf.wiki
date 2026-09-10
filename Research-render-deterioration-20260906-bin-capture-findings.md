> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/render_deterioration_20260906/bin_capture_findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Bin draw capture: 2026-09-06 12:16 run

Source: render_20260906_121612.log lines 6527-7558; fatal at 7562, t+96.153966s. Matching crash tail preserved alongside the run.

Packet at 0x9228F57C: C0053400, six payload dwords, IB source, MMU config 1.
Payload: 00000000 0003C004 00000000 80000003 90846050 00000006.
Actual 16-bit indices: 0,0,0. Bin base: 93661000.
PA_SU_FACE_DATA (0C86): 0. PA_SU_SC_MODE_CNTL (2205): 00890000.

## Conclusions

High confidence: runtime matches librenderboy helper 0x41CD160C mode-2 reset signature, including zero bin offset, three zero indices, six-byte extent, and initiator. See ../bin_guest_20260906.md for original ARM source locations. This is a deliberately generated degenerate triangle helper.

High confidence: 80000003 is count 3, reserved bits zero, FACENESS_RESET set, FACENESS_FETCH clear, per pinned NXP VGT_BIN_SIZE definition (../faceness_semantics_20260906.md). CERF's high-byte extent rejection treats this documented control bit as invalid. No evidence here points to lost command framing or corrupt index interpretation.

The captured SU mode has FACE_WRITE_ENABLE, FACE_KILL_ENABLE, ZERO_AREA_FACENESS, and CLAMPED_FACENESS all clear. Initiator FACENESS_CULL_SELECT is NONE. This narrows the immediate path: neither explicit face-stream writing nor face-fetch culling is enabled at this draw. It does not prove that RESET has no persistent effect on subsequent commands.

No general faceness layout or reset-cursor semantics established. Next implementation should split low extent from defined controls and reserved bits, preserve reset state semantics, and retain explicit rejection for unsupported face producers/consumers. Do not globally mask and ignore upper bits. The existing identical-index early return is downstream of the bad extent guard, so this helper never reaches it.

Guest PC/LR C101B9C8/C101664C match the submission-time fatal context; these are not evidence that the CPU is executing the user-mode packet builder when the GPU rejects it.

No production changes or additional guest run performed during this log inspection.
