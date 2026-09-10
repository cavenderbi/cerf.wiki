> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/physical_20260905_173854/findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Physical SYNC2 readback and next draw milestone

The returned UTF-16 log contains 120 complete samples (0 through 119), with no completion marker. The user removed the medium after the startup prompt's three-minute estimate; this is not evidence of a GPU failure. Executable SHA256: CF2323DCAF72259AC96F6578D054A9133B4F09D64198DAC58F7A11DA0EDC4A65. Log SHA256: 40323FD0EDED7D02301E89C240DB70B67B9FB67B8E10B927760D72A0D6CBC264.

## Direct observations

- Library open returned 0; device count was 2. Device ID 0 returned a zero handle; explicit ID 1 returned 0x0DE00001.
- Device info reported chip ID 0x00020501, MMU enabled field 0, GMEM size 0x20000 (131072 bytes), GPU base 0, host pointer 0. These are driver API reports, not direct MMU-register measurements. Do not alter emulated MMU configuration based on this field alone.
- Eight register reads succeeded in all samples. RB_EDRAM_INFO=3, RB_SURFACE_INFO=0x320, TP0_CHICKEN=0, SQ_PROGRAM_CNTL=0x10030102, PA_SU_SC_MODE_CNTL=0x240, PA_CL_VTE_CNTL=0xB00, RB_MODECONTROL=4.
- RB_COLOR_INFO alternated between 0xAECBC255 (112 observations) and 0xAEC00252 (8). Sequential reads are not an atomic draw-state snapshot. They do not identify which process submitted the sampled state.
- The probe mislabeled address 0x2209 as RB_COLOR_MASK; all 120 reads returned unsigned 4294967294 (signed -2). The correct color-mask index used by the primary register definitions is 0x2104. No valid color-mask value was obtained.
- No idle field was logged: the optional gsl_device_isidle export was unavailable. The probe also contains a final gsl_device_idle call; future versions must remove it before claiming purely observational behavior. This log ends before that call.

## Implementation implications

Window-space color draws deserve a bounded milestone: production raster currently rejects VTE=0xB00 with mode4 even though its resolve path already computes coordinates for this VTE setting. Validate the VTE fields and real pixel-shader path before lifting the rejection. These samples motivate coverage but are not a coherent draw fixture.

The emulator's previously captured Navigation color draw instead has VTE=0x30F, control=0x1C27, a tiled texture descriptor, and color target 0x93C88600. Implementing window-space draws does not resolve those separate gates. No claim of improved native Navigation screenshots is warranted until a native draw and presentation complete.

## Primary-source boundaries

- NXP pinned headers: https://github.com/nxp-imx/linux-imx/tree/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22
- Mesa a2xx definitions: https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/registers/adreno/a2xx.xml
- Mesa target setup: https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_gmem.c

The NXP enum defines swap values 0 and 1; the color target field is two bits. Mesa fmt2swap likewise emits 0 or 1. Neither establishes captured swap value 3. DITHER_ALWAYS is defined as an enum, but the reviewed files do not specify its quantization matrix. Resource alignment rules alone do not establish tiled texel addressing. A repeated broad register-sampling run would not resolve these gaps.
