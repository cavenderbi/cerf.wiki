# A2xx implementation plan for CERF

Implement the differences identified in the [CERF comparison](A2xx-CERF-implementation-comparison), using the [opcode reference](A2xx-shader-opcode-reference) as the encoding inventory. Baseline: CERF `165d1bb2d8293d492fcdf505233058595004eeee`, Mesa `0126f4388a5e60e6e733ea937b2f9254980bfa9c`. Recheck affected code before beginning because this plan describes that snapshot.

This is a plan only. Each numbered stage is a separately trackable implementation issue with its own acceptance criteria. Every one of the 23 missing non-reserved opcodes and both no-op substitutes has its own stage. Existing opcode defects and shared execution restrictions have additional stages. Shared helpers should be reused; separate stages do not require duplicate implementations or a new abstraction per opcode.

## Delivery rules

Use the existing shader, texture, raster and draw services. Keep production changes in the code repository and run local tests without committing them, per the subsequent user instruction; keep research, evidence summaries and implementation documentation in this wiki. Link test fixtures/results from the wiki rather than copying research into the code repository. Do not create a second renderer or general ISA framework solely for this work.

For each stage:

1. Confirm the relevant encoding and distinguish same-chip evidence from related Xenos evidence. An uncertain stage starts with a bounded compiler-fixture or hardware probe; do not invent behavior to remove a rejection.
2. Add the smallest implementation and an independent regression fixture that checks the actual decoded instruction path. Expected values must not come from the implementation helper under test.
3. Exercise relevant predication, masks, source/destination aliasing, invocation reset and rejected modes. For stateful opcodes, validate both producer and consumer before calling the stage complete.
4. Run focused tests and affected captured-shader replay. Record exact accepted modes and remaining restrictions in the comparison page.

A verified no-op may be an appropriate final interpreter model for scheduling-only instructions. It requires an evidence-backed explanation and observable-equivalence check; merely accepting the opcode is insufficient. Hardware precision claims require measurements, while ordinary encoding and operand fixes can be validated without hardware.

## Suggested order and dependencies

Start with F01 and the two confirmed dot operand fixes. Next establish state/operand contracts, then implement the independent scalar-constant, address, CF and texture paths. Complete expensive derivative and uncommon sampler work after basic LOD and cube sampling. The order below is priority guidance; the explicit prerequisites control readiness.

```mermaid
flowchart TD
    F01["F01: fixture baseline"] --> DOT["A01/A02: DOT4/DOT3 fixes"]
    F01 --> F02["F02: operands and hidden state"]
    F01 --> F03["F03: CF target rules"]
    F01 --> F04["F04: texture state contract"]
    F02 --> ADDR["A04-A06: MOVA opcodes"]
    ADDR --> I01["I01: relative operand consumers"]
    F02 --> CONST["A07-A12: CONST opcodes"]
    F03 --> CF["C01-C10: CF semantics"]
    I01 --> LOOP["C04/C05: loop integration"]
    F04 --> LOD["T01/T02: explicit LOD path"]
    F04 --> CUBE["A13/T03: cube path"]
    F04 --> GRAD["T04/T05: explicit gradients"]
    F02 --> I02["I02: shader derivatives"]
    I02 --> QUERY["T06-T09: texture queries"]
    CF --> Z01["Z01: integration audit"]
    LOOP --> Z01
    CONST --> Z01
    DOT --> Z01
    LOD --> Z01
    CUBE --> Z01
    GRAD --> Z01
    QUERY --> Z01
```

Some instructions form inseparable runtime pairs. C04/C05 (loop start/end), C06/C07 (call/return), and T01/T02 (LOD setter/sample) remain separate implementation stages, but neither member earns end-to-end support status until the pair passes an integrated test. They may ship together.

## Foundation stages

### F01 — Establish executable shader fixtures

**Work:** Locate and reuse existing GPU test/build facilities. Add a minimal direct-interpreter fixture entry point only if necessary. Fixtures must contain actual CF/ALU/FETCH words, required registers/descriptors, expected register/export results and expected rejection outcomes. Capture the current supported baseline before changes.

**Acceptance:** Run a vertex fetch, paired vector/scalar ALU, predicated clause, fragment kill and 2D sample through the real services. Ensure rejection checks can run without ending the entire test batch. Record the reproducible commands in the wiki. No broad new testing framework.

