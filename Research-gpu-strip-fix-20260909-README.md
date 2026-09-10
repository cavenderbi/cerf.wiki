> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_strip_fix_20260909/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# BIN triangle-strip crash fix — 2026-09-09

Reported log: `D:/Repositories/cerf/tmp/ilp_gps_final.log`, fatal at 291.181564 seconds, `GPU draw unsupported bin primitive/count (value 0x000000000014C006)`.

`0x0014C006` encodes 20 vertices, primitive 6 (triangle strip), 16-bit indexed input, and the two existing BIN culling enables. NXP's cached `yamato_enum.h:202` defines `DI_PT_TRISTRIP=6`; Mesa `fd2_draw.c:124–130` forwards topology to visibility-enabled draws. The ordinary CERF strip path already assembles overlapping triplets with alternating winding. The BIN preflight incorrectly restricted that path to lists.

Source changes in `imx51-gpu-additions` based on `71601b6a`:

- Apply the count-multiple-of-three restriction only to lists.
- Advance BIN visibility one vertex per strip triangle, using the same triplets as final assembly.
- Accumulate needed shared vertices instead of overwriting their flags when a later triangle is culled. Final assembly retains the original strip parity.
- Update `docs/gpu_bin_draws.md` with support and evidence boundaries.

## Validation

`generate.py` generates native tests including the actual production Draw/Packet/Memory/Shader-state definitions. Shader/raster adapters record frontend calls in `strip.cpp`; `pixels.cpp` uses the actual rasterizer with controlled shader outputs. Tests remain ignored and uncommitted.

- `strip.log`: 1,074 passing scenarios. Exact reported control; every visibility pattern for counts 0–9; 20-vertex alternating, all-visible, all-culled and sparse masks; shared-vertex preservation; original winding after culling; 16/32-bit and generated indices; repeated indices; rejection of a malformed last bin byte before shader/raster calls.
- `pixels.log`: 15 full-buffer strip comparisons against ordinary strips or independently expanded triangle lists, with front/back culling and changed front-face orientation. Earlier BIN/list pixel checks and the C2D copy/face-guard checks also pass.
- `regression.log`: prior reset/helper, 12 physical list-bin comparisons, visibility, preflight, face/export guards and snapshot tests pass. Only the old expectation that strips must reject was updated.
- `baseline.log`: same new strip reproducer with actual pre-fix Draw source compiles, then exits 1 with the exact reported `0x0014C006` rejection.
- `overwrite_mutant.log`: strip admission plus the old shared-vertex overwrite behavior compiles, then exits 1 on triangle mismatch. This confirms the tests exercise the shared-vertex issue rather than just accepting the new primitive.
- Initial count-zero test setup attempted a zero-length WriteSpan; the fixture was corrected to allocate one scratch byte while preserving the zero-length draw. Production code did not change for this test setup correction.

No physical/device run, guest/media change or complete Navigation visual acceptance test was performed. Build result and commit follow when complete.

Full production Release Win32 solution build passed (build.log, exit 0). Committed on imx51-gpu-additions; only the draw frontend and its support documentation are included. No test files committed.
