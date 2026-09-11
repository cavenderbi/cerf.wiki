# A2xx implementation stage branches

The local stage branches form one linear stack rooted at `imx51-gpu-additions` (`4526990e4759922f0cad701c404c223fcb6ad912`). **Each of the 42 stage PRs has one base: the immediately preceding stage branch.** The first targets `imx51-gpu-additions`. There are no merge commits above that root and no prerequisite bundle branches.

Final tip: `af087ca7`. Its full Git tree is **identical** to the previously validated integration `e6242159` (tree `6b8827a1c7ae054da28cd31edf19e68f50db48c7`). The [stack repair plan](A2xx-PR-stack-repair-plan) is complete. The [implementation plan](A2xx-implementation-plan) and [original baseline comparison](A2xx-CERF-implementation-comparison) distinguish opcode implementation from remaining hardware/mode qualifications.

Code branches remain local; no PRs were opened. No tests or documentation were committed in the code repository. The wiki is published separately. The original checkout remains on `sync2-ilp-signals` with its unrelated changes preserved.

## PR order and single review bases

Each row is exactly one commit relative to its listed base. The largest diff is I02 at **248 additions / 139 deletions** (387 changed lines). MOVAv's correction is folded into A06. Relative addressing and the per-lane derivative correction are combined in I01.