### F02 — Establish source usage, previous-result and paired-side-effect rules

**Requires:** F01. **Work:** Resolve ordinary scalar lane selection with non-replicated swizzles; zero-mask previous-result updates; RETAIN_PREV; previous-result timing relative to clamp; and old-state reads for paired slots. Identify per-opcode operand usage and side effects before tightening validation of inactive slots. Preserve Mesa's legal zero-initialized unused halves.

**Acceptance:** Independent chains for ADD_PREVs, MUL_PREVs, MUL_PREV2s, SUB_PREVs and RETAIN_PREV; predicated-off producers; zero masks; clamp; aliasing; fresh invocation. Use same-chip evidence for changes to unresolved rules. Unknown, reserved and NONE values are distinguished from supported operations; do not reject legitimate unused encodings indiscriminately.

### F03 — Establish CF extent, target and execution-mode rules

**Requires:** F01. **Work:** Specify CF-index versus instruction-slot units, program extent validation, target bounds, count handling and address_mode/direction semantics. Preserve accepted Mesa-generated shaders. Decide explicitly which synchronization/yield/vc controls are observationally irrelevant in a sequential interpreter and which remain unsupported.

**Acceptance:** Valid forward/backward targets, malformed targets, empty terminating EXEC, CF padding, boundary spans and bounded runaway execution. Do not turn Mesa's six-slot emission policy or its uncertain hardware-size comment into an unproven architectural limit.

### F04 — Establish texture state and sampling contracts

**Requires:** F01. **Work:** Determine the two-bit register-LOD field, computed/explicit/bias combinations, reset/lifetime rules and gradient setter layout. Add only state needed by the subsequent stages. Share sample addressing/filter calculations where queries must return the same quantities.

**Acceptance:** Pin encoded fixtures and expected outcomes for supported modes. Unresolved field combinations remain explicit rejections. A documented decoding model precedes implementation; an unimplemented state field alone is not completion.

## ALU stages

Each row below is a separate stage. Arithmetic fixtures also cover destination masks, modifiers and predicate gating where applicable.

| Stage | Opcode issue | Prerequisites | Implementation | Acceptance |
|---|---|---|---|---|
| A01 | DOT4v (vector 15): unused source 3 read | F01 | Exclude DOT4 from the third-source load. | Four-component result succeeds with source 3 naming an absent constant; paired scalar still reads source 3 when it genuinely needs it. |
| A02 | DOT3v (vector 16): unused source 3 read | F01 | Exclude DOT3 from the third-source load using the same corrected condition. | XYZ dot ignores W and absent source 3; paired scalar source use remains valid. |
| A03 | DOT2ADDv (vector 17): addend lane uncertainty | F01 | Verify C.x versus other lane selection on nonuniform C, then correct if needed. | Fixture discriminates addend lanes and confirms result replication; normal Mesa zero-addend dot2 remains unchanged. |
| A04 | MOVAs (scalar 23): missing | F02 | Add address state and the verified rounded conversion plus scalar result behavior. | Positive/negative rounding boundaries, limits, nonfinite conversion policy, zero-mask address side effect and predicate suppression; I01 consumer fixture before support sign-off. |
| A05 | MOVA_FLOORs (scalar 24): missing | F02, A04 | Reuse address conversion infrastructure with floor semantics. | Negative fractional input distinguishes floor from rounding; range/nonfinite cases and I01 consumer. |
| A06 | MOVAv (vector 29): missing | F02, A04 | Implement verified source lane, address update and vector result; retain old-state pairing semantics. | Nonuniform input identifies address lane, vector mask/result checked separately, I01 consumer and simultaneous-writer rule verified. |
| A07 | MUL_CONST_0 (scalar 42): missing | F02 | Implement verified special constant/temporary source decode and multiplication. | High constant indices, independently chosen source components, negate, temporary index boundaries and aliasing. |
| A08 | MUL_CONST_1 (scalar 43): missing | A07 | Add variant-1 index contribution using shared decode. | Paired 0/1 fixtures select different intended temporaries; suffix is not interpreted as literal one. |
| A09 | ADD_CONST_0 (scalar 44): missing | A07 | Reuse special decode with addition. | Distinct constant/temporary values expose any accidental ordinary W/Z decode. |
| A10 | ADD_CONST_1 (scalar 45): missing | A08, A09 | Add variant-1 addition. | Index distinction, independent swizzles and negate verified. |
| A11 | SUB_CONST_0 (scalar 46): missing | A07 | Establish operand order, then subtract using special decode. | Asymmetric values distinguish operand order; no reused expected-value helper. |
| A12 | SUB_CONST_1 (scalar 47): missing | A08, A11 | Add variant-1 subtraction. | Variant index and operand order independently distinguished. |
| A13 | CUBEv (vector 18): missing | F01 | Implement cube preparation from verified swizzled A/B operands, with explicit policy for ties and exceptional inputs. | All six faces, both axis signs, tie boundaries and Mesa ZZXY/YXZZ sequence; combine with T03 before claiming cube sampling. |

