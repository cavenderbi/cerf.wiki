# A2xx implementation stage branches

**Stack repair pending:** the prerequisite bundles below are not a linear PR stack. Follow the [PR stack repair plan](A2xx-PR-stack-repair-plan) before opening stage PRs.

The implementation starts at `imx51-gpu-additions` (`4526990e4759922f0cad701c404c223fcb6ad912`). See the [implementation plan](A2xx-implementation-plan), [original baseline audit](A2xx-CERF-implementation-comparison), and [opcode reference](A2xx-shader-opcode-reference).

**42 individual stage branches contain changes, with a separate combined Z01 branch.** The stage branches now contain implementations for the missing opcode paths, plus focused semantic fixes. **Opcode dispatch coverage is not full hardware conformance.** The remaining resource/mode restrictions and provisional models are listed below. F01 and F04 are qualification work with no standalone production delta; their reserved branches remain at the base. A03, C10 and C11 qualify existing behavior in source comments.

All branches are local. No tests, runners, binaries or documentation files were committed to the code branches; nothing was pushed and no PRs were opened. The original checkout remains on `sync2-ilp-signals` with its unrelated changes preserved.

## Stage branches and review bases

Diff sizes are against the intended review base, not cumulative dependency totals. The integration branch is an aggregate for validation; it should not be submitted as an additional independent PR alongside the stage stack. The largest individual implementation stage is I02 at **248 additions / 139 deletions**.