| Order | Stage | Branch | PR base | Tip | Diff | Delivered behavior / qualification |
|---:|---|---|---|---|---|---|
| 1 | A01 | `codex/a2xx-a01-dot4` | `imx51-gpu-additions` | `5c35f624` | 1 file changed, 1 insertion(+), 1 deletion(-) | DOT4 omits unused source3; paired scalar source remains live. |
| 2 | A02 | `codex/a2xx-a02-dot3` | `codex/a2xx-a01-dot4` | `55383ad0` | 1 file changed, 1 insertion(+), 1 deletion(-) | DOT3 omits unused source3; XYZ dot and paired scalar checked. |
| 3 | F02 | `codex/a2xx-f02-scalar-contract` | `codex/a2xx-a02-dot3` | `0ba328d5` | 1 file changed, 13 insertions(+) | Active opcode and reserved/NONE validation implemented. Scalar W/Z, PREV, masks and predication locally qualified; arbitrary hardware PREV details remain unmeasured. |
| 4 | F03 | `codex/a2xx-f03-control-flow` | `codex/a2xx-f02-scalar-contract` | `6071c8e5` | 1 file changed, 8 insertions(+), 3 deletions(-) | CF extent/empty-clause validation implemented; remaining semantics delivered by C stages. Mode1 and exact hardware limits remain restricted. |
| 5 | C03 | `codex/a2xx-c03-cond-jmp` | `codex/a2xx-f03-control-flow` | `52b36b65` | 1 file changed, 10 insertions(+), 1 deletion(-) | Taken-target checks with supported absolute mode and conservative direction checks. |
| 6 | T11 | `codex/a2xx-t11-vertex-fetch` | `codex/a2xx-c03-cond-jmp` | `f4999d0c` | 1 file changed, 43 insertions(+), 11 deletions(-) | Integer/binary16 vertex formats, signed/normalized and exponent conversion; relative operands added by I01. Packed/alternate fraction modes remain open. |
| 7 | T10 | `codex/a2xx-t10-texture-modes` | `codex/a2xx-t11-vertex-fetch` | `7b3fecd4` | 1 file changed, 5 insertions(+), 2 deletions(-) | Point mip/spatial modes added on existing layouts. Independent min/mag, offsets/bias and broader resource formats remain unsupported. |
| 8 | A13 | `codex/a2xx-a13-cube` | `codex/a2xx-t10-texture-modes` | `bc8faa37` | 1 file changed, 18 insertions(+), 1 deletion(-) | CUBE T/S/2major/face for Mesa ZZXY/YXZZ inputs; finite nonzero coherent operands required; T03 consumer. |
| 9 | T01 | `codex/a2xx-t01-set-lod` | `codex/a2xx-a13-cube` | `d1fb6996` | 2 files changed, 9 insertions(+) | Invocation-local scalar LOD setter with predicate and component selection. |
| 10 | T02 | `codex/a2xx-t02-sample-lod` | `codex/a2xx-t01-set-lod` | `bfbeb9fc` | 3 files changed, 22 insertions(+), 12 deletions(-) | RegLOD1 explicit override or additive computed bias; modes2/3 rejected. |
| 11 | C01 | `codex/a2xx-c01-cond-exec-end` | `codex/a2xx-t02-sample-lod` | `8a148bf1` | 1 file changed, 2 insertions(+), 1 deletion(-) | Boolean conditional END uses clause-entry eligibility. |
| 12 | C02 | `codex/a2xx-c02-cond-pred-exec-end` | `codex/a2xx-c01-cond-exec-end` | `d670ae6d` | 1 file changed, 1 insertion(+), 1 deletion(-) | Predicate conditional END uses entry predicate even when body changes predicate. |
| 13 | C08 | `codex/a2xx-c08-pred-clean` | `codex/a2xx-c02-cond-pred-exec-end` | `6a62fb65` | 1 file changed, 3 insertions(+), 1 deletion(-) | Boolean-conditioned CLEAN executes synchronously without clearing predicate. |
| 14 | C09 | `codex/a2xx-c09-pred-clean-end` | `codex/a2xx-c08-pred-clean` | `7bf090ba` | 1 file changed, 1 insertion(+), 2 deletions(-) | CLEAN END applies conditional entry/termination model. |
| 15 | C06 | `codex/a2xx-c06-cond-call` | `codex/a2xx-c09-pred-clean-end` | `1ccf138b` | 1 file changed, 8 insertions(+), 2 deletions(-) | Conditional/forced call with return stack and emulator safety budget. |
| 16 | C07 | `codex/a2xx-c07-return` | `codex/a2xx-c06-cond-call` | `d6f87c37` | 1 file changed, 8 insertions(+) | Return pops saved PC; empty stack falls through under adopted Xenia model. |
| 17 | I04 | `codex/a2xx-i04-kill-exports` | `codex/a2xx-c07-return` | `31322fa8` | 1 file changed, 7 insertions(+), 1 deletion(-) | Killed invocations clear buffered exports; I02 helpers suppress subsequent outputs. Vertex kill and broader memory descriptors remain restricted. |
| 18 | A07 | `codex/a2xx-a07-mul-const-0` | `codex/a2xx-i04-kill-exports` | `44b420af` | 1 file changed, 18 insertions(+), 5 deletions(-) | MUL_CONST_0 special constant/temp decoding, W/X component selection and common negate. |
| 19 | A08 | `codex/a2xx-a08-mul-const-1` | `codex/a2xx-a07-mul-const-0` | `ae2a33a9` | 1 file changed, 2 insertions(+), 2 deletions(-) | MUL_CONST_1 adds opcode-parity temporary index bit. |
| 20 | A09 | `codex/a2xx-a09-add-const-0` | `codex/a2xx-a08-mul-const-1` | `99c5acc5` | 1 file changed, 2 insertions(+), 1 deletion(-) | ADD_CONST_0 uses shared special operand decoding. |
| 21 | A10 | `codex/a2xx-a10-add-const-1` | `codex/a2xx-a09-add-const-0` | `785e3cd4` | 1 file changed, 2 insertions(+), 2 deletions(-) | ADD_CONST_1 parity variant. |
| 22 | A11 | `codex/a2xx-a11-sub-const-0` | `codex/a2xx-a10-add-const-1` | `85724daf` | 1 file changed, 2 insertions(+), 1 deletion(-) | SUB_CONST_0 computes constant minus temporary. |
| 23 | A12 | `codex/a2xx-a12-sub-const-1` | `codex/a2xx-a11-sub-const-0` | `371cdea6` | 1 file changed, 2 insertions(+), 2 deletions(-) | SUB_CONST_1 parity variant. |
| 24 | C04 | `codex/a2xx-c04-loop-start` | `codex/a2xx-a12-sub-const-1` | `4721f9fd` | 2 files changed, 20 insertions(+) | Loop entry, zero-count skip, count/start/step fields and nested saved iterator. |
| 25 | C05 | `codex/a2xx-c05-loop-end` | `codex/a2xx-c04-loop-start` | `e1900c74` | 1 file changed, 13 insertions(+), 1 deletion(-) | Loop progression/restoration and indexed I01 consumers; reserved loop flags rejected. |
| 26 | T03 | `codex/a2xx-t03-sample-cube` | `codex/a2xx-c05-loop-end` | `5c5915c9` | 1 file changed, 18 insertions(+), 1 deletion(-) | Linear six-face base-only cube sampling; tiled/mipped cubes remain rejected. |
| 27 | I02 | `codex/a2xx-i02-derivatives` | `codex/a2xx-t03-sample-cube` | `ef993c7a` | 4 files changed, 248 insertions(+), 139 deletions(-) | Quad execution supplies post-ALU finite differences; helpers suppress exports. Relative-operand integration follows in I01. |
| 28 | C10 | `codex/a2xx-c10-alloc` | `codex/a2xx-i02-derivatives` | `7582864f` | 1 file changed, 6 insertions(+), 1 deletion(-) | ALLOC explicitly justified as no additional storage in sequential interpreter. |
| 29 | C11 | `codex/a2xx-c11-fetch-done` | `codex/a2xx-c10-alloc` | `a19f677e` | 1 file changed, 6 insertions(+), 1 deletion(-) | Fetch-done explicitly justified as synchronous scheduling no-op. |
| 30 | T04 | `codex/a2xx-t04-gradients-h` | `codex/a2xx-c11-fetch-done` | `1b1cf394` | 4 files changed, 15 insertions(+), 3 deletions(-) | Horizontal XYZ explicit gradients and sample consumer; zero defaults. |
| 31 | T05 | `codex/a2xx-t05-gradients-v` | `codex/a2xx-t04-gradients-h` | `91611275` | 1 file changed, 3 insertions(+), 2 deletions(-) | Independent vertical XYZ explicit gradients and consumer. |
| 32 | T06 | `codex/a2xx-t06-get-gradients` | `codex/a2xx-t05-gradients-v` | `dff1b452` | 1 file changed, 12 insertions(+), 1 deletion(-) | Gradient query returns dx.x,dy.x,dx.y,dy.y from I02 quad values. |
| 33 | A04 | `codex/a2xx-a04-movas` | `codex/a2xx-t06-get-gradients` | `cdc3ae21` | 3 files changed, 11 insertions(+), 2 deletions(-) | Rounded scalar MOVA saturates a0 to -256..255; MAX W/Z result; zero-mask side effect and I01 consumers. |
| 34 | A05 | `codex/a2xx-a05-mova-floor` | `codex/a2xx-a04-movas` | `2474a732` | 1 file changed, 2 insertions(+), 3 deletions(-) | Floor scalar MOVA variant with negative/boundary/nonfinite tests. |
| 35 | A06 | `codex/a2xx-a06-movav` | `codex/a2xx-a05-mova-floor` | `fea5e759` | 1 file changed, 7 insertions(+), 3 deletions(-) | Vector MOVA writes a0 from A.w and MAX(A,B) output; old-address paired operands preserved by I01. |
| 36 | I01 | `codex/a2xx-i01-relative-addressing` | `codex/a2xx-a06-movav` | `0af2ff2c` | 2 files changed, 64 insertions(+), 34 deletions(-) | Bounded a0/loop operands and relative FETCH, including per-lane quad source resolution and predicated-off invalid-index handling. |
| 37 | T07 | `codex/a2xx-t07-get-lod` | `codex/a2xx-i01-relative-addressing` | `2398ad2b` | 2 files changed, 23 insertions(+), 10 deletions(-) | Shared implicit computed LOD query; unbiased/unclamped X, YZW zero. |
| 38 | T08 | `codex/a2xx-t08-get-weights` | `codex/a2xx-t07-get-lod` | `e389a7e6` | 2 files changed, 13 insertions(+), 5 deletions(-) | Spatial lower-mip weights XY, Z zero, mip fraction W; queries avoid texture RAM. |
| 39 | T09 | `codex/a2xx-t09-border-frac` | `codex/a2xx-t08-get-weights` | `ccb8db07` | 2 files changed, 6 insertions(+), 2 deletions(-) | Border contribution query returns zero for supported repeat/mirror/edge wraps. Actual border modes remain unsupported. |
| 40 | I03 | `codex/a2xx-i03-predicate-semantics` | `codex/a2xx-t09-border-frac` | `5cd3e053` | 1 file changed, 2 insertions(+), 2 deletions(-) | Paired vector then scalar predicate writes with scalar priority; nested/nonuniform/zero-mask fixtures. |
| 41 | A03 | `codex/a2xx-a03-dot2add` | `codex/a2xx-i03-predicate-semantics` | `3508d10e` | 1 file changed, 2 insertions(+) | Existing C.x addend qualified with nonuniform/swizzled operands; Xenia model comment only. |
| 42 | I05 | `codex/a2xx-i05-numerical-semantics` | `codex/a2xx-a03-dot2add` | `af087ca7` | 1 file changed, 15 insertions(+), 8 deletions(-) | Shared legacy multiply: zero/subnormal input produces +0 across multiply/MAD/dot/DST/CONST; FP16/rounding/transcendental precision remain unqualified. |

