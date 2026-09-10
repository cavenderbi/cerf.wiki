> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/renderer_capture_followup_20260906/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Capture-backed renderer changes

Stack: 77685766 (capture supervisor resume) -> 3b28c409 (RGBA8888 truncation) -> 3f0e8089 (constant fractional DEPTH16).

Source worktrees: ../gpu_worktrees/color-truncation and ../gpu_worktrees/depth16-constant-range. Tests were not committed. Independent reviews passed for both changes. Test archives and SHA-256 manifest are retained here in addition to the original runnable fixtures.

Evidence summary: ../physical_probes_20260906_render_return/RENDERER_FOLLOWUP.md.

The full Release/Win32 build uses MSBuild from Visual Studio 18 Community, VCToolsVersion14.44.35207, CERF_DEV_MODE=1, VcpkgEnabled=true, VcpkgEnableManifest=true, VcpkgManifestInstall=false, VcpkgInstalledDir=D:/Repositories/cerf/vcpkg_installed/x86-windows-static/, and YYThunksObj=D:/Repositories/cerf/third_party/yy_thunks/v1.2.1/objs/x86/YY_Thunks_for_WinXP.obj. These point to existing local dependencies without downloading or modifying renderer sources for the build. Build output is recorded in build.log.

No CERF guest execution or physical probe launch is part of this validation. Capture-adapted tests are described explicitly in the evidence report; they are not full native PM4 replay. Baseline media and the root checkout are preserved.

Full Release/Win32 build completed successfully (exit0). Binary SHA-256 and source/commit identification are recorded in build_result.json. No guest run was performed.
