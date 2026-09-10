> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/primary_source_leads.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Z430 pixel-layout primary-source follow-up

## Result

The search found concrete implementation and binary-package leads, but did not establish an exact i.MX51 tiled byte-address formula, swap-3 mapping, or dither quantization equation. This is a bounded search result, not a claim that no documentation exists.

No CERF implementation, Git branch, or device image was changed during this research.

## 1. The captured color-control word has an exact open-source counterpart

Primary repository: https://github.com/freedreno/freedreno/blob/aa1e03a4f0881b9c3d02f23f080352419eccc9c9/fdre-a2xx/freedreno.c#L388

Lines388–392 initialize ROP_CODE(12), ALPHA_FUNC(GL_ALWAYS), DITHER_MODE(DITHER_ALWAYS), BLEND_DISABLE. The accompanying definitions encode these as (12<<8) | 7 | (1<<12) | (1<<5), calculated as 0x1C27. This exactly matches the previously captured Navigation RB_COLORCONTROL.

This corroborates an ordinary A2xx render-state combination, not a malformed word. It does not specify how pixel/subpixel dithering changes packed output. Lines884–885 and914–915 toggle the dithering enable. `tests-3d/test-enable-disable.c:198` contains a GL_DITHER case:
https://github.com/freedreno/freedreno/blob/aa1e03a4f0881b9c3d02f23f080352419eccc9c9/tests-3d/test-enable-disable.c#L198

Local primary checkout: references/freedreno-primary-leads, revision aa1e03a4f0881b9c3d02f23f080352419eccc9c9.

## 2. Mesa uses GPU staging for tiled CPU transfers

Primary file: https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/freedreno_resource.c

Lines863–870 route resources with tile_mode through resource_transfer_map_staging. Lines773–795 allocate staging, blit into it for reads, wait for completion, and return the mapped staging buffer. Thus a working driver does not require a CPU implementation of the hardware's tiled address permutation. Searching only fd2_resource.c for such a formula was insufficient, but following its actual transfer path explains the absence in these files.

Local fetched file: references/gpu_research_20260905/mesa_freedreno_resource.c.

The resource layout file still matters for allocation constraints: 32-pixel pitch/height alignment and 4096-byte slice alignment. Those facts cannot substitute for the within-tile mapping:
https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_resource.c

Freedreno's original tiling wiki describes render bins/GMEM scheduling, not tiled texture byte storage. Its optimized-pass section explicitly discusses a3xx with a2xx similarity qualified:
https://github.com/freedreno/freedreno/wiki/Adreno-tiling

## 3. NXP's manual points to specific vendor libraries and tests

Primary manual: https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/107424/1/mx51_linux.pdf

Printed pages15-1 and15-2, sections15.1–15.6, were rendered and inspected. They identify Z430, binary-only user libraries, the MCIMX51RM hardware reference, and packages amd-gpu-bin-mx51 / amd-gpu-x11-bin-mx51 containing libraries and test code. Rendered local evidence: tmp/mx51_linux_research-093.png and -094.png.

Primary NXP tutorial confirms the old archive naming and header location:
https://community.nxp.com/t5/i-MX-Processors-Knowledge-Base/Develop-a-Simple-OpenVG-Application-Under-Linux-Tutorial/ta-p/1121288

Primary BSP-maintainer patch preserves the removed recipes and checksums:
https://docs.yoctoproject.org/pipermail/meta-freescale/2015-August/015256.html

- amd-gpu-bin-mx51-11.09.01.bin SHA256 f0db68a764b5fb199729e7435f606b8d12b61ca97990336c647b7e81f4a584d9
- amd-gpu-x11-bin-mx51-11.09.01.bin SHA256 c7a6fa03b7aa2a375556c59908876554ba720c1e744baba2debb84a408f790db
- Libraries include lib2dz430, libgsl-fsl, EGL and GLES. Their format tables, symbols and conversion routines are a stronger next lead than additional broad register sampling.

The current primary mirror definition is in:
https://github.com/Freescale/meta-freescale/blob/23e17a848e0ff104104ed24d62723105ae0e3611/conf/layer.conf

The derived vendor URL https://www.nxp.com/lgfiles/NMG/MAD/YOCTO/amd-gpu-bin-mx51-11.09.01.bin returned Not found in this session. No installer was executed and no EULA accepted. A missing download is not proof that the package is unavailable elsewhere; the published SHA256 supports verification of a recovered copy.

## 4. Swap and dithering definitions: what they do and do not prove

NXP RB_COLOR_INFO declares a two-bit swap field, but its SurfaceSwap enum lists only LOWRED=0 and LOWBLUE=1:
https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L13186
https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L1731

Value3 is representable; an omitted enum name does not prove it is invalid. A3xx headers have a named four-way swap enum including value3, but that is related-chip evidence only and must not be silently substituted for i.MX51.

NXP declares separate dither mode and type enums, not an output equation:
https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L1603

NXP's GMEM shadow-save routine chooses a linear destination, swap0 and dithering disabled. It is an exact model for that resolve case, not Navigation's other settings:
https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L795

## Next local investigation

Trace the already extracted SYNC2 librenderboy.dll exports rb_surface_read (0x41CDBBD0), rb_texture_get2dimage (0x41CE117C), rb_texture_lockmiplevel (0x41CE2240), rb_texture_loadimage (0x41CE2570), and rb_context_setrendertargets (0x41CDB17C). Existing guest_exports.txt supplies these addresses. Look for CPU conversion loops and format-to-register lookup tables; do not infer a conversion routine from its name alone.

A secondary search hit mentions symbols yamato_tile_texture and yamato_untile_texture in an Adreno200 Linux library, but no primary symbol table was obtained. Treat these as search terms only. They are not evidence that this exact SYNC2 DLL exports or implements the same routines.

The next hardware experiment, if needed, should follow these concrete driver paths. No repeat of the broad physical register logger is justified by these findings.