A01 and A02 can share one code edit and commit, but require separate regression assertions. A07–A12 should share one small source decoder; six stages do not justify six decoder implementations.

## Control-flow stages

| Stage | Opcode issue | Prerequisites | Implementation | Acceptance |
|---|---|---|---|---|
| C01 | COND_EXEC_END (CF 4): unconditional termination risk | F03 | Establish same-chip false-condition behavior; make termination follow the verified rule. | False boolean condition followed by an observable later clause, true condition termination, empty body and both condition polarities. |
| C02 | COND_PRED_EXEC_END (CF 6): unconditional termination risk | F02, F03 | Establish predicate-conditioned termination and whether entry or later predicate state matters. | Both entry predicate values, body predicate mutation and later-clause observability. |
| C03 | COND_JMP (CF 11): ignored mode/direction | F03 | Implement verified target modes or explicitly reject unsupported combinations. | Forward/backward, force, bool and predicate paths; target bounds and no unintended fallthrough. |
| C04 | LOOP_START (CF 7): missing | F03 | Decode loop constant/count/start/step; initialize bounded invocation-local loop state using verified widths and signedness. | Counts zero/one/multiple, nested entry and zero-count skip; complete together with C05. |
| C05 | LOOP_END (CF 8): missing | C04; I01 for indexed loops | Implement counter/iterator progression, exit and any proven break modes. | Descending step, nesting, zero/one/multiple iterations, accumulator boundaries, indexed body and budget exhaustion. |
| C06 | COND_CALL (CF 9): missing | F03 | Implement condition modes and verified return-address push/target behavior. | Taken and untaken bool/predicate/force forms, nesting and overflow behavior; complete with C07. |
| C07 | RETURN (CF 10): missing | C06 | Pop correct return PC; establish empty-stack behavior rather than importing Xenos assumptions. | Nested return order, return to following CF, empty return, invocation isolation. |
| C08 | COND_EXEC_PRED_CLEAN (CF 13): missing | F02, F03 | Establish condition source and scheduling meaning; share conditional EXEC execution where justified. | Condition polarities and predicate writes within/around clause; prove CLEAN does not require an invented predicate clear. |
| C09 | COND_EXEC_PRED_CLEAN_END (CF 14): missing | C08, C01, C02 | Apply established CLEAN behavior plus the verified terminating rule. | False path reaches later clauses, true path terminates if that is the established rule; predicate mutation and empty body. |
| C10 | ALLOC (CF 12): currently ignored | F03 | Determine observable export-allocation requirements; model validation/state only where required by sequential execution. | Position, parameter/pixel and memory sequences, repeated allocation and size boundaries; existing bin exports preserved. Document any justified no-op behavior. |
| C11 | MARK_VS_FETCH_DONE (CF 15): currently ignored | F03 | Establish whether this is solely a scheduling hint or has visible ordering/validation effects. | Marked versus unmarked valid fetch/export sequences compare equal if no-op is justified; define unsupported/malformed sequence policy from evidence. |

C04 and C05 must not adopt Xenos's wider address fields or reserved-bit loop flags. C06 and C07 must not assume a four-entry stack or empty RETURN behavior without A2xx evidence. Emulator safety bounds can be separate from the documented hardware behavior.

## FETCH and sampler stages

T02, T03 and T10 are separate issues within already-present TEX_FETCH. The seven missing FETCH opcodes each have their own stage.

