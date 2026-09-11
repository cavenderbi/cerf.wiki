# A2xx opcode reference compared with CERF's i.MX51 GPU

This page preserves the original static baseline audit against the [Mesa A2xx opcode reference](A2xx-shader-opcode-reference). The tables below describe the pre-implementation snapshot, not the newly implemented branches. See the [stage branch ledger](A2xx-stage-branches) for current implementation coverage, review bases, tests and remaining mode restrictions.

Snapshot: CERF commit `165d1bb2d8293d492fcdf505233058595004eeee`, inspected 2026-09-10, local checkout `D:\Repositories\cerf`, origin `https://github.com/gweslab/cerf.git`. The audited GPU files have no working-tree modifications. Existing unrelated changes are a modified `references/extract-wince-rom` submodule and an untracked `.claude/settings.local.json`. Mesa comparison revision: `0126f4388a5e60e6e733ea937b2f9254980bfa9c`.

## Summary

| Family | Named non-reserved identities | Execution paths present | Accepted as no-op substitute | Missing/rejected when active |
|---|---:|---:|---:|---:|
| Vector ALU | 30 | 28 | 0 | 2 |
| Scalar ALU | 50 | 42 | 0 | 8 |
| Control flow | 16 | 8, including actual NOP | 2 | 6 |
| FETCH | 9 | 2 | 0 | 7 |
| Total | **105** | **80** | **2** | **23** |

These counts describe dispatch coverage. They do **not** mean 80 fully conformant opcodes: addressing restrictions, stage restrictions, state handling and sampler limitations apply across otherwise implemented operations. An unsupported ALU opcode may also pass unnoticed when its write mask is zero, and a predicated-off instruction can return before validation. Reserved encodings and NONE sentinels are excluded from the denominator.

The arithmetic subset is broad. The principal missing capabilities are CUBE/address operations, special scalar constant operands, loops/calls, predicate-clean CF, and all fetch operations except vertex load and texture sample. Texture sampling itself is substantially narrower than the encoded A2xx instruction.

## Audited implementation sources

All CERF links below pin the audited commit:

