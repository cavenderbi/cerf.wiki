> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_draws/dither_probe_driver_path.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Physical dither probe: original guest driver path

Read-only Capstone disassembly of original ARM guest binaries in `tmp/fresh_extract3/fs/Windows`, preferred virtual addresses. No production or baseline changes.

## GL_DITHER directly controls the expected hardware state (high confidence)

- `libGLESv2!glDisable` at `0x41BF05B8` obtains current context, sets r2=0 at `0x41BF05D0`, passes capability in r1, and calls `0x41BEF828` at `0x41BF05D8`.
- `glEnable` at `0x41BF05E8` uses the same path, setting r2=1 at `0x41BF0600`, calling at `0x41BF0608`.
- The shared function compares capability against `0xBD0` (GL_DITHER) at `0x41BEF850`, branches at `0x41BEF858` to `0x41BEF99C`, which sets internal enable mask r1=8. Ordinary changed-state path updates context+0x17C, then at `0x41BEFD2C–0x41BEFD34` calls `0x41BF87FC` with context+8, mask8, enable boolean.
- Import thunk `0x41BF87FC` resolves through IAT `0x41BFC218`, named `librenderboy.dll!rb_state_enables`, exported at `0x41CD8CB0`.
- Mask8 branch `0x41CD8CEC–0x41CD8D10` reads state+0x340, executes `ORRNE r2,r3,#0x1000` at `0x41CD8CFC` on enable and `BICEQ r2,r3,#0x3000` at `0x41CD8D00` on disable. A change stores the word and marks state group10 through `0x41CCDB78`.
- Group callback table at `0x41CC43F0`, callback10 at table+0x60+10*4, contains `0x41CCD948`. Dirty-state emitter `0x41CCDC24` dispatches this callback with r1=state+0x2D8 (`0x41CCDC48`). Callback reads r1+0x68 = state+0x340 and emits words `0xC0012D00`, `0x00040202`, and that color-control word (`0x41CCD948–0x41CCD960`; literals at `0x41CCD964/968`). This is SET_CONSTANT register-space selector4 offset0x202, i.e. hardware register0x2202 RB_COLORCONTROL.

The bit manipulation matches the pinned NXP/Mesa DITHER_MODE bits12–13. The enable operation ORs bit12 rather than replacing the complete field; normal off/on starts at mode0 and produces mode1. It does not change DITHER_TYPE bits14–15. Probe should explicitly disable then enable and log GL errors/state, not infer success solely from issuing an API call. This proves command-state selection, not the unknown hardware matrix, phase, alpha treatment, or quantization equation.

## EGL availability (limited evidence)

Original `libEGL.dll` exports `eglInitialize` at `0x41B9417C`, `eglChooseConfig` at `0x41B94684`, `eglCreatePbufferSurface` at `0x41B94D3C`, and `eglCreatePbufferFromClientBuffer` at `0x41B9595C`. This confirms API entry points exist, not that a particular RGB565/RGBA4444 pbuffer/config or GLES2 binding succeeds on the physical unit. Enumerate/log config surface and renderable bits, use actual queried channel sizes, and log each EGL failure. Do not relabel an 8888 fallback as a low-bit render target.

## Clear-specific caveat

Driver helper `0x41CD20A4` checks state+0x340 bits0x3000 and target format before examining channel exact-representability (calls `0x41CD2054` with channel bits4,5,6). This appears in clear-related code near `0x41CD2178`; no complete clear-path conclusion was required here. Probe should use triangle draws with shader-produced colors for the measured samples, as planned, rather than relying on glClear to expose the raster dither equation.