| Stage | Opcode issue | Prerequisites | Implementation | Acceptance |
|---|---|---|---|---|
| T01 | TEX_SET_TEX_LOD (FETCH 24): missing | F04 | Write verified scalar LOD state with instruction predication and no ordinary destination writes. | Overwrite/persistence, selected component, predicated-off setter, fresh invocation; complete with T02. |
| T02 | TEX_FETCH (FETCH 1): register/computed LOD path | F04, T01 | Consume explicit state; implement only verified bias/override/computed combinations of the two-bit field. | Fractional and clamped LOD, explicit versus bias fixtures, both shader stages where supported, mip color distinctions and reset isolation. |
| T03 | TEX_FETCH (FETCH 1): cube dimension | F04, A13 | Decode cube resource layout and face selection; connect CUBE-produced coordinates to actual sampling. | Six differently colored faces, edge/tie cases, filtering and supported mip modes; unsupported layouts still reject. |
| T04 | TEX_SET_GRADIENTS_H (FETCH 25): missing | F04 | Store verified horizontal gradient components and connect use_reg_gradients to sampler consumption. | Nonuniform components distinguish layout; predicate suppression, overwrite, reset and observable sample LOD. |
| T05 | TEX_SET_GRADIENTS_V (FETCH 26): missing | F04, T04 | Add independent vertical state with shared sampler consumption. | Distinct H/V gradients, H-only/V-only initialization policy, predicate gating and anisotropic coordinate scales. |
| T06 | TEX_GET_GRADIENTS (FETCH 18): missing | F04, I02 | Return verified derivative component layout from real shader-coordinate evaluation. | Nonlinear coordinate ALU, adjacent lanes, primitive edges/helper lanes and divergent control flow; output swizzle/mask. |
| T07 | TEX_GET_COMP_TEX_LOD (FETCH 17): missing | F04, T02, I02; T04/T05 for explicit-gradient modes | Reuse the sampler's established LOD calculation, with query-specific bias/clamp/output rules proved independently. | Query versus actual mip choice, known gradients, explicit-gradient interaction and exact returned lanes. |
| T08 | TEX_GET_WEIGHTS (FETCH 19): missing | F04, T10 | Expose verified spatial/mip filter weights from shared address/filter calculations. | Texel center, half-texel, wrap edge and fractional mip positions; returned lane layout, offsets and supported filters. |
| T09 | TEX_GET_BORDER_COLOR_FRAC (FETCH 16): missing | F04, T10 | Implement verified border contribution using the same border-addressing rules as sampling. | Interior, edge, corner and out-of-range coordinates; point/linear contribution, output lanes and wrap modes. |
| T10 | TEX_FETCH (FETCH 1): remaining resource/control limits | F04; T02 for added LOD modes | Inventory and implement verified missing formats/dimensions, independent min/mag and mip modes, border modes, offsets/bias, sample-location and fetch-valid-only behavior. Keep per-mode acceptance records rather than relaxing masks wholesale. | One discriminating descriptor/instruction fixture per newly accepted mode; odd pitches, layout boundaries and invalid descriptors; query stages use these same calculations. |
| T11 | VTX_FETCH (FETCH 0): limited formats/controls | F01; I01 for relative modes | Add verified formats and sign/normalization/exponent controls needed beyond float vectors and unsigned RGBA8. Preserve TP0_CHICKEN byte/dword addressing. | Signed extrema, normalized conversion, exponent adjustment, selector validity, buffer edge, both address units and relative source/destination when supported. |

T10 is a bounded inventory stage followed by one mode at a time, not permission to approximate every sampler mode. Record each legal mode as implemented, still unsupported with a specific blocker, or proven irrelevant to this sequential model. Completing the opcode additions does not by itself close these resource restrictions.

## Shared integration and semantic qualification stages

### I01 — Relative addressing consumers

**Requires:** F02 and at least A04; coordinate with C04/C05 for loop-relative modes. **Work:** Implement verified a0/loop-address selection, constant indexing, temporary bank selection, relative destinations and FETCH address modes. Preserve export32's existing base-zero special case. Check width, wrapping and bounds from evidence rather than host array indexing assumptions.

**Acceptance:** MOVA-produced index actually changes a later read/write; negative and boundary indices; stage constant base; high eight-bit constant index; temporary bank; relative vertex/texture fetch; loop-driven indexed access and reset. Only verified modes are enabled. A04–A06 are not advertised as a complete indexed-shader path before this stage passes.