- [Shader decoder/interpreter](https://github.com/gweslab/cerf/blob/165d1bb2d8293d492fcdf505233058595004eeee/cerf/socs/imx51/imx51_gpu3d_shader.cpp): `Run` at line 28, `Alu` at 95, `Fetch` at 265.
- [Shader state](https://github.com/gweslab/cerf/blob/165d1bb2d8293d492fcdf505233058595004eeee/cerf/socs/imx51/imx51_gpu3d_shader.h): 64 temporary vectors, 64 export vectors, memory-export records, input gradients and killed flag. No address register, loop stack, call stack or explicit LOD/gradient setter state.
- [Texture sampler](https://github.com/gweslab/cerf/blob/165d1bb2d8293d492fcdf505233058595004eeee/cerf/socs/imx51/imx51_gpu3d_texture.cpp): descriptor validation and `Sample` at line 19.
- [Raster integration](https://github.com/gweslab/cerf/blob/165d1bb2d8293d492fcdf505233058595004eeee/cerf/socs/imx51/imx51_gpu3d_raster.cpp#L340): interpolated-input gradients, pixel shader invocation and killed-fragment handling.
- [Draw/export integration](https://github.com/gweslab/cerf/blob/165d1bb2d8293d492fcdf505233058595004eeee/cerf/socs/imx51/imx51_gpu3d_draw.cpp#L128): bounded memory export format and vertex-shader invocation.

The preceding opcode reference links the corresponding Mesa header, assembler, NIR lowering, scheduler and disassembler. All numbers in the coverage tables below are decimal. Names retain Mesa spelling.

## Vector coverage: every named operation

| Opcodes | Names | CERF behavior |
|---|---|---|
| 0–3 | ADDv, MULv, MAXv, MINv | Componentwise add/multiply and std::fmax/fmin. |
| 4–7 | SETEv, SETGTv, SETGTEv, SETNEv | Compare sources 1 and 2; emit float 0/1. |
| 8–10 | FRACv, TRUNCv, FLOORv | Fractional part, std::trunc, std::floor. Source 2 is correctly omitted. |
| 11 | MULADDv | A*B+C per component; hardware fusion/rounding equivalence unproven. |
| 12–14 | CNDEv, CNDGTEv, CNDGTv | Select B or C according to A == 0, A >= 0, A > 0. |
| 15–17 | DOT4v, DOT3v, DOT2ADDv | Replicated dot result; DOT2ADD adds C.x. DOT3/DOT4 also read unused source 3: see finding below. |
| 18 | CUBEv | Missing; active vector write reaches vector-opcode rejection. |
| 19 | MAX4v | Ordered comparison reduction over A.xyzw, replicated to all result lanes. |
| 20–23 | PRED_SETE_PUSHv, PRED_SETNE_PUSHv, PRED_SETGT_PUSHv, PRED_SETGTE_PUSHv | Updates predicate using A.w/B.w; result counter uses A.x/B.x. Executes even with zero vector write mask. |
| 24–27 | KILLEv, KILLGTv, KILLGTEv, KILLNEv | Fragment kill if any lane comparison succeeds; replicated 0/1 result. Zero-mask side effects preserved; vertex stage explicitly rejected. |
| 28 | DSTv | Produces {1, A.y*B.y, A.z, B.w}. |
| 29 | MOVAv | Explicit vector-side-effects rejection, even with zero write mask once instruction predication passes. |

The predicate-push equations are `predicate = A.w == 0 && compare(B.w,0)` and replicated result `A.x == 0 && compare(B.x,0) ? 0 : A.x+1`. They are implemented, but the reference explains why Mesa's replicated scalar inputs do not prove the arbitrary-lane formula on i.MX51. The source comments cite Xenia for this detail.

## Scalar coverage: every named operation

CERF always uses decoded source 3 W as a and Z as b for ordinary scalar operands. A local `previous` value starts at zero for each `Run`. Scalar evaluation happens only for a nonzero scalar write mask or opcodes 27–39.

| Opcodes | Names | CERF behavior |
|---|---|---|
| 0–3 | ADDs, ADD_PREVs, MULs, MUL_PREVs | a+b, a+previous, a*b, a*previous. |
| 4 | MUL_PREV2s | Returns negative maximum finite float for sentinel/nonfinite previous, nonfinite b, or b <= 0; otherwise a*previous. |
| 5–6 | MAXs, MINs | std::fmax/fmin(a,b). |
| 7–10 | SETEs, SETGTs, SETGTEs, SETNEs | Compare a with zero and emit float 0/1. |
| 11–14 | FRACs, TRUNCs, FLOORs, EXP_IEEE | Fractional part, truncation, floor, std::exp2. |
| 15–16 | LOG_CLAMP, LOG_IEEE | std::log2; CLAMP replaces negative infinity with negative maximum finite float. |
| 17–19 | RECIP_CLAMP, RECIP_FF, RECIP_IEEE | Reciprocal; CLAMP bounds to finite float limits; FF replaces infinities with signed zero. |
| 20–22 | RECIPSQ_CLAMP, RECIPSQ_FF, RECIPSQ_IEEE | Reciprocal square root with analogous clamp/FF handling. |
| 23–24 | MOVAs, MOVA_FLOORs | Missing; scalar-opcode rejection when scalar mask is nonzero; otherwise skipped. |
| 25–26 | SUBs, SUB_PREVs | a-b and a-previous. |
| 27–30 | PRED_SETEs, PRED_SETNEs, PRED_SETGTs, PRED_SETGTEs | Sets predicate from comparison with zero; scalar result is 0 when true and 1 when false. |
| 31 | PRED_SET_INVs | Predicate is a == 1; scalar result is 0 for a==1, 1 for a==0, otherwise a. |
| 32 | PRED_SET_POPs | Subtracts one; predicate true when result <= 0; then clamps result to zero. |
| 33 | PRED_SET_CLRs | Predicate false, scalar result maximum finite float; does not read source 3. |
| 34 | PRED_SET_RESTOREs | Predicate is a == 0, scalar result a. |
| 35–39 | KILLEs, KILLGTs, KILLGTEs, KILLNEs, KILLONEs | Fragment kill based on comparison to zero, or a==1 for KILLONE; scalar result 0/1. Vertex stage rejected. |
| 40 | SQRT_IEEE | std::sqrt. |
| 42–47 | MUL_CONST_0, MUL_CONST_1, ADD_CONST_0, ADD_CONST_1, SUB_CONST_0, SUB_CONST_1 | Missing special operand decode and execution; rejected when scalar mask nonzero, otherwise skipped. |
| 48–49 | SIN, COS | std::sin/cos on a. |
| 50 | RETAIN_PREV | Leaves scalar equal to previous; can broadcast it to the scalar destination. Does not read source 3. |

All executed scalar operations assign `previous = scalar` before output saturation, including the predicate/kill group. RETAIN_PREV reassigns the unchanged value. Ordinary zero-mask arithmetic is skipped, so it cannot update previous. Whether that is correct for arbitrary hardware programs remains a separate question; the existing reference does not establish the hardware rule.

## Control-flow coverage

| Opcode | Name | CERF behavior |
|---:|---|---|
| 0 | NOP | Actual no-op. |
| 1 | EXEC | Executes selected instruction span. |
| 2 | EXEC_END | Executes span and terminates, including a zero-count clause. |
| 3 | COND_EXEC | Boolean-constant conditional clause. |
| 4 | COND_EXEC_END | Boolean-conditional body, but termination is unconditional. |
| 5 | COND_PRED_EXEC | Predicate-conditional clause. |
| 6 | COND_PRED_EXEC_END | Predicate-conditional body, but termination is unconditional. |
| 7 | LOOP_START | Rejected as control opcode. |
| 8 | LOOP_END | Rejected as control opcode. |
| 9 | COND_CALL | Rejected as control opcode. |
| 10 | RETURN | Rejected as control opcode. |
| 11 | COND_JMP | Force, predicate or boolean-constant branch to 10-bit CF index. Direction and address_mode ignored. |
| 12 | ALLOC | Accepted and ignored; no allocation model. |
| 13 | COND_EXEC_PRED_CLEAN | Explicit predicate-clean-control rejection. |
| 14 | COND_EXEC_PRED_CLEAN_END | Same explicit rejection; later generic conditional logic is unreachable for it. |
| 15 | MARK_VS_FETCH_DONE | Accepted and ignored; no completion-state model. |

CF packing, opcode extraction, 9-bit EXEC address, 10-bit jump target and two-bit slot classification agree with the reference. Boolean constants come from register 0x4900 + index/32. The interpreter uses serialize bit 0 to select fetch but ignores synchronization bit 1, yield and vc; sequential execution substitutes for scheduling.

`Run` derives the CF extent from the first EXEC-family address, as Mesa's disassembler does. It accepts up to 1536 dwords (512 slots), with a 4096-CF-step budget. Those are interpreter bounds, not proof of hardware limits. It decodes three-bit counts without limiting them to Mesa's six-slot emission maximum. There is no loop/call state, and CF address-mode flags are not generally validated.

## FETCH and texture coverage

| Opcode | Name | CERF behavior |
|---:|---|---|
| 0 | VTX_FETCH | Implemented with format/address restrictions below. |
| 1 | TEX_FETCH | Calls bounded 2D sampler below. |
| 16 | TEX_GET_BORDER_COLOR_FRAC | Rejected as fetch opcode. |
| 17 | TEX_GET_COMP_TEX_LOD | Rejected as fetch opcode. |
| 18 | TEX_GET_GRADIENTS | Rejected as fetch opcode. |
| 19 | TEX_GET_WEIGHTS | Rejected as fetch opcode. |
| 24 | TEX_SET_TEX_LOD | Rejected as fetch opcode; invocation has no explicit LOD state. |
| 25 | TEX_SET_GRADIENTS_H | Rejected as fetch opcode; no setter state. |
| 26 | TEX_SET_GRADIENTS_V | Rejected as fetch opcode; no setter state. |

Vertex fetching supports formats 36/37/38/57 (one/two/four/three 32-bit floats) and format 6 (four unsigned bytes, normalized or unnormalized). It rejects selector 3, non-integral/negative/nonfinite indices, unsupported buffer type, nonzero exponent adjustment, signed byte format and buffer overruns. Address units depend on TP0_CHICKEN bit 1: set means bytes, clear means four-byte units. This goes beyond the Mesa byte-stride patching example and is explicitly grounded by the source's same-chip comments. Relative source/destination addressing is rejected.

The sampler supports 2D textures, format IDs 2/4/6/10/15, linear or tiled base-level storage, repeat/mirror/edge clamping, normalized or base-level denormalized coordinates, and point or bilinear spatial filtering with matching min/mag modes. It rejects register LOD, explicit gradients, LOD bias/offset controls covered by its masks, unsupported descriptor modes, other dimensions and formats. Texture fetch identity alone therefore does not imply general GLES texture coverage.

Mipmapping is a narrower path: tiled format 6 or 10, square power-of-two size at least 32, pitch equal to width, specific full-chain level/packing state, bilinear spatial and linear mip filtering, normalized coordinates and computed LOD enabled. It requires source gradients. The rasterizer supplies derivatives for interpolated input registers; every ALU register write and FETCH destination invalidates that register's gradient availability. Consequently even moving or modifying texture coordinates can prevent a later mipmapped sample. Shader ALU is not executed as a full derivative-producing quad.

Destination fetch swizzles correctly handle XYZW, zero, one and preserve; code 6 is rejected. Predicate gating happens before fetch validation. Some fields are accepted without modeled behavior, such as sample-location choice and fetch-valid-only; acceptance must not be called conformance for those controls.

## Cross-cutting matches and restrictions

- Full eight-bit constant indices, six-bit temporary indices, temporary absolute modifier, negation and relative ALU swizzle decoding match the reference. Temporary bank-select bit 6 is rejected. Constant addressing uses the configured stage base unless ALU bit 29 selects base zero.
- Relative ALU destinations and const-relative flags are rejected. No address-register state exists; the export32/base-zero behavior must not be confused with general relative addressing. Low-precision FP16 mode is not modeled.
- ALU predicate selector 1 is rejected; 2/3 gate against the predicate. Vector and scalar source values are evaluated before either destination is written, avoiding a basic paired-slot aliasing bug.
- Scalar and vector predicate writers in one slot are explicitly rejected. Fragment kills retain zero-mask side effects; vertex kills are rejected regardless of destination mask after instruction predication passes.
- Export writes use separate storage. Memory exports are limited to address/data pair 32/33, with a full data mask and prior address export. Registers 34–61 are rejected. The draw path supports a specific one-byte bin export descriptor; this is not general memory export.
- Pixel memory exports are rejected by the rasterizer before its killed-fragment check. For ordinary color/depth output, the killed check precedes depth/color writes, so killed fragments do not commit those outputs.
- Arithmetic uses host float/math-library behavior. Predicate formulas, MAX4 tie priority, FF/CLAMP rules and DST are concrete implementation choices, some attributed to related Xenos sources; they are not same-chip precision results.

## Findings and priorities

### 1. Confirmed unnecessary source dependency in DOT3/DOT4

At [shader.cpp line 139](https://github.com/gweslab/cerf/blob/165d1bb2d8293d492fcdf505233058595004eeee/cerf/socs/imx51/imx51_gpu3d_shader.cpp#L139), the source-3 load covers all vector opcodes 11–17. DOT4 (15) and DOT3 (16) use only sources 1 and 2 in Mesa's definition and in CERF's arithmetic. A valid dot instruction whose unused source-3 encoding names an unprogrammed constant is rejected before the dot calculation. Mesa zero-initializes unused fields, so a zero source-3 selector/index can cause an otherwise unnecessary constant-zero read. This is a concrete operand-dependency mismatch, independent of uncertain hardware arithmetic semantics.

Smallest follow-up: load source 3 only for 11–14 and 17, with a regression case whose two dot sources are present and unused constant source 3 is absent. No fix was applied in this comparison.

### 2. Conditional END termination is broader than conditional execution

At [shader.cpp line 86](https://github.com/gweslab/cerf/blob/165d1bb2d8293d492fcdf505233058595004eeee/cerf/socs/imx51/imx51_gpu3d_shader.cpp#L86), opcodes 4 and 6 return even when their body condition was false. This prevents later clauses from executing. The prior reference flags related-chip evidence for termination only on successful condition, but does not prove it for i.MX51. Treat this as a high-impact semantic risk requiring a same-chip fixture, rather than asserting that Mesa's assembler proves the correct replacement.

### 3. Opcode presence overstates previous-result and addressing support

Scalar ordinary zero-mask operations do not update previous; address operations and special CONST operations are absent. Programs using hidden-state chains or indexed data can fail even though most arithmetic mnemonics are implemented. Verify previous-result lifetime and special-source decode before broadening coverage claims. Unsupported zero-mask instructions are not consistently rejected, so successful return is not a reliable opcode-support test.

### 4. Explicit LOD is a complete missing path

Mesa emits SET_TEX_LOD plus a register-LOD TEX_FETCH. CERF rejects the setter, rejects register-LOD sampling and has no state to connect them. Adding the opcode case alone would leave the path unusable. Implement and validate setter state, predication, invocation reset and sampler use together once the computed/register LOD combination is established.

### 5. CUBE, CF and derivative support require their consumers

CUBEv is missing and the sampler rejects cube dimensions. MOVA requires an address-register consumer. Loops/calls need stack/target/address rules, and GET_GRADIENTS needs actual derivative semantics. These should be tracked as functional paths rather than isolated switch cases. ALLOC and MARK_VS_FETCH_DONE remain explicitly categorized as no-op substitutes.

## Validation performed

Read the full shader interpreter and texture sampler, inspected state and draw/raster consumers, and compared dispatch cases against the Mesa enum inventory. The counts include every named non-reserved opcode exactly once. Checked wiki formatting. No executable shader fixture, emulator run, hardware measurement, or arithmetic conformance test was performed; findings are labeled accordingly. Existing unrelated working-tree changes were left alone.
