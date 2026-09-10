> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_results2_20260906/commands/right_edge_anomaly.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Right-edge anomaly: bounded command comparison

Cases0,6,18 were compared after independent color validation found abrupt clipping at x768 in later workloads. This analysis does not declare the physical driver or hardware defective.

Known target register offsets: NXP yamato_offset.h lines71-79 identifies window offset2080, window scissors2081/2082, screen scissors200E/200F; lines104-105 identifies current bin min/max2207/2203.

The candidate finalization suffix has tile replays at window offsets corresponding to x0,128,256,384,512,640,768,896 and y0,256,512,768. Screen bounds are128x256 and tile-local window scissor is1024x1024 for all compared cases. Consequently the available evidence does not show missing rightmost tile replay calls or an x768 scissor. Candidate suffix limitations still apply; these are retained memory contents, not execution traces.

Exactly at x768, BIN_BASE changes from942F7000 (bin descriptor0) to94729000 (descriptor1). Example physical case0 candidate base switch at primary offset3F1C; case6 at3F28; case18 at3EA8. The following window offsets7D00 and7C80 decode to -768 and-896 respectively, as expected for rendering those tile columns. Bin min/max identifiers restart at9 rather than continuing to another packed coordinate column.

**The second bin CPU-view data never changes after case0 finishes.** Across120 bin1 captures there are only two hashes: the first two pre-finish captures share one value; all remaining118 share e494aeec0a52c3ab347bcf9c1e5059ef43015ed1b453346afe569e4ebda0d1cd. The stable first bytes are4848600048604A585858, followed by zeros throughout the remaining captured65536-byte prefix. Bin0 changes with later geometry. Cases0-5 intentionally reuse geometry, so old bin1 visibility bytes would remain suitable there; later geometry changes can expose stale visibility indexing.

Both export address descriptors are programmed in the primary commands. Case6 writes ALU constant offset0xC:650BDC00,0,4B00D000,4B00005D and offset0x10:651CA400,0,4B00D000,4B00005D. These map through the established memory-export descriptor encoding to942F7000 and94729000. Thus missing second allocation or missing second export-address programming is not supported by the capture. Whether the shader actually exports to both addresses, or the CPU view is stale, needs separate verification.

This strongly prioritizes second-bin visibility production/consumption over scissor or missing tile calls. It remains a hypothesis: CPU cache invalidation is unverified, and a cache-stale CPU view alone cannot establish what the GPU consumed. The independent image boundary and exact BIN_BASE switch supply corroborating evidence, but do not prove the cause. It also does not invalidate independently measured face bits automatically.

Reproducers: scissors.py, scissor_ib_comparison.json, bin_compare.py, bin_hashes.py, bin1_hash_groups.json. No production changes.
