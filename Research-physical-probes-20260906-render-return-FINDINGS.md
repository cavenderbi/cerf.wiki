> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/physical_probes_20260906_render_return/FINDINGS.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Rendering capture return, 2026-09-06

Original run: `RUN_20260906_174030_00`. All 4,157 files copied from USB and SHA-256 verified against `archive_manifest.json` before package modification.

The summary records 30.087 minutes of worker execution. User cancellation interrupted STREAM case 7 in group 34; the worker exited after termination. `worker_still_active=0`, `cancelled=1`, supervisor `output_failed=0`. Dither groups 35–85 were never started.

## Capture coverage and failures

- TEXTURE: all 96 cases captured, no reported API failures or skips.
- FACE: all 46 cases captured, no reported case failures. Color readback is evidence, not a conformance pass.
- STREAM: cases 1–6 captured, case 7 interrupted, case 8 not attempted.
- FIXED: seven batches reported output failure creating CASE.TXT with Windows error 32. These are probe output sharing failures, not GPU exceptions. The supervisor opened CASE.TXT with only FILE_SHARE_READ, preventing a concurrent worker write open. Status polling made the failure intermittent.
- The old worker continued selecting later case IDs after the sticky output error. Consequently CASE.TXT and CASE_SELECTED are not valid completion evidence. In group 3, a successful recovery of case 64 does not mean cases 49–63 were captured. Resume must validate a full-range successful worker or retry the entire group.
- Stencil-only configurations explicitly report framebuffer status 8CDD (FRAMEBUFFER_UNSUPPORTED), including cases 147–173 and others. They were skipped, not captured. A successful worker exit includes these explicit skips. Group 9 must be revisited if attachment selection is repaired.

## Initial visual evidence

`faceness_boundary_contact.png` shows all 16 boundary cases at widths 736, 768, 800 and 1024. At each width, the long draw before and after the short draw has byte-identical RGBA readback (cases 31/33, 35/37, 39/41 and 43/45). The visible triangles extend across the target; there is no obvious right-edge truncation in these contact-sheet views. This supports stable output for these particular sequences. It does not establish CPU cache coherence of the private allocation dumps, hardware tiling formulas, or general faceness correctness.

The new raw allocations, command snapshots, exact vertices and RGBA outputs are retained for later decoder/layout analysis. The current task repairs resumability and capture coverage; it does not change emulated GPU behavior.

File-sharing reference: [Microsoft CreateFile (Windows CE 5.0)](https://learn.microsoft.com/en-us/previous-versions/windows/embedded/aa517318(v=msdn.10)) documents FILE_SHARE_READ and FILE_SHARE_WRITE. The conflicting open flags above are code-derived and error32 is directly recorded in the returned logs.

## Update prepared from this return

Checkpoint migration accepts 26 full, successful, non-skipped groups: 0, 2, 4, 7, and 12–33. Groups 1, 3, 5, 6, 8, 9, 10, 11 and 34 must replay; groups 35–85 were never attempted. Fixed-state coverage in the old return is 109 captured, 31 explicitly skipped, with the remainder interrupted or not reached.

The stencil fallback retries an unsupported stencil-only framebuffer with the advertised packed object attached at both depth/stencil points while depth testing remains disabled. Native cases 179/180 already used this packed layout and logged depth24/stencil8. The retry is still checked for completeness and API errors; it is not a claimed hardware correctness result. Details: ../gpu_render_suite/stencil_fallback.md.

Measured worker time by family: fixed7.97min, textures6.62min, faceness14.64min, stream0.86min. Dither has no timing sample in this return.
