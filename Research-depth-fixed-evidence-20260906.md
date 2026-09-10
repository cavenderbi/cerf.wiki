> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/depth_fixed_evidence_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# DEPTH16 constant-range evidence — 2026-09-06

Analysis only; no renderer, probe, or media changes. Inputs: `tmp/physical_probes_20260906_render_return/RUN_20260906_174030_00`, suite `tmp/gpu_render_suite/cases/fixed_state.c`, renderer branch `codex/gpu-render-suite-resume` at 77685766.

## Conclusion

A bounded constant-depth extension is justified by the captured comparisons and precision thresholds: for finite, constant **viewport-transformed** depth z in [0,1], use `min(floor(z * 65536), 65535)`. Do not multiply by 65535 again: the guest already scales normal viewport depth by 65535/65536. This is a hardware-capture-derived rule, not a claim that the OpenGL specification universally mandates truncation. Preserve unsupported interpolation, out-of-range/clipping, stencil, attachment-layout, and shader-depth-export guards.

Confidence: high for the captured constant cases and their observed integer boundaries; incomplete for arbitrary threshold ties, slopes, physical GMEM layout, or preservation copies. The evidence supports this smallest next milestone, not complete depth emulation.

## Captured outcomes

52 complete depth outputs exist: 24 comparison, 24 precision, two write-mask, two depth-range. Defined interpolation cases have **no capture** in this returned run. The precision sweep is incomplete: reference .125 has variants4–7, reference .5 variants20–33, reference .875 variants34–39. Missing cases cannot count as passes.

`depth_fixed_evidence_20260906.json` records each case, group, variant, red/green pixel counts, state line, and batch. Every captured constant-depth result is uniform over all 16384 pixels.

- Comparisons F067–F090: NEVER rejects all; LESS/LEQUAL accept nominal .25 and .5, reject .75; EQUAL rejects all; GREATER/GEQUAL accept only .75; NOTEQUAL/ALWAYS accept all. In particular, nominal draw .5 is less than clear .5.
- F091 (depth writes disabled for first draw) is all green; F092 (enabled) all red.
- Precision F113–F120 pass through nominal `.5 + 2/262144`; F121–F126 reject from `.5 + 3/262144` onward.
- F100 passes at nominal `.125 - 1/262144`, discriminating another nearest-rounding candidate.
- F145 near/far=.25/.75 passes; F146 reversed range1/0 rejects. Default-range F144 is missing.

## PM4 evidence resolves the apparent API discrepancy

Case118 `B007_00/PROBE.TXT:611–654` records nominal candidate .5 and six vertices with z=0,w=1. Its used primary stream is `D00056.BIN` (2000 bytes). Framing was parsed from offset zero with packet count bounds; no resynchronization or allocation-tail interpretation was used.

At DWORD365 that stream writes Z_SCALE (0x2113) and Z_OFFSET (0x2114) both `0x3EFFFF00 = 0.49999237060546875 = .5*(65535/65536)`. Clear draws instead write Z_SCALE=.5, Z_OFFSET=0, control0x7E. There is no RB_DEPTH_CLEAR write in this used primary stream: this driver performs the clear with DRAW_INDX RECTLIST.

Thus the actual raster input for nominal .5 is .49999237060546875, not .5. Multiplication by65536 yields32767.5 and truncation yields32767; the clear's constant .5 yields32768. This explains LESS passing without inventing different hardware quantizers for clear and ordinary draws. The driver clear-position path still needs direct decoded vertex confirmation when reproducing the complete command stream; prior depth-clear capture establishes its constant endpoint position.

Case100 `B006_00/D00034.BIN` includes additional clear Z_SCALE=`0x3E000000` (.125), OFFSET0, then normal scale/offset0x3EFFFF00. Case145 uses scale0x3E7FFF00, offset0x3EFFFF00; case146 scale0xBEFFFF00, offset0x3EFFFF00. All are consistent with the actual programmed viewport model.

The temporary parser/model checker `depth_fixed_decode_20260906.py` evaluates six natural same-quantizer candidates using actual viewport normalization. Across all24 precision observations:

| Scale | Rounding | Mismatching cases |
|---|---|---|
|65535|floor|98,99,100,118,119,120|
|65535|nearest|100|
|65535|ceil|98,99,100,118,119,120|
|65536|floor|none|
|65536|nearest|100,118,119,120|
|65536|ceil|98,99,100,116,117,118,119,120|

The selected model independently predicts all24 comparison outcomes with no mismatch, plus write ordering and the two captured depth-range outcomes. This was post-capture model comparison, not a prospective blinded holdout. Other more elaborate models are not excluded merely by these finite observations.

Arithmetic precision matters: case120 transforms to0.499999999883584678 in the existing double calculation, quantizing to32767. Premature float32 rounding changes that to0.5 and code32768, contradicting its observed pass. Preserve the current double calculation through quantization; this evidence does not identify the GPU's complete internal arithmetic pipeline.

## Primary references and boundaries

- [NXP depth format and compare enums](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h#L1521-L1539): DEPTHX_16=0 and comparison selectors. Register definitions at [yamato_registers.h](https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L13212-L13439) establish format/control fields, not the conversion multiplier or tie rule.
- [Khronos GLES2.0.25](https://registry.khronos.org/OpenGL/specs/es/2.0/es_full_spec_2.0.pdf), section3.5.1, printed p58/PDFp67: window-depth interpolation is affine in screen barycentrics; perspective-correct varying weights must not be reused. Section2.1.2 describes fixed-point nearest conversion at the API abstraction. Neither establishes this chip's internal viewport encoding, and the observed driver normalization matters.
- [Mesa a2xx depth-clear code](https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/fd2_draw.c#478) casts `0xffff * depth` for its own clear packet. This is a different driver clear path and is not evidence that CERF should multiply its already-transformed depth by65535.
- Ford `librenderboy.dll` clear viewport emitter at0x41CD2628–0x41CD2648, preserved permitted guest disassembly `tmp/depth_guest_disasm_20260906.txt`; normal viewport packet bytes above are stronger direct evidence for the captured workload.

Current raster restrictions also reject these suite configurations independently: the suite uses COLOR_INFO5 (four-byte color), while depth currently requires two-byte color; normal DEPTHCONTROL includes disabled stencil fields such as0x0070079E, currently rejected by the mask0x7E. These require separately evidenced work. Do not silently widen them as part of quantization.

## Minimal implementation/validation plan

1. Keep the existing constant-depth equality check but accept finite z in[0,1]. Quantize once per triangle using floor(z*65536), saturating only the exact upper endpoint to65535. Do not clamp out-of-range inputs into success.
2. Retain attachment, color-format, stencil, shader export, MSAA, and transactional-write restrictions. No save-state schema change is needed: depth remains bytes in serialized GMEM.
3. Exercise the actual raster with captured viewport values and constant vertices using the already-supported attachment configuration. Match all24 precision and24 comparison constraints, and label this a unit-level adaptation of the captures, not complete PM4 replay.
4. Verify every representable input code k/65536 maps back to k (including65535), exact z=1 maps65535, write masks, unchanged excluded bytes, fractional save/restore, and failure without writes on nonconstant/out-of-range values.
5. Further hardware work should capture direct depth or preservation-copy bytes, boundary values immediately around integer transitions, and missing interpolation cases. Only then assess interpolation precision, byte order/layout, and shader-exported depth. The existing source-only interpolation tests are not hardware results.