### I02 — Derivatives after shader ALU

**Requires:** F02, F04. **Work:** Replace the current loss of gradients on register writes with correct derivative-producing execution for the supported instruction set. Determine whether quad execution is needed; do not assume derivative propagation through arbitrary nonlinear operations is equivalent. Maintain helper invocation, divergence, kill and export rules.

**Acceptance:** Move, multiply, nonlinear coordinate calculation, divergent branch and primitive-edge sample agree with independent fixtures. Helpers never commit exports. Mipmapped sampling works after coordinate ALU; T06/T07 consume the same derivative source. Any remaining divergent/unsupported derivative cases stay explicit.

### I03 — Predicate-stack and simultaneous-writer qualification

**Requires:** F02. **Work:** Verify vector pushes 20–23 and scalar predicate operations 27–34 with non-replicated lanes and nesting counters. Establish simultaneous scalar/vector predicate-write ordering or prove such combinations invalid before removing the current rejection.

**Acceptance:** Each comparison polarity, nested if/else/pop, restore/clear, zero masks, predicated-off updates, nonuniform X/W and simultaneous writers. Track an independent assertion for each affected opcode; sharing test setup does not replace per-opcode outcomes.

### I04 — Kill and export semantics

**Requires:** F02; C10 for allocation interactions. **Work:** Establish legal vertex-stage kill behavior separately for vector 24–27 and scalar 35–39. Extend memory-export support only for verified descriptors and masks. Resolve pixel memory-export rejection ordering relative to kill and buffering, without allowing killed/helper invocations to commit output.

**Acceptance:** Each kill comparison, zero masks, both stages, prior and same-slot exports, ordinary depth/color discard, memory descriptor boundaries and paired 32/33 writes. Preserve existing bin export replay. If vertex kill is not proven legal, retain and document the rejection rather than invent primitive-discard behavior.

### I05 — Numerical and low-precision qualification

**Requires:** F01, F02. **Work:** Compare each arithmetic family against same-chip observations: MAX/MIN and MAX4 ties/NaNs, dot/MULADD rounding, DST, reciprocal/log/rsqrt CLAMP and FF variants, MUL_PREV2 guards, SIN/COS and FP16 precision mode. Change only demonstrated mismatches. Keep per-opcode numerical results separate from dispatch coverage.

**Acceptance:** Ordinary values, signed zero, subnormals, infinities, NaNs, overflow and mode-specific rounding; specify exact-match or measured error criteria for each operation. Unmeasured hardware approximation remains labeled unmeasured. Full bit-exactness is not inferred from host math functions or IEEE mnemonic suffixes.

## Z01 — Final integration and completion audit

**Requires:** Results from all stages above; unresolved evidence stages remain visibly open rather than silently counted complete.

Replay the affected captured vertex/fragment shaders and representative rendering paths after focused tests pass. Exercise CF plus relative operands, explicit LOD, cube sampling, predicate nesting, kill/export and derivatives in combinations that matter to real programs. Confirm save-state/restart behavior where newly added state outlives an invocation; keep invocation-local state out of persistent device state unless required.

Update the opcode comparison with separate columns for decoded, executed, mode restrictions, evidence and regression coverage. Account for all 105 non-reserved identities, the two formerly ignored CF instructions, reserved gaps and compiler sentinels. Do not claim conformance from opcode count alone.

Completion requires every confirmed defect fixed; every missing opcode implemented and exercised with its consumers; and every uncertain semantic/mode issue either resolved with evidence or explicitly remaining open with a concrete next probe. An open hardware-evidence item means the full implementation plan is not yet complete, even if the currently supportable subset ships.

## First delivery

Implement **F01, A01 and A02** first: they address a demonstrated valid-instruction rejection without depending on uncertain hardware behavior. Then execute F02–F04 and proceed through the independent paths. No calendar estimates are assigned until the fixture setup and availability of same-chip compiler/hardware evidence are known.

## Branch delivery status

See the [stage branch ledger](A2xx-stage-branches) for the 42 implementation branches and final audit reference, implemented opcode paths, integration validation and remaining mode restrictions. Tests remain uncommitted. Mesa executable behavior is sufficient implementation evidence; explicitly labeled related-hardware models cover details it does not specify. Hardware precision and unsupported resource modes remain separate qualifications, not a reason to leave supported opcode paths empty.
