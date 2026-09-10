> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/physical_probes_20260906_render_return/RENDERER_READINESS.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Bounded renderer readiness

Recommended first change: honor non-dithered RGBA8888 color truncation for captured COLOR_ROUND_MODE=0. General ADD blending is an important next gap, but exact blend arithmetic is not established by these captures.

## Evidence for immediate rounding correction

Current imx51_gpu3d_raster.cpp:14-18 uses lround(channel*maximum) whenever dithering is disabled (also for alpha). The ordinary 32-bit output path at294-296 calls it. RB_COLOR_INFO COLOR_ROUND_MODE is currently neither interpreted nor rejected.

Native B000 case1: 10,352 background pixels are RGBA31,63,127,191 for GL clear(.125,.25,.5,.75); 6,032 triangle pixels are255,63,127,127 for GL color(1,.25,.5,.5). All16,384 pixels in cases10/11/14/18/25 match the respective masked combinations of these truncated channels. Case25 is255,0,63,127 throughout. Current lround would instead give blue64/alpha128 for case25. This is direct observed output, not a mock conformance result.

The actual submitted command buffers record RB_COLOR_INFO2001=00000005 (format5, roundmode0), RB_COLORCONTROL2202=00000C27 (blend disabled, dithering disabled), and expected COLOR_MASK2104. roundmode_readiness.json records packet offsets, exact register writes, pixel histograms and raw hashes for six cases. The public CPU command captures explicitly warn partial_current_buffer=1/cache_invalidation_unverified=1: they are driver-emission evidence, not proof that every dumped private byte is coherent hardware state. Consistency between GL requests, emitted states and pixel results strengthens this particular association.

Primary sources:
- NXP a1638da9d9fda588979360b33390cf612a256829, yamato_registers.h13185-13207, RB_COLOR_INFO fields COLOR_FORMAT4, COLOR_ROUND_MODE2, COLOR_LINEAR1. https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h
- Khronos ES2.0.25 section4.1.7 printedpage100 says disabled dithering truncates to framebuffer component precision: https://registry.khronos.org/OpenGL/specs/es/2.0/es_full_spec_2.0.pdf
- Mesa e97ad7482b2af1f69176d4af43a26a44c70cdac8 a2xx.xml1430-1458 defines BLEND_CONTROL and COLORCONTROL fields: https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/registers/adreno/a2xx.xml

Bounded proposed implementation: retain existing clamps; truncate normalized8888 components for nonresolve, dither-disabled roundmode0. Explicitly distinguish unsupported nonzero roundmodes rather than pretending all modes are equivalent. Do not extrapolate this capture to RGB565, RGBA4444, enabled-dither matrix or blend-internal precision. Resolve copies must preserve stored bytes. Primary field docs establish layout; observed mode0 behavior plus ES truncation establishes the candidate, not a general enum interpretation for modes1-3.

Acceptance: production conversion fixture must produce exact bytes for physical case25 and masked cases10/11/14/18, endpoints0/1 and previously stored masked channels. Then actual full command replay should be compared against original RAW images once other required command/shader/raster states are supported. Do not clear unsupported captured registers to manufacture full replay success. Existing full raster capture tests need to distinguish prior host round-to-nearest expectations from physical goldens.

## ADD blending candidate and uncertainty

Current raster line103 requires BLEND_DISABLE; BLEND_CONTROL is never read. Native cases38/41 request ADD,SRC_ALPHA,ONE_MINUS_SRC_ALPHA and emit COLORCONTROL=C07, BLEND_CONTROL=07060706. All16,384 pixels per image are110,63,127,159. NXP BlendOpX enum1571-1588 defines SRC_ALPHA6, inverse7; CombFuncX1593-1599 defines ADD0. NXP BLEND_RED/GREEN/BLUE/ALPHA fields are8-bit registers, not floating-point colors.

blend_readiness.json reconstructs all21 available blend captures (26,33-52), recording exact draw-time registers, command hashes, original raw hashes and pixel comparisons. The original clear is31,63,127,191; incoming GL color(.75,.25,.5,.5) is represented in candidate models as191,63,127,127.

Competing arithmetic models:
1. Quantized factor b, inverse256-b, output summed products divided by256 and truncated: matches10/21 images. Cases35-37,42-49 falsify generality.
2. Expand factor b to b+(b>>7), inverse256-expanded, same product sum: matches21/21 available full images. This model was fitted after inspecting model1 failures, so these are NOT independent held-out validation. It is a useful reproducible hypothesis, not a hardware specification. Other piecewise/rounding formulas can agree on the same few source/constant values.
3. Floating-point ES equations with current lround do not reproduce even cases38/41 exactly. Core ES2 section4.1.6 defines factors/equations but does not specify this GPU's blend multiplier precision.

A first bounded ADD implementation could initially accept factorZERO/ONE/SRC_ALPHA/ONE_MINUS_SRC_ALPHA and equal RGB/alpha equations, but must document precision approximation and report exact mismatches. It should not claim compatibility with all21 factors from a fitted conversion. Destination decode must occur in logical RGBA before swap/masking; blending precedes output quantization. Include two-triangle shared-edge and successive-draw tests so staged writes do not blend the same covered sample twice or lose previous-draw updates.

Existing cases27-32 and53-58 were not captured successfully and are already scheduled for resume; they provide ONE/ZERO, source-color and subtraction/separate/saturate coverage. They mainly reuse the same quarter-valued source colors, so they help equation/selector validation more than deciding conversion precision. New future alpha/constant ramps near representable boundaries would distinguish the proposed factor expansion; no new probe work was done for this task.

No renderer source or USB files changed. All analysis artifacts remain ignored/uncommitted. Physical capture completeness is distinct from correctness; exact scalar model matches do not establish full CERF execution of these cases.
