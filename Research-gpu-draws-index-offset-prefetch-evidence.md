> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/index_offset_prefetch_evidence.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Index offset and prefetch culling evidence

Pinned Mesa e97ad7482b2af1f69176d4af43a26a44c70cdac8 fd2_draw.c75 writes VGT_INDX_OFFSET to draw.start for nonindexed draws before issuing the documented dummy indexed triangle 0,0,0 with PRE_FETCH_CULL_ENABLE and GRP_CULL_ENABLE (lines82-104). The dummy is explicitly a DMA alignment workaround. Thus the dummy can coexist with arbitrary nonzero index offset and is not intended to require three valid vertex fetches.

https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_draw.c

Pinned NXP linux-imx a1638da9 gsl_yamato.c275-304 calls the same 0x0003C004 packets null draws. They occupy the VGT DMA request FIFO around page table updates, followed by WAIT_FOR_IDLE. This supports decoding the DMA/bin inputs and culling a repeated-index primitive before vertex fetch/shader execution. Exact general group-culling rules are not established by the examined sources.

https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_yamato.c

The actual captured navigation IB distinguishes the current nonzero-offset failure from that dummy case:

- 0x9227FF9C: dummy BIN draw, current index offset zero.
- 0x9227FFB8: SET_CONSTANT writes VGT_INDX_OFFSET=0x4E.
- 0x9227FFC4: real indexed triangle strip, 112 vertices, source 0x90845000, 224 index bytes.
- 0x9227FFD8: SET_CONSTANT resets VGT_INDX_OFFSET=0.

Actual scene_ram.state index data at 0x90845000 consists of sequential u16 values0..111 for this draw. Applying offset78 produces indices78..189. Its vertex fetch uses byte stride20, offset8, float3 width12; the final fetched byte extent is3800, inside the captured8192-byte descriptor at0x9084A000. This is direct workload evidence for positive index-offset addition on indexed draws. It does not establish signed offset or wrap semantics.

The complete captured IB has six real indexed strips with nonzero offsets78,40,70,82,118,78; dummy BIN draws have offset zero in this particular capture. See indexoffset_draw_inventory.json.
