> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/rgba_mip_tests/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# RGBA mip regressions

Run `run.cmd` in this directory. Tests compile actual diagnostic-worktree texture, memory, and tiling code. No tests are committed.

Captured source: `tmp/bin_replay_experiment/navigation_20260907_105926.log`, t+118.136780: fetch `10001001 1FFFF688 00000002`, descriptor `81004802 93E79806 000FE07F 00A80D10 000001C0 93E89A00`. Test remaps base and mip addresses into isolated synthetic RAM while preserving descriptor controls and fetch.

Layout expectation: same-chip `tmp/bin_replay_experiment/mip_init.txt`, `libGLESv2.so.2` `rb_init_tile_info` at 0xE7AA8; bytes-per-element controls allocation size, uncompressed pitch rounds to 32 texels, 4096-byte allocation alignment for RGBA8888, packed tail begins at side16. Explicit expected offsets are independent from sampler's mip-offset loop. Tiled byte permutation itself uses the existing production tiling helper (this test does not independently revalidate that helper).

Results: 1,487,288 component/guard checks passed. Tests cover 128 and512 square RGBA textures, every mip texel, distinct RGBA channels, explicit noncontiguous mip base, no duplicate texel addresses between levels, tail transitions, bilinear/trilinear edge/clamp sampling, invalid-format and linear-mip rejections, unmapped RAM and address overflow, and unchanged source data including all padding. Synthetic fixtures validate addressing and filtering; they do not establish physical hardware's filtering precision or map visual correctness.