| Stage | Local branch | Review base | Tip | Diff | Delivered behavior / qualification |
|---|---|---|---|---|---|
| F01 | `codex/a2xx-f01-fixtures` | `imx51-gpu-additions` | `4526990e` | No standalone delta | Local regression fixtures complete; no code commit because tests remain uncommitted. |
| F02 | `codex/a2xx-f02-scalar-contract` | `imx51-gpu-additions` | `1fe6c00b` | 1 file changed, 13 insertions(+) | Active opcode and reserved/NONE validation implemented. Scalar W/Z, PREV, masks and predication locally qualified; arbitrary hardware PREV details remain unmeasured. |
| F03 | `codex/a2xx-f03-control-flow` | `imx51-gpu-additions` | `68d5e75f` | 1 file changed, 8 insertions(+), 3 deletions(-) | CF extent/empty-clause validation implemented; remaining semantics delivered by C stages. Mode1 and exact hardware limits remain restricted. |
| F04 | `codex/a2xx-f04-texture-contract` | `imx51-gpu-additions` | `4526990e` | No standalone delta | LOD/gradient contract implemented and tested through T01–T09/I02; no separate production delta. RegLOD2/3 remain rejected. |
| A01 | `codex/a2xx-a01-dot4` | `imx51-gpu-additions` | `a1eb57a2` | 1 file changed, 1 insertion(+), 1 deletion(-) | DOT4 omits unused source3; paired scalar source remains live. |
| A02 | `codex/a2xx-a02-dot3` | `codex/a2xx-a01-dot4` | `86472c78` | 1 file changed, 1 insertion(+), 1 deletion(-) | DOT3 omits unused source3; XYZ dot and paired scalar checked. |
| A03 | `codex/a2xx-a03-dot2add` | `codex/a2xx-i03-predicate-semantics` | `a7d2ea44` | 1 file changed, 2 insertions(+) | Existing C.x addend qualified with nonuniform/swizzled operands; Xenia model comment only. |
| A04 | `codex/a2xx-a04-movas` | `codex/a2xx-f02-scalar-contract` | `5c8226fe` | 2 files changed, 11 insertions(+), 2 deletions(-) | Rounded scalar MOVA saturates a0 to -256..255; MAX W/Z result; zero-mask side effect and I01 consumers. |
| A05 | `codex/a2xx-a05-mova-floor` | `codex/a2xx-a04-movas` | `53a3cc53` | 1 file changed, 3 insertions(+), 2 deletions(-) | Floor scalar MOVA variant with negative/boundary/nonfinite tests. |
| A06 | `codex/a2xx-a06-movav` | `codex/a2xx-a05-mova-floor` | `5a148280` | 1 file changed, 7 insertions(+), 3 deletions(-) | Vector MOVA writes a0 from A.w and MAX(A,B) output; old-address paired operands preserved by I01. |
| A07 | `codex/a2xx-a07-mul-const-0` | `codex/a2xx-f02-scalar-contract` | `749464ec` | 1 file changed, 18 insertions(+), 5 deletions(-) | MUL_CONST_0 special constant/temp decoding, W/X component selection and common negate. |
| A08 | `codex/a2xx-a08-mul-const-1` | `codex/a2xx-a07-mul-const-0` | `43d122af` | 1 file changed, 2 insertions(+), 2 deletions(-) | MUL_CONST_1 adds opcode-parity temporary index bit. |
| A09 | `codex/a2xx-a09-add-const-0` | `codex/a2xx-a08-mul-const-1` | `58d4483d` | 1 file changed, 2 insertions(+), 1 deletion(-) | ADD_CONST_0 uses shared special operand decoding. |
| A10 | `codex/a2xx-a10-add-const-1` | `codex/a2xx-a09-add-const-0` | `ad6ced06` | 1 file changed, 2 insertions(+), 2 deletions(-) | ADD_CONST_1 parity variant. |
| A11 | `codex/a2xx-a11-sub-const-0` | `codex/a2xx-a10-add-const-1` | `e90f192e` | 1 file changed, 2 insertions(+), 1 deletion(-) | SUB_CONST_0 computes constant minus temporary. |
| A12 | `codex/a2xx-a12-sub-const-1` | `codex/a2xx-a11-sub-const-0` | `7b1e129c` | 1 file changed, 2 insertions(+), 2 deletions(-) | SUB_CONST_1 parity variant. |
| A13 | `codex/a2xx-a13-cube` | `codex/a2xx-f02-scalar-contract` | `61c9e046` | 1 file changed, 18 insertions(+), 1 deletion(-) | CUBE T/S/2major/face for Mesa ZZXY/YXZZ inputs; finite nonzero coherent operands required; T03 consumer. |
| C01 | `codex/a2xx-c01-cond-exec-end` | `codex/a2xx-c03-cond-jmp` | `9d8c4f52` | 1 file changed, 2 insertions(+), 1 deletion(-) | Boolean conditional END uses clause-entry eligibility. |
| C02 | `codex/a2xx-c02-cond-pred-exec-end` | `codex/a2xx-c01-cond-exec-end` | `39b48652` | 1 file changed, 1 insertion(+), 1 deletion(-) | Predicate conditional END uses entry predicate even when body changes predicate. |
| C03 | `codex/a2xx-c03-cond-jmp` | `codex/a2xx-f03-control-flow` | `a1e95f13` | 1 file changed, 10 insertions(+), 1 deletion(-) | Taken-target checks with supported absolute mode and conservative direction checks. |
| C04 | `codex/a2xx-c04-loop-start` | `codex/a2xx-c07-return` | `39acd0ce` | 2 files changed, 20 insertions(+) | Loop entry, zero-count skip, count/start/step fields and nested saved iterator. |
| C05 | `codex/a2xx-c05-loop-end` | `codex/a2xx-c04-loop-start` | `9a9c36ec` | 1 file changed, 13 insertions(+), 1 deletion(-) | Loop progression/restoration and indexed I01 consumers; reserved loop flags rejected. |
| C06 | `codex/a2xx-c06-cond-call` | `codex/a2xx-c09-pred-clean-end` | `4f445bc1` | 1 file changed, 8 insertions(+), 2 deletions(-) | Conditional/forced call with return stack and emulator safety budget. |
| C07 | `codex/a2xx-c07-return` | `codex/a2xx-c06-cond-call` | `1cf72912` | 1 file changed, 8 insertions(+) | Return pops saved PC; empty stack falls through under adopted Xenia model. |
| C08 | `codex/a2xx-c08-pred-clean` | `codex/a2xx-c02-cond-pred-exec-end` | `b95063cd` | 1 file changed, 3 insertions(+), 1 deletion(-) | Boolean-conditioned CLEAN executes synchronously without clearing predicate. |
| C09 | `codex/a2xx-c09-pred-clean-end` | `codex/a2xx-c08-pred-clean` | `3a4486cd` | 1 file changed, 1 insertion(+), 2 deletions(-) | CLEAN END applies conditional entry/termination model. |
| C10 | `codex/a2xx-c10-alloc` | `codex/a2xx-c05-loop-end` | `43a8d326` | 1 file changed, 7 insertions(+), 1 deletion(-) | ALLOC explicitly justified as no additional storage in sequential interpreter. |
| C11 | `codex/a2xx-c11-fetch-done` | `codex/a2xx-c10-alloc` | `ad059da3` | 1 file changed, 6 insertions(+), 1 deletion(-) | Fetch-done explicitly justified as synchronous scheduling no-op. |
| T01 | `codex/a2xx-t01-set-lod` | `codex/a2xx-t10-texture-modes` | `5f71c1af` | 2 files changed, 9 insertions(+) | Invocation-local scalar LOD setter with predicate and component selection. |
| T02 | `codex/a2xx-t02-sample-lod` | `codex/a2xx-t01-set-lod` | `be1069d6` | 3 files changed, 22 insertions(+), 12 deletions(-) | RegLOD1 explicit override or additive computed bias; modes2/3 rejected. |
| T03 | `codex/a2xx-t03-sample-cube` | `codex/a2xx-t02-sample-lod` | `1aed0518` | 1 file changed, 18 insertions(+), 1 deletion(-) | Linear six-face base-only cube sampling; tiled/mipped cubes remain rejected. |
| T04 | `codex/a2xx-t04-gradients-h` | `codex/a2xx-t03-sample-cube` | `b294c379` | 3 files changed, 15 insertions(+), 3 deletions(-) | Horizontal XYZ explicit gradients and sample consumer; zero defaults. |
| T05 | `codex/a2xx-t05-gradients-v` | `codex/a2xx-t04-gradients-h` | `39b68d33` | 1 file changed, 3 insertions(+), 2 deletions(-) | Independent vertical XYZ explicit gradients and consumer. |
| T06 | `codex/a2xx-t06-get-gradients` | `codex/a2xx-t05-gradients-v` | `c51cc83b` | 1 file changed, 12 insertions(+), 1 deletion(-) | Gradient query returns dx.x,dy.x,dx.y,dy.y from I02 quad values. |
| T07 | `codex/a2xx-t07-get-lod` | `codex/a2xx-t06-get-gradients` | `fb6a518a` | 2 files changed, 23 insertions(+), 10 deletions(-) | Shared implicit computed LOD query; unbiased/unclamped X, YZW zero. |
| T08 | `codex/a2xx-t08-get-weights` | `codex/a2xx-t07-get-lod` | `d470061f` | 2 files changed, 13 insertions(+), 5 deletions(-) | Spatial lower-mip weights XY, Z zero, mip fraction W; queries avoid texture RAM. |
| T09 | `codex/a2xx-t09-border-frac` | `codex/a2xx-t08-get-weights` | `aeededdd` | 2 files changed, 6 insertions(+), 2 deletions(-) | Border contribution query returns zero for supported repeat/mirror/edge wraps. Actual border modes remain unsupported. |
| T10 | `codex/a2xx-t10-texture-modes` | `imx51-gpu-additions` | `1bb3e2a4` | 1 file changed, 5 insertions(+), 2 deletions(-) | Point mip/spatial modes added on existing layouts. Independent min/mag, offsets/bias and broader resource formats remain unsupported. |
| T11 | `codex/a2xx-t11-vertex-fetch` | `imx51-gpu-additions` | `21cc0617` | 1 file changed, 43 insertions(+), 11 deletions(-) | Integer/binary16 vertex formats, signed/normalized and exponent conversion; relative operands added by I01. Packed/alternate fraction modes remain open. |
| I01 | `codex/a2xx-i01-relative-addressing` | `codex/a2xx-i01-prerequisites` | `db0ca9f1` | 1 file changed, 33 insertions(+), 14 deletions(-) | Bounded a0/loop constants, loop-relative temps/dest/FETCH, full-byte constants and old-address snapshots; no speculative wrapping. |
| I02 | `codex/a2xx-i02-derivatives` | `codex/a2xx-i02-base` | `67286590` | 4 files changed, 248 insertions(+), 139 deletions(-) | Quad execution evaluates nonlinear ALU before derivatives; helpers suppress exports; divergent fetch gradients unavailable. Z01 handles I01 cross-lane indices. |
| I03 | `codex/a2xx-i03-predicate-semantics` | `codex/a2xx-predicate-prerequisites` | `ddba79bb` | 1 file changed, 2 insertions(+), 2 deletions(-) | Paired vector then scalar predicate writes with scalar priority; nested/nonuniform/zero-mask fixtures. |
| I04 | `codex/a2xx-i04-kill-exports` | `imx51-gpu-additions` | `49ed2523` | 1 file changed, 7 insertions(+), 1 deletion(-) | Killed invocations clear buffered exports; I02 helpers suppress subsequent outputs. Vertex kill and broader memory descriptors remain restricted. |
| I05 | `codex/a2xx-i05-numerical-semantics` | `codex/a2xx-a03-dot2add` | `a1943d87` | 1 file changed, 15 insertions(+), 8 deletions(-) | Shared legacy multiply: zero/subnormal input produces +0 across multiply/MAD/dot/DST/CONST; FP16/rounding/transcendental precision remain unqualified. |
| Z01 | `codex/a2xx-z01-integration-audit` | `imx51-gpu-additions` | `e6242159` | 6 files changed, 534 insertions(+), 131 deletions(-) | Combined implementation, cross-stage relative quad correction, regression and production syntax audit. |

