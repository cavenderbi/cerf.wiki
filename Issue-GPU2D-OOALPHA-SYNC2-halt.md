# Issue draft: SYNC 2 climate interaction halts GPU2D rasterizer on zero-alpha OOALPHA output

Target repository: https://github.com/cavenderbi/cerf

## Summary

A SYNC 2 touchscreen run terminates with fatal code 1 when the GPU2D rasterizer encounters zero output alpha with nonzero output RGB while OOALPHA unpremultiplication is enabled. This is an explicit CERF model halt, not evidence of a host graphics-driver crash.

## Observed run

- Observed September 13, 2026, using Release/Win32 and device `sync_2_runtime_nav`.
- Investigated checkout: branch `sync2-ilp-signals`, commit `89ee78f42d913b0b7b46616fa7881ad3090e02bb`. The exact executable commit was not independently recorded in the supplied log.
- Runner requested 1000 seconds; CERF exited with code 1 after approximately 121.4 seconds.
- Run log: `tmp/ilp_gps_final.log` (902855 bytes).
- Crash snapshot: `build/Release/Win32/cerf.crash.log`.

Selected log lines from 8449–8459 (intervening unsupported ILP traffic omitted):

```text
[t+120.626840s][T4184] [BOARD] [VMCU] ILP decoded tid=1473 id=0x020001E5 value=13 mapped=1
[t+120.626851s][T4184] [BOARD] [VMCU] ILP completed tid=1473 outcome=0 records=1
[t+120.767488s][T4184] [CAUTION] [GPU2D-RAST] OOALPHA divide on zero-alpha nonzero color prog=0x0281A804 - not modeled
[t+120.767502s][T4184] [CAUTION] CERF is halting (fatal code = 1)
[t+120.767505s][T4184] [CERF] this run ends here; the crash tail is in cerf.crash.log
```

The last accepted climate request was Auto (`0x020001E5`, value 13). This is an observed sequence, not a confirmed causal relationship or a minimal reproducer. Reproduction frequency is unknown.

## Relevant implementation

- `cerf/socs/imx51/imx51_gpu2d_rasterizer.cpp`, `BlendPixel`, lines 105–110: computes output alpha/RGB, then calls `HaltBlend` when OOALPHA is enabled, alpha is zero, and any RGB channel is nonzero.
- `cerf/socs/imx51/imx51_gpu2d_blend.h`: decoding the logged color program gives the source-over expression `source + destination * (1 - source alpha)`.
- `cerf/socs/imx51/imx51_gpu2d_vg_fill.cpp`, lines 130–136: supplies the paint, OOALPHA flag, destination-premultiplication flag, and separate alpha/color programs to the rasterizer.
- `cerf/socs/imx51/imx51_gpu2d_image_paint.cpp`, lines 140–144: a sibling OOALPHA path sets zero-alpha output to transparent black. This discrepancy is an investigation lead, not proof of the Z160 hardware's required behavior.
- `cerf/boards/ford_sync2/ford_sync2_climate_controller.cpp`, `ApplyOne`: front-button value 13 selects Auto; result 0 is Accepted.

## Expected outcome and investigation

The emulator should render this guest workload using behavior grounded in the Z160/OpenVG references or the guest driver. The current evidence does not establish whether the unexpected pixel originates in paint preparation, coverage rounding, destination premultiplication, alpha-program evaluation, or the treatment of zero-alpha results.

Capture the source and destination pixels before and after preprocessing, coverage, both blend programs, relevant configuration flags, output channels, and destination pixel location at the failing operation. Use that evidence to identify the cause before changing the zero-alpha behavior. Simply removing the halt or copying the sibling path's behavior is not yet justified.

A completed fix should include a focused reproduction of the captured blend inputs and a repeat of the SYNC 2 interaction without the halt, with the resulting rendering checked.

## Other messages in the same run

The crash tail also records an ILP subscriber-table overflow. Several climate requests were rejected as unsupported or unavailable. Neither is established as the cause of this GPU halt; they should be tracked separately.

The source logs are local and are not attached to this draft. No ROM or disk images are required in the issue report.
