> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_research_20260905/mem_write_evidence.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# MEM_WRITE implementation evidence

The exact incident header has a guest producer: sync_2 EA5T-14D544-BA.sec, librenderboy.dll (SHA256 e10140b08f7c9a43b049f35982a22e1e87850120e6b9acc5a1d9eabeca154949). The emitter at VA 0x41CCCE5C reserves 25 dwords, writes literal 0xC0173D00 at 0x41CCCE74, writes the unchanged GPU allocation address from context+0xBC, then copies 48 and 32 bytes from constant arrays and clears 12 bytes. Import-table resolution identifies the preceding call as libgsluser.dll!gsl_memory_alloc, requested size 0x1000, flags 0x000C0000. The packet data initialize position/UV constants. This is code-derived producer identification, not yet a runtime match to the packet at 0x9227E000.

Exact expected words are in mem_write_expected_data.json; disassembly is in mem_write_guest_emitter.txt. Comparing all 23 data words against the original failing IB will resolve whether that run used this producer.

NXP documents opcode 0x3D as writing N 32-bit words to memory: https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/api/gsl_pm4types.h#L67

Mesa identifies the A2XX-A4XX packet as one 32-bit address followed by data dwords: https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/registers/adreno/adreno_pm4.xml#1433

Mesa A2XX uses unflagged aligned destinations at vertex-buffer offsets 36 and 60: https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_gmem.c#286 and #697.

Neither source specifies behavior for nonzero low address bits. The guest emitter does not add flags. A grounded bounded implementation accepts aligned plain addresses and explicitly rejects other low-bit forms; it must not import Xenos endian flags or mask the address silently.

NXP's shader fixup uses a separate command buffer so the CP does not read command fields before memory writes update them: https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L1223. Later independent IB fetches must see writes. Current packet self-overlap is not specified by this source; reject such overlap until its prefetch timing is independently established. This limitation must not be presented as hardware rejection of overlap.
