> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/render_deterioration_20260906/bin_lookahead_findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Submitted IB lookahead findings, 2026-09-06 14:14 run

Log: render_20260906_141428.log lines6256-6513 (lookahead),6514-7546 (draw state),7550 (fatal). Crash snapshot copied alongside log. Offline decode: bin_lookahead_decoded.txt; parser: ../decode_bin_ib.py.

At72.405708 seconds CERF rejected unsupported bin faceness reset, value80000003. The runtime helper remains C0053400 at9228F57C with count3, zero bin offset, RESET1/FETCH0/selector0, indices0/0/0. Face data0 and SU mode00890000 match prior capture.

The next submitted ordinary draw is now known, not inferred from guest construction:
- 9228F598: WAIT_REG_EQ, operands000005D0 00000000 00001000 00000001.
- 9228F5AC: DRAW_INDX_BIN, initiator0006C004, bin offset0, extent6, RESET0/FETCH0/selector0, index address90845000, index extent12bytes. Six indices submitted; their actual values were not captured.
- 9228F5C8: WAIT_FOR_IDLE.
- Further ordinary draws at9228F75C and9228F8E8 submit counts6 and18, bin offsets8 and16, with RESET0/FETCH0/selector0 as well. Interleaved dummy helpers also have RESET0/FETCH0.

No captured command changes PA_SU_FACE_DATA or PA_SU_SC_MODE_CNTL before these three ordinary draws. These are raw submitted commands, not evidence that any executed or rendered. The first intervening wait is already implemented in CERF's ScanIb.

Interpretation: the immediate following draw does not request faceness fetch/culling. The actual captured prefix therefore narrows the path to one with face writing/culling disabled, rather than a pending immediate faceness consumer. It corroborates guest bookkeeping that consumes RESET at the helper. It does not establish the hardware RESET effect, nor exclude later face consumers: capture is256dwords of3238remaining and ends within a SET_CONSTANT packet at9228F954. No future nested IB was followed.

Next implementation decision: determine whether a rigorously guarded non-faceness subset can preserve all observable behavior while rejecting every face producer/consumer before side effects, or obtain RESET semantics for real state emulation. Do not infer global no-op semantics from these three draws. Repeating the identical capture is unnecessary.

No production code or guest media changed during inspection.