The prerequisite branches are fixed local snapshots, not additional deliverables: I01 prerequisites `da5dd392` combines MOVA, CONST and loop stages; I02 base `5c5915c9` combines the previously implemented shader paths; predicate prerequisites `dff1b452` includes quad execution and gradient queries. Later stages may require cherry-pick conflict resolution when combined: the aggregate preserves all stage changes and records the relative-address/quad correction in `f0e2c631`.

## Combined behavior and limits

| Family | Non-reserved identities | Current dispatch | Remaining boundary |
|---|---:|---|---|
| Vector ALU | 30 | All 30 execute supported forms | CUBE requires Mesa's coherent ZZXY/YXZZ inputs and finite nonzero directions; vertex kill remains rejected. |
| Scalar ALU | 50 | All 50 execute supported forms | Host transcendental precision and FP16 modes remain unqualified; ordinary zero-mask PREV behavior retains the documented existing model. |
| Control flow | 16 | 14 execution paths, including NOP; 2 justified scheduling/storage no-ops | Absolute jump mode and direction checks; reserved loop flags rejected; call/loop depth64 and instruction4096 are emulator budgets. |
| FETCH | 9 | All 9 dispatch to bounded implementations | Border query currently covers only non-border wraps; several sampler resource/control modes remain unsupported. |

