> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/gmem_model_evidence.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# GMEM evidence and implementation boundary

Primary sources (pinned files under references/gpu_research_20260905):

* NXP MCIMX51RM Rev1 section38.3: GMEM consists of four32KB SRAM buffers. Section38.4.2 provides64bit AXI system access through GARB; section38.5.1 says GMEM remains accessible when graphics-core clock is removed. Table2-1 maps20000000..2001FFFF,128KB. No pixel-to-bank address formula is published in this section.
* https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L735 : GMEM context resolve sets RB_SURFACE_INFO to gmem_pitch, RB_COLOR_INFO to format|gmem_base (described as linear, although COLOR_LINEAR bit6 is not set). Lines791-819 set copy destination base,pitch>>5,format/channelmask/linear,offset, then mode6 and auto-index RECTLIST3 draw.
* https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_gmem.c : emit_gmem2mem_surf70-112 corroborates above. emit_mem2gmem_surf uses texture fetches to restore a tile, normal raster color output. Tile renderprep uses negative window offsets and scissor tilebounds; copy destinationoffset restores global image coordinates.
* https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_yamato.c#L36 : EDRAM3 represents128KB mappedGPUbase0. Actualguest bootwrites3, separatelyCPUaliased at20000000.

Established implementation structure:

1. Vertex shader and triangle coverage remain real. Mode6 switches output merge from PScolor to GMEM source sample and copies covered positions to destinationoffset/pitch; it must not copy a whole framebuffer just because mode6 was seen.
2. Normal GMEM draw uses logical surface dimensions from pitch/scissor/windowoffset and format/colorbase. Reinterpretation through contextsave formats must preserve storage representation across changes offormat/pitch.
3. Destination span validation, endian,component masks,clear flags,MSAA selection must be explicit. Proven initial mode is single-sample,no clear,linear destination,matching formats.
4. CPU alias must refer to the same storage used by render/resolve. A private logicalRGBA array with unrelated mappedzeroRAM would be incorrect.

Unresolved: GMEM pixel addressing/swizzle across four banks and CPU-visible alias. A logical row-major representation is not proof of hardwarebyte layout. NXP comments calling GMEM Linear are suggestive but insufficient to choose byte mapping, particularly format/pitch reinterpretations used during contextsave. Do not apply Xbox/Xenos tiling to this variant without evidence.

Next required workload evidence: first non-FACE_KILL draw and first mode6 resolve, complete register snapshot, shader/vertices, GMEM-relatedCPU memory accesses. Current firstNAV prepass has FACE_KILL and genuineVS memoryexports, so it does not establish GMEM pixel layout.
