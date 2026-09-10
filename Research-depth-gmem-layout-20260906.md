> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/depth_gmem_layout_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Depth GMEM layout boundary, 2026-09-06

Read-only follow-up to depth_guest_trace_20260906.md and the captured Navigation clear. No production changes.

## Established

- Captured RB_DEPTH_INFO=0x10000 selects DEPTHX_16 and base byte offset65536; pitch256, single sample. The register definition has format bit0 and base bits12..31; DEPTHX_16 enum is0. [NXP register definition](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L13212-L13248), [enum](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L1521-L1526).
- Guest allocation uses two bytes per depth16 element. This is direct ARM byte evidence in librenderboy, not inference from a newer Adreno. See prior trace format table and 0x41CDA5A4 allocation helper.
- Guest depth shadow bind at0x41CDB6E8..744 reads depth base context+0x1EC, render pitch+0x1DC, depth surface bytes/element+0x24 and allocated width+0x18. At0x41CDB738 it stores bits/element=bytes*8; at0x41CDB740 backing stride=bytes*width*samples. The final stack argument1 at0x41CDB76C identifies depth shadow, versus0 for color. This was independently re-decoded from original librenderboy.dll bytes using rb_inspect.py.
- The same guest's depth preservation path ends in generic color-style draw-copy, with depth tests disabled (prior trace addresses0x41CD78D0,0x41CD5B00,0x41CCADC4). Therefore depth storage cannot be an unrelated host-only float buffer.
- NXP's context code explicitly preserves color, depth, and stencil through color reinterpretation. It sets GMEM pitch and RB_COLOR_INFO format/base, disables depth, and issues a linear system-memory copy; restore samples the backing texture and writes color. [Save path](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L664-L819), [restore](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L823-L995), [format mapping](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L407-L440). Local pinned copies in references/gpu_research_20260905 were read; live GitHub fetch returned cache miss this run.

## What this permits, and does not establish

For CERF's existing logical row-major GMEM model, the natural depth16 element address is base + 2*(y*pitch+x). For captured pitch256/base0x10000, x0/y0 starts0x10000 and x255/y127 ends with bytes0x1FFFE..0x1FFFF. This is a consistent logical implementation with shared packed storage, not newly proven physical SRAM bank addressing.

NXP comments call GMEM Linear, but the same command does not set COLOR_LINEAR. The manual describes four32KiB banks without a pixel-to-bank permutation. Consequently these sources do NOT establish that CPU-visible physical GMEM bytes are row-major, or that changing pitch/element size preserves this mapping. Existing guards on unsupported reinterpretations should remain until validated. Shared same-size depth/color reinterpretation is strongly supported conceptually, but the specific guest copy format must be captured before claiming end-to-end preservation coverage.

The captured endpoint clear atZ=1 maps to the maximal unsigned16 value under normalized fixed-point depth semantics:0xFFFF. Both bytes areFF, so that clear cannot distinguish endianness, packed component order, or quantization rounding. Do not cite its success as proof of any of these. Fractional patterns and depth-to-system copy captures are needed for byte-layout validation; color-only depth comparisons test precision, not bank layout.

Recommended bounded acceptance: clear only covered/scissored depth pixels in shared storage; verify color allocation and excluded depth pixels unchanged; serialize the same bytes; retain explicit failures for unsupported depth formats, MSAA and unverified reinterpretations. Follow with captured preservation/restore packets and a nonuniform depth pattern before broadening compatibility claims.
