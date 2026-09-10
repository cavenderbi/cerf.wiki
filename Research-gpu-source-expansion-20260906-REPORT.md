> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_source_expansion_20260906/REPORT.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# i.MX51 GPU: expanded source review

Research log, 2026-09-06. Read-only investigation; no emulator, guest configuration, media, or branch changes. Comparison target: `codex/gpu-depth16-constant-range`, commit `3f0e8089`. This extends the earlier faceness research to graphics architecture and validation. No tests were run and no new test pass/fail count is claimed.

## Findings that change the research/validation plan

### 1. Same-chip userspace is the missing source layer

Freescale's i.MX51 Linux manual, revision 10.11.01, chapter 15 (printed 15-1/15-2; PDF pages 93/94) identifies Z430 GPU3D and Z160 GPU2D. Kernel code manages hardware, memory, commands, contexts and power; userspace implements the graphics APIs and is binary-only. Chapter 16 describes a separate Z160 X acceleration library. These are target-specific documented facts, not deductions from Adreno names.

The manual gives buffer pitch alignment of 32 bytes for Z430 versus 4 for Z160 in its X pixmap integration. Its EGL-X implementation may copy and convert back buffers during swap. Those are useful interoperability constraints; they do not specify arbitrary texture tiling or imply that SYNC2 uses the Linux presentation path.

Source: [Freescale manual](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/107424/1/mx51_linux.pdf), sections 15.3–15.6, 16.2.2–16.2.3. Local PDF: `references/gpu_source_expansion_20260906/mx51_linux.pdf`. Rendered pages 93, 97, 98 were visually inspected; page images are alongside this report.

**Implication:** compare original userspace command emitters, not just kernel register headers. Keep GPU2D, GPU3D, offscreen buffers, and IPU presentation distinct when diagnosing incomplete output.

### 2. Public package recipes identify the actual libraries

Freescale's historical recipe names `amd-gpu-bin-mx51` version `11.09.01`, conflicts with the X11 variant, and identifies EGL, GLES1, GLES2, OpenVG, GSL, `lib2dz160`, and `lib2dz430` packages. The include explicitly labels the software proprietary and says sources are unavailable. This is package metadata, not an obtained driver implementation.

