> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/depth_precision_probe_plan_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC2 depth precision experiment

This is an experiment design, not a measured hardware result. Select attachment
formats after the Navigation draw capture and guest allocation trace establish
the workload. Reuse the existing dither probe's touch status window, checked USB
output, installed EGL/GLES loading, and offscreen color readback.

## Measurements

1. Record vendor/renderer/version/extensions, actual framebuffer depth/stencil
   sizes, completeness, sample count, vertex precision, and all GL errors. Test
   only formats successfully allocated by the installed driver. No multisampling,
   blending, dithering, polygon offset, or stencil testing during depth experiments.
2. Clear versus draw: initialize depth with glClearDepthf(d) and a depth clear;
   independently initialize with a constant-depth ALWAYS draw and depth writes on.
   Probe both with depth writes off and LESS/EQUAL/LEQUAL. Color identifies pass
   or fail; retain full RGBA images and per-pixel classifications.
3. Sweep representable input depths around candidate quantization boundaries at
   several low/middle/high depths. Log exact input float bit patterns, not merely
   decimal strings. Deduplicate inputs that collapse to the same float. Test both
   fixed clip-space Z with near=far=d depth range and ordinary viewport mapping;
   this helps separate viewport arithmetic from storage conversion. Do not infer
   extra hardware precision from requested values the API cannot represent.
4. Controls: ALWAYS/NEVER; enabled versus disabled depth writes; disabled depth
   test; scissored depth-only writes; far/near endpoints; repeated identical draws.
   Subsequent comparisons must expose whether each initialization actually wrote.
5. Later: varying Z triangles with nonunit W, fragment discard, and depth-only
   writes preserving stencil. Keep these distinct from the basic conversion test.

## Interpretation limits

The result measures the installed driver's complete rendering path, not direct
internal GPU arithmetic. Agreement with one quantizer is a candidate model, not
proof of all tie cases. Failed framebuffer setup or GL errors invalidate cases.
Color readback reveals comparison outcomes, not physical depth address layout.
Any raw depth storage experiment needs a separately verified mapping/copy path.

The probe should run unattended, show stage and case progress, flush USB output
after every case, and display completion only after output handles close. No
navigation interaction is needed while this offscreen precision probe runs.

## Primary API references inspected

- https://registry.khronos.org/OpenGL-Refpages/es2.0/xhtml/glDepthFunc.xml
- https://registry.khronos.org/OpenGL-Refpages/es2.0/xhtml/glDepthRangef.xml
- https://registry.khronos.org/OpenGL-Refpages/es2.0/xhtml/glClearDepthf.xml
- https://registry.khronos.org/OpenGL-Refpages/es2.0/xhtml/glReadPixels.xml

Downloaded references are retained under tmp/depth_precision_sources/.
