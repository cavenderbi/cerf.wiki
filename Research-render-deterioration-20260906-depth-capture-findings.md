> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/render_deterioration_20260906/depth_capture_findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Captured Navigation depth draw, 2026-09-06 11:23 run

Source: render_20260906_112337.log lines6147–7182 contains a complete
DEPTH-DRAW begin/end block. Original fatal follows at75.075747 seconds.
Crash snapshot preserved as render_20260906_112337.crash.log.

Observed registers:

| State | Raw value | Interpretation |
|---|---|---|
| RB_DEPTHCONTROL | 0000007E | depth/write/early enabled; ALWAYS; stencil disabled |
| RB_DEPTH_INFO | 00010000 | format0 = DEPTHX_16, base offset65536 |
| RB_SURFACE_INFO | 00000100 | pitch256 |
| RB_COLOR_INFO | 00000202 | color format2, swap1, base0 |
| screen scissor BR | 00800100 | x256,y128 |
| window scissor TL/BR | 002A0000 / 01BA0320 | x0,y42 / x800,y442 |
| RB_COLOR_MASK | 0000000F | color writes enabled too |
| VTE | 0000043F | matches guest clear sequence |
| viewport Z scale/offset | 3F800000 / 00000000 | 1.0 / 0.0 |
| mode | 00000004 | ordinary render mode |
| copy controls2318–231D | all zero | no copy-clear controls active |

Position exports: (-1,+1,1,1), (+1,+1,1,1), (-1,-1,1,1).
Pixel program: 00000000 1001C400 20000000 140F8000 00000000 22000000.

High confidence: this is consistent with the traced librenderboy clear routine,
including its viewport-based clear-depth generation. It is not a stencil clear,
nor a depth-only draw: the color mask is enabled. Runtime caller identity is not
captured, so provenance is inferred from matching state and geometry.

The256x128 two-byte color footprint is65536 bytes; depth starts immediately after
it. A same-size depth footprint ends at131072 bytes, matching CERF's128KiB GMEM.
This strongly matches the guest's shared color/depth render-bin allocation.
It does not by itself establish the per-pixel physical address permutation.
Window scissor further restricts coverage; do not clear the entire allocation.

The captured depth is exactly1.0. Fractional quantization/tie rounding and24/8
packing are not prerequisites for this draw's endpoint clear. They remain relevant
to later geometry and other formats. Implement actual depth writes and retain
shared GMEM bytes across draws/copies; removing the rejection alone is incorrect.

Definitions checked against pinned NXP yamato_registers.h RB_DEPTH_INFO and
yamato_enum.h DepthformatX; guest provenance in tmp/depth_guest_trace_20260906.md.
