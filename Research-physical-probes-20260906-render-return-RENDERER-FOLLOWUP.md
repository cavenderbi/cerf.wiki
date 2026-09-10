> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/physical_probes_20260906_render_return/RENDERER_FOLLOWUP.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Renderer follow-up from the broad physical capture

The completed portion of RUN_20260906_174030_00 supplies useful renderer evidence without another hardware trip. Capture completion is distinguished from rendering correctness below.

## Faceness and bin visibility

All 10,044 packets in 184 nonempty used command ranges frame correctly. All 34 eligible face-producing streams match the measured contiguous LSB-first packing, including helper entries and crossings of word boundaries. Per-draw BIN offsets differ from the implicit face cursor; they must not be conflated. See [decoded evidence](Research-faceness-suite-decode-20260906-report).

The independent geometric comparison covers 40 unclipped color captures. All 16 boundary-width cases have zero interior mismatches. Of the other 24, only cases 9 and 10 mismatch: 2,025 interior pixels each. Comparing complete images to the matching successful case finds 2,304 changed pixels each, three right-edge triangle fragments. Edge pixels explain the difference between these counts. See geometry_validation.json and ../gpu_render_suite/validate_return_geometry.py.

The second 204,800-byte bin allocation retains case 6's bytes across changed draw splits. The new offsets in cases 9/10 select stale triplets that omit precisely the three observed fragments. The first bin updates and the face stream remains correct. Both export addresses and their offsets are programmed. This strongly favors stale second-bin visibility over a face-packing error; CPU cache coherence and actual GPU consumption remain unverified. These two anomalous images must not be treated as unconditional renderer goldens.

A complete faceness implementation still needs justified producer-reset, flush padding, helper classification and consumer-reset behavior. The current evidence does not authorize ignoring reset/fetch or skipping all helper side effects.

## Concrete renderer changes supported

1. RGBA8888, round mode zero, dithering disabled: truncate normalized output instead of rounding to nearest. Captured native color/mask outputs and the GLES dithering conversion rule support the bounded correction. Other formats, modes and provisional dithering remain separate.
2. Constant DEPTH16 values: the measured conversion is min(floor(z_viewport * 65536), 65535), for finite constant viewport depth in [0,1]. The guest's normal viewport already applies the 65535/65536 scale. Applying that scale again inside the renderer fails captured thresholds. The selected model matches all 24 captured precision and 24 comparison cases. This is capture-derived evidence, not a universal OpenGL conversion rule. See [depth analysis](Research-depth-fixed-evidence-20260906).

These bounded changes do not establish complete PM4 replay of the probe. Existing stencil, attachment-format, interpolation and faceness restrictions remain material. No claim is made that Navigation's remaining halt is resolved.

Delivered as two directly stacked commits above the checkpoint supervisor:

- `codex/gpu-color-truncation`, `3b28c409`, parent `77685766`: RGBA8888 truncation. The actual shader/raster/GMEM/resolve fixture exactly matches all 16 native color-mask images; all 256 byte round-trips and 16 swapped masks pass. The fixture uses a captured constant-output shader, not an invented value for missing inherited constants in the longer native program. Thirty-five other format/rounding/dither combinations remain byte-identical across 1,507,328 compared bytes.
- `codex/gpu-depth16-constant-range`, `3f0e8089`, parent `3b28c409`: constant fractional depth. Actual raster tests pass all 65,536 logical code identities, all 48 captured precision/comparison outcome adaptations, upper endpoint saturation, fractional save/restore, masks and transactional rejection of invalid input. Existing two-byte color attachment and dormant-stencil guards remain, so this is not complete replay of the probe's RGBA8 depth commands.

Both changes passed independent review. Tests remain uncommitted in the task worktrees/root tmp and are additionally archived under `tmp/renderer_capture_followup_20260906`. Main and baseline media were not changed.

## Further work from existing data

Blending is an observed unsupported renderer path. The first simple fixed-point model fails 11 of 21 captured factor cases; a revised model fits all 21 but was fitted after examining them. It needs stronger precision evidence before being called exact Z430 behavior. The corpus can still test documented blend equations separately from exact internal rounding.

No new dither cases ran during this capture. Missing stencil and interpolation outputs cannot count as successful measurements.

The application shader replay reaches both bin exports for every supplied input vertex. Bin0 matches all 210 physical bytes in each tested long case. Seven initial bin1 mismatches occur at conversion boundaries; an experimental nearest-byte conversion removes those seven, but shader intermediate precision remains a competing explanation. This is a distinct memory-export conversion path, not framebuffer color conversion. It was not changed. See [application replay evidence](Research-faceness-shader-analysis-application-findings).

Full Release/Win32 build of combined branch3f0e8089 passed. Build log, binary hash, commit/source identification and preserved test archives are in ../renderer_capture_followup_20260906. No Navigation runtime result is claimed.