This accounts for all **105** named non-reserved identities. Reserved vector30, scalar41/51–62 and compiler NONE sentinels remain rejected when active; predicated-off instructions retain side-effect-free skipping.

Mesa lowering/assembler behavior is used directly where it supplies an executable contract. Related Xenia models fill gaps that Mesa only names: MOVA conversion, CONST operand decode, CUBE ties, conditional END/CLEAN/call/return, predicate priority, LOD/gradient/query details. These are explicit emulator models, not new i.MX51 measurements. Principal sources are [Mesa IR2 NIR lowering](https://gitlab.freedesktop.org/mesa/mesa/-/blob/0126f4388a5e60e6e733ea937b2f9254980bfa9c/src/gallium/drivers/freedreno/a2xx/ir2_nir.c), [Xenia ucode definitions](https://github.com/xenia-project/xenia/blob/master/src/xenia/gpu/ucode.h), and [Xenia ALU translation](https://github.com/xenia-project/xenia/blob/master/src/xenia/gpu/dxbc_shader_translator_alu.cc).

Invocation-local address, loop, LOD and explicit-gradient state resets at entry. Quad execution computes finite differences of actual post-ALU neighbor values, including distinct loop-relative source indices. Helpers execute register operations but cannot commit exports. Nonuniform FETCH sites leave implicit gradients unavailable; explicit LOD remains usable. This implements finite differences, not symbolic derivative propagation.

The sampler still rejects tiled/mipped cube faces, actual border clamp/color modes, independent min/mag filters, unsupported formats/dimensions, instruction offsets and descriptor LOD bias, register-LOD modes2/3, and extended query controls. Vertex packed formats/alternate signed-fraction conversion remain restricted. Relative indices are checked against supported banks instead of speculatively wrapped. Expanded memory-export descriptors, legal vertex kill, physical-device precision/timing and arbitrary malformed CUBE operands remain outside the delivered subset.

## Validation

All harnesses are local and uncommitted. They compile real production sources using MSVC14.44 C++20 `/W4 /WX`; fatal process termination is replaced only in the harness. Counts overlap and must not be added as unique tests.

| Local harness directory | Result |
|---|---|
| `D:/Repositories/cerf/tmp/a2xx-final-quad-tests` | 2,558 shader scenarios plus live raster color/depth checks, nonlinear ALU derivatives and killed helpers. |
| `D:/Repositories/cerf/tmp/a2xx-final-cf-tests` | 303 CF fixtures through Run and again through RunQuad; mixed finished/killed helper check. |
| `D:/Repositories/cerf/tmp/a2xx-alu-worktree/tmp/integration-checks` | Relative24, CONST2,304, MOVA211, baseline2,550 plus raster before paired-predicate acceptance; final baseline2,549 below, and12 relative-quad cases. |
| `D:/Repositories/cerf/tmp/a2xx-fetch-worktree/tmp/integration-check` | Ten suites: vertex24, setter8, cube579, gradient query194, weights72, border43; progressively expanded mip/LOD/gradient suite1,492,274. |
| `D:/Repositories/cerf/tmp/a2xx-final-predicate-tests` | 2,718 paired/nested predicate, nonuniform DOT2ADD and legacy multiply fixtures; final baseline2,549 plus raster. |

Run the corresponding `run.cmd`, `*_run.cmd`, or `syntax.cmd` in its directory. Four production translation units (shader, execution, texture, raster) also pass separate `/Zs` syntax compilation. The project includes source files by wildcard, so the new execution translation unit is automatically included.

Final integration tip: `e6242159`. The aggregate changes only six production files (+534/-131); its individual stages remain below500 changed lines. All touched production files remain below the repository's500-line file limit.

No full application link/build, live-device capture or captured-scene replay was performed. Software tests establish regression behavior under the cited models, not hardware conformance or full completion of every mode in the original plan.