Sources: [recipe](https://github.com/Freescale/meta-fsl-arm/blob/dora/recipes-graphics/amd-gpu-x11-bin/amd-gpu-bin-mx51_11.09.01.bb#L1-L13), [include](https://github.com/Freescale/meta-fsl-arm/blob/dora/recipes-graphics/amd-gpu-x11-bin/amd-gpu-mx51.inc), [mirror configuration](https://github.com/Freescale/meta-fsl-arm/blob/dora/conf/layer.conf). Cached exact files and hashes are retained. The branch URL is not an immutable revision; the local hash records inspected content.

The recipe's archive SHA256 is `f0db68a764b5fb199729e7435f606b8d12b61ca97990336c647b7e81f4a584d9`. The NXP archive URL returned not found. The recipe's OS Systems HTTPS mirror redirected to HTTP and the client stopped; no archive was retrieved or executed, and no EULA was accepted. Do not describe these binaries as inspected.

### 3. Linux context switching supplies a concrete regression corpus

NXP emits GPU programs to preserve GMEM, saves shaders before those helper draws overwrite them, and restores GMEM before restoring the application shader state. It also uses GPU memory writes to construct later restoration operands. Therefore a decoder must preserve execution-time memory effects rather than assume all submitted command bytes are immutable.

Sources: [context ordering](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L1695-L1788), [shader restoration operand writes](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/common/gsl_drawctxt.c#L1230-L1289). See [detailed Linux findings](Research-gpu-source-expansion-20260906-linux-findings) for MMU, completion, prefetch, source locations and existing CERF support.

**Bounded experiment:** initialize GMEM and shader/constants with distinct patterns, execute a source-derived context save/restore sequence, perturb the active context, restore, then compare bytes and a final draw. Separately verify GPU-written command operands are observed by the later IB. Reference-derived fixtures stay uncommitted; do not transplant GPL arrays into production MIT sources.

### 4. Freedreno provides useful experiments, not complete target semantics

Inspected revision: `aa1e03a4f0881b9c3d02f23f080352419eccc9c9`.

* [fdre-a2xx/freedreno.c lines 1551–1620](https://github.com/freedreno/freedreno/blob/aa1e03a4f0881b9c3d02f23f080352419eccc9c9/fdre-a2xx/freedreno.c#L1551-L1620) replays an IB per tile after window-offset/scissor setup, then copies GMEM to that tile's destination. Lines 615–627 program copy destination pitch, format, swap and channel masks. Lines 1038–1130 show stencil control/op mappings. This supplies comparison sequences, not verified Z430 storage precision or faceness RESET semantics.
* [test-restore-resolve.c lines 125–158](https://github.com/freedreno/freedreno/blob/aa1e03a4f0881b9c3d02f23f080352419eccc9c9/tests-3d/test-restore-resolve.c#L125-L158) interleaves color/depth/stencil work, flushes and readback. It is specifically intended to exercise preservation across render batches and varying surface sizes. Adapt its experiment structure to CERF's existing replay/probe harness; Linux/Android linkage is not a drop-in WinCE package.
* [test-stencil.c lines 174–260](https://github.com/freedreno/freedreno/blob/aa1e03a4f0881b9c3d02f23f080352419eccc9c9/tests-3d/test-stencil.c#L174-L260) distinguishes stencil failure, depth failure and combined pass, then displays the resulting stencil values through color. This is a useful visual oracle for future stencil support; comments and test names alone must not substitute for checking emitted state and API semantics.
* [wrap/wrap-syscall.c](https://github.com/freedreno/freedreno/blob/aa1e03a4f0881b9c3d02f23f080352419eccc9c9/wrap/wrap-syscall.c) includes KGSL submission, memory and timestamp interception. The [README](https://github.com/freedreno/freedreno/blob/aa1e03a4f0881b9c3d02f23f080352419eccc9c9/README) describes side-by-side command trace comparison. This supports retaining input/resource/command associations in our diagnostics, rather than relying exclusively on screenshots.

**CERF comparison:** current raster code explicitly rejects stencil and broader depth control, and supports only a restricted format/viewport/MSAA set. Texture sampling explicitly restricts LOD, mip filters, anisotropy and formats. These tests expose meaningful future gaps; their existence does not prove SYNC2 currently uses every feature or that CERF fails every test.

### 5. QNX is a verified lead, presently access-limited

[QNX release notes, Accelerated Graphics](https://community.qnx.com/sf/wiki/do/viewHtml/projects.bsp/wiki/Nto641FreescaleI.mx51EvkTrunkReleasenotes) explicitly link an experimental i.MX51 GPU archive for OpenVG/OpenGLES. The [package listing](https://community.qnx.com/sf/go/projects.graphics/frs.imx51_gpu_driver) returned an HTML Permission Denied/login page, cached as `qnx-package.html`. The regular display-driver listing does not prove that the separately distributed GPU implementation is open source. No package or implementation was inspected; do not claim it corroborates register behavior.

### 6. Old Android source is now located

The previously suggested `drivers/gpu/msm` path does not exist in the inspected old branch. Directory traversal found the implementation at `drivers/video/msm/gpu/kgsl`.

Pinned commit: `42bad328ba45ee4fe93216e7e99fe79a782d9155`. [Source tree](https://android.googlesource.com/kernel/msm/+/42bad328ba45ee4fe93216e7e99fe79a782d9155/drivers/video/msm/gpu/kgsl/). Downloaded drawctxt, yamato, mmu, ringbuffer and register files through Gitiles base64 endpoints. Their review is recorded in [linux_findings.md](Research-gpu-source-expansion-20260906-linux-findings). Related-GPU behavior and shared source ancestry must not be mistaken for independent i.MX51 silicon measurements.

The completed comparison identifies per-context bin-base restoration (already represented in CERF), memory-conditioned completion interrupts, and explicit base-pointer invalidation around MMU switching. These strengthen context and synchronization test plans. They add no explanatory FACENESS_RESET implementation. Android also contains a chip-ID correction for a specific 8650 revision, reinforcing the need to check revisions instead of treating Yamato as one uniform specification.

## Implementation priorities supported by this review

1. Keep Navigation's faceness halt as a distinct outstanding task. None of the new sources inspected here supplies complete RESET-without-FETCH semantics.
2. Add uncommitted context/GMEM round-trip and execution-time command-memory tests. These exercise real driver architecture without another car visit.
3. Build small visual tests around tile borders, partial clears, interrupted batches, color masks and depth/stencil interaction, using existing capture data wherever possible. Compare final pixels and resource bytes, with exact build hashes.
4. Use the Linux source to ground GPU translation/MPU, invalidation and consumed-versus-retired completion work. CERF's synchronous physical-address subset is not itself evidence these gaps caused the Navigation crash.
5. Pursue accessible same-chip userspace binaries or published programming documentation for unresolved resource and faceness details. NXP/Qualcomm support is an unperformed outreach option, not a checked source; no messages were sent.

## Access and provenance log

Downloaded files live in `references/gpu_source_expansion_20260906`; `SOURCE_HASHES.csv` records SHA256 and size. GitHub head/tree and Gitiles revision/tree JSONs preserve revision discovery. Existing pinned NXP sources remain under `references/gpu_research_20260905`.

Failures: initial sandbox HTTPS socket denial (retried successfully with authorized network access); web PDF screenshots failed (downloaded PDF rendered locally instead); QNX requires login; initial Android path 404 (corrected); guessed Freedreno wrap-kgsl.c and amd-gpu.inc names 404 (corrected from actual tree/recipe); NXP userspace archive not found; alternate mirror insecure redirect stopped. None is evidence that the hardware feature is absent. No modern Vivante or later Adreno behavior was used as a Z430 specification.
