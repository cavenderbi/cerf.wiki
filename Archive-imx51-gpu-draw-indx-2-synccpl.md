> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_review_20260904/snapshots/main/files/docs/sync2/imx51_gpu_draw_indx_2_synccpl.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SyncCPL GPU crash: PM4 `DRAW_INDX_2` (2026-08-29)

## Scope

This records the disposable-clone crash while the normal visible SYNC II
Properties / `SyncCPL.cpl` Control-Panel applet was running.  It is an
emulator GPU-coverage finding, not a navigation/provisioning result.  No
guest registry, NAND image, or emulator behaviour was changed for this
investigation.

## Observed failure

`tmp/sync2_pr_stack/build/Release/Win32/devices/sync_2_pro_synccpl_na/`
`synccpl_hmi_substitute_interactive.log` records, at `t+49.218595s`:

```text
guest PC=0xC101B9C8
Imx51Gpu3d rejected IB opcode at 0x9247E440 (value 0xC0073600)
```

Immediately before the fault the log has several normal DirectDraw stretch
blits for the SyncCPL window (`DDRAW-STRETCHBLIT` rectangles at 49.183--
49.215s).  Thus the strongest supported attribution is: rendering the
visible applet exercises an i.MX51 Z430 3D command-stream path that ordinary
HMI operation had not required.  The practical trigger identified during the
interactive run is **stock WinCE scrollbar rendering** in that foreground
Control-Panel window.  This must remain scoped as a graphics-coverage issue:
it is not caused by selecting a SyncCPL provisioning mode, and it says nothing
about NavPlugin provisioning or the navigation SD path.  The log alone does
not prove which preceding DirectDraw blit emitted the PM4 packet.

## Packet decoding

CERF's own A2xx PM4 decoder (`cerf/socs/imx51/imx51_gpu3d_regs.h`) defines a
type-3 packet as:

```text
type    = header >> 30
opcode  = (header >> 8) & 0xff
count   = ((header >> 16) & 0x3fff) + 1
```

For `0xC0073600` this yields:

| Field | Value |
| --- | --- |
| packet type | `3` (`0b11`, command packet) |
| opcode | `0x36` |
| payload count | `8` dwords |
| instruction-buffer address | `0x9247E440` |

The authoritative-era KGSL PM4 header defines opcode `0x36` as
`PM4_DRAW_INDX_2` ([kgsl_pm4types.h](https://android.googlesource.com/kernel/msm.git/%2B/13f48bab99340d9359d1c077c89012f0824a79e8/drivers/video/msm/gpu/kgsl/kgsl_pm4types.h)).
That same source defines the type-3 packet construction convention used above.
The i.MX51's A200/Z430 lineage is also independently consistent with the
A2xx command format ([Linux A2xx catalogue](https://codebrowser.dev/linux/linux/drivers/gpu/drm/msm/adreno/a2xx_catalog.c.html)).

## Why CERF rejects it

`Imx51Gpu3d::ScanIb` in `cerf/socs/imx51/imx51_gpu3d.cpp` recognizes only
`kPm4OpDrawIndx` (`0x22`) for a draw command and dispatches it to
`HandleDrawIndx`.  That handler intentionally supports only CERF's known C2D2
four-vertex, fixed-function surface-copy form.  It has no `0x36` case, so the
otherwise valid `DRAW_INDX_2` packet falls through to the deliberate
`HaltUnsupportedAccess("IB opcode", ...)` guard.

This is therefore a missing GPU command implementation/translation, not an
invalid opcode emitted by SyncCPL and not evidence of a SyncCPL provisioning
or NavPlugin fault.  `DRAW_INDX_2` must not be blindly routed through the
current `DRAW_INDX` handler: its eight-dword payload and draw semantics need
to be decoded against the A2xx/KGSL packet definition and the packet's actual
payload captured first.

## Safe next investigation boundary

Before implementing any emulation behaviour, add a diagnostic-only IB packet
dump for this opcode (header plus its eight payload dwords) and record the
relevant programmed GPU state.  Then determine whether this one observed
packet is a simple 2D quad equivalent to the supported C2D2 copy, or a general
OpenVG/3D draw requiring an additional renderer path.  Keep the provision
clone disposable and leave the baseline and native display driver untouched.