F01 and F04 are qualification records only. Their empty placeholder branches have been removed; neither needs a branch or PR. Their validation and implementation work is represented by the stage tests and texture stages. Z01 (`codex/a2xx-z01-integration-audit`) points at the same final tip as I05 and is an audit reference, **not another aggregate PR**.

Old stage and prerequisite tips are retained under `refs/codex-backups/a2xx-before-linear/codex/a2xx-*` for recovery. The old prerequisite branches have been removed from the active branch namespace. The temporary stage and validation worktrees were removed after verification. Stage branches and backup refs are retained. Ignored harness files from the old ALU and FETCH worktrees were preserved under `D:/Repositories/cerf/tmp/a2xx-preserved-harnesses/alu` and `/fetch`.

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

## Validation after stack repair

All **21 validation commands passed** against `D:/Repositories/cerf/tmp/a2xx-stack-worktree`. Harness copies and runners are uncommitted at `D:/Repositories/cerf/tmp/a2xx-linear-validation`. The source worktree was subsequently removed during cleanup. To rerun these existing scripts, recreate that exact checkout from the repository root with `git worktree add --detach tmp/a2xx-stack-worktree codex/a2xx-i05-numerical-semantics`.

| Directory below validation root | Commands / results |
|---|---|
| `quad` | `run.cmd`: 2,558 shader scenarios plus raster color/depth and helper checks. |
| `cf` | `run.cmd`, `quad.cmd`, `killreview.cmd`: 303 CF fixtures through each path, including mixed finished/killed helpers. |
| `predicate` | `run.cmd`: 2,718 predicate/DOT2ADD/multiply cases; `baseline.cmd`: 2,549 shader/raster cases. |
| `alu` | `const_run.cmd`: 2,304; `mova_run.cmd`: 211; `relative_run.cmd`: 24; `quad_relative_run.cmd`: 12; `syntax.cmd`: four production translation units. |
| Ten `*-check` directories | Each `run.cmd`: vertex24, setter8, cube579, gradient query194, weights72, border43; progressively expanded mip/LOD/gradient suites through 1,492,274 checks. |

Suites use MSVC14.44 C++20 `/W4 /WX`; production syntax uses `/Zs`. Counts overlap and are not additive. No tests were added to commits.

Structural verification checked all 42 immediate-parent relationships, each stage's production-only diff and under-500 changed-line size, zero merge commits, and exact final Git-tree equality. The final aggregate still changes only six production files (+534/-131); all touched production files satisfy the repository's 500-line file limit.

No full application link/build, live-device capture or captured-scene replay was performed. The repair changes branch organization only; existing sampler restrictions and hardware-precision qualifications still apply.
