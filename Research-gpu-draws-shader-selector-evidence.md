> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/shader_selector_evidence.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Shader program selection evidence

Pinned source revision: Mesa e97ad7482b2af1f69176d4af43a26a44c70cdac8; NXP linux-imx a1638da9d9fda588979360b33390cf612a256829.

- Documented bitfields: SQ_PS_PROGRAM 0x21F6 and SQ_VS_PROGRAM 0x21F7 have BASE bits0..11, SIZE bits12..23. No unit or direct-write behavioral description is provided in the examined definitions. [Mesa a2xx.xml](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/registers/adreno/a2xx.xml), local lines1403-1410. [NXP yamato_registers.h](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h), unions SQ_VS_PROGRAM/SQ_PS_PROGRAM lines7482/7500.
- Driver evidence: NXP gsl_yamato.c353-354 initializes both registers to zero. [Source](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_yamato.c).
- Driver evidence: Mesa fd2_program.c emit41-58 selects stage using CP_IM_LOAD_IMMEDIATE, followed by sizedwords and actual words; it does not program a separate entrypoint in this path. [Source](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_program.c).
- Driver evidence: NXP gsl_drawctxt.c1185-1240 restores partition plus IM_LOAD descriptors produced by prior IM_STORE. [Source](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c).
- Captured workload: immediate uploads examined from boot to the first navigation IB have start0. The old scene register map does not include 21F6/21F7 because their old MMIO handler discarded writes; absence is not proof of a zero value.

Conclusion: latest IM_LOAD/IM_LOAD_IMMEDIATE descriptor selecting its uploaded image is grounded for the observed start0 path. Interpreting a nonzero direct SQ_*_PROGRAM write as byte/dword/96-bit entrypoint offset is not established by these sources. Do not silently choose units or add an offset until a captured guest producer/consumer or fuller hardware description establishes it.
