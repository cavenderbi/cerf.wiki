> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_source_expansion_20260906/MINI_XENOS_FACT_CHECK.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Mini-Xenos summary check — 2026-09-06

The supplied AI summary contains a useful lineage lead but conflates different controls.

Xenia's original technical article explicitly describes Adreno 200 as heavily based on Xenos and formerly AMD Z430. It also says its own research used Code Aurora headers, Freedreno and reverse engineering. This supports comparing the architectures, not automatically transferring every behavior. Source: https://xenia.jp/updates/2021/04/27/leaving-no-pixel-behind-new-render-target-cache-3x3-resolution-scaling.html (introduction disclaimer and mini-Xenos paragraph).

The relevant CERF operand is VGT_BIN_SIZE.FACENESS_RESET/FACENESS_FETCH, not a CP doorbell or global reset register. NXP's target header explicitly separates the 24-bit extent, six reserved bits and these two flags: https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L2274-L2292 . The Navigation failure occurs while decoding an already-fetched DRAW_INDX_BIN, which independently contradicts interpreting its FETCH bit as the trigger for fetching the ring itself.

Actual related driver submission performs memory barriers then writes REG_CP_RB_WPTR: https://android.googlesource.com/kernel/msm/+/42bad328ba45ee4fe93216e7e99fe79a782d9155/drivers/video/msm/gpu/kgsl/kgsl_ringbuffer.c#180 . Actual startup block reset writes REG_RBBM_SOFT_RESET high then low: https://android.googlesource.com/kernel/msm/+/42bad328ba45ee4fe93216e7e99fe79a782d9155/drivers/video/msm/gpu/kgsl/kgsl_yamato.c#517 . These are separate operations, not definitions of the per-draw faceness flags.

The claimed direct mapping and reset/fetch explanation are therefore unsupported for our operand. Do not implement ring-pointer rewind, FIFO clearing, or block reset upon seeing 80000003.

Citation audit: references 2 and 3 are the same Xenia article, not independent confirmation. Reference 1 is a computer-vision proceedings URL and web retrieval failed; no supporting GPU passage was established. Reference 4 downloaded successfully to references/gpu_source_expansion_20260906/Mobile3D_EG08.pdf; its first page was rendered for identification, but its full contents have not been reviewed, so it is not counted as flag semantics evidence. Reference 5 is the previously inspected integration manual, not a newly obtained low-level programming guide.

No implementation or media changes. Existing RESET proof ledger remains valid; shared ancestry does not close the outstanding cursor/flush proof.
