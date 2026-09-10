> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_render_suite/stencil_fallback.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Stencil attachment fallback (2026-09-06)

Native input: E:/Probes/Rendering/RUN_20260906_174030_00. B011_00/PROBE.TXT:369 advertises GL_OES_packed_depth_stencil. Lines392-393 and445-446 show packed cases179/180 complete with depth24/stencil8. Stencil-only attachments instead return FRAMEBUFFER_UNSUPPORTED (8CDD), without GL API errors. This proves an attachment combination limitation; it does not establish stencil pixel correctness.

Primary references:
- https://registry.khronos.org/OpenGL/extensions/OES/OES_packed_depth_stencil.txt overview lines79-85 and completeness additions224-233: DEPTH24_STENCIL8_OES is depth/stencil renderable and the same object can supply both attachments.
- https://registry.khronos.org/OpenGL/specs/es/2.0/es_full_spec_2.0.pdf section4.1.5 printedpage96: disabling depth bypasses comparison and depth writes; stencil uses the depth-pass operation. Thus attaching depth storage does not activate depth testing.

Change: cases/fixed_state.c retries only stencil-only FRAMEBUFFER_UNSUPPORTED using an existing advertised packed renderbuffer at both attachment points. When standalone storage is unavailable, packed storage is selected directly. Existing supported standalone attachments remain selected. Both-depth/stencil and depth-only cases preserve their existing choices. The retry logs ATTACHMENT_FALLBACK with prior status; framebuffer completeness and GL errors still gate capture. Existing reset disables depth testing and stencil-only clear masks exclude depth. Failed allocation/retry remains explicit SKIP or API error.

Validation: fixed_test.cmd compiled and ran production case source through fixed_harness.c successfully (MSVC14.44 x86). Assertions cover successful packed retry, depth disabled after reset, supported standalone preserved, unavailable standalone with packed fallback, absent packed still skipped, both requested, failed second completeness check, attachment API error not hidden, and all196 cases completing against the driver-like stencil-only rejection model. Existing draw failure, output failure, batch identity and FBO failure tests pass. These mocks validate control flow, not GPU rendering.

Rerun coverage: stencil_compare147-154; stencil_operation155-178; stencil_two_sided181-182; stencil_write_mask193-196 (38 cases). B009_00/DONE.TXT exists despite skipped147-160, so group9 must be explicitly replayed with updated worker. B010 records161-173 skips but174-176 are absent; B011 skips177-178 and181-182. Include193-196 even though not reached in the returned fixed-state batches. Cases179/180 already produced packed captures and remain useful controls. The JSON audit records exact observed skips separately from requested coverage. New captures require offline semantic/visual comparison; CAPTURED is not PASS.

Only ignored case/harness/artifact files were edited. No supervisor, worker, package, build scripts, returned media or tracked emulator sources changed.
