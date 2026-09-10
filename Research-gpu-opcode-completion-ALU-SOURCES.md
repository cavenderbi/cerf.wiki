> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_opcode_completion/ALU_SOURCES.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# ALU completion source audit (2026-09-07)

## Evidence hierarchy and source locations

1. Same-chip opcode identities: NXP linux-imx a1638da9 `drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h`: scalar823-874, vector914-947. https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h . This establishes opcode assignments, **not detailed arithmetic semantics**.
2. A2xx compiler encoding: Mesa e97ad748 `src/freedreno/ir2/instr-a2xx.h` lines17-104; `src/gallium/drivers/freedreno/a2xx/ir2_assemble.c` lines37-80 and280-306. https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/ir2_assemble.c . Scalar source3 W confirmed by comments; two-source operations compiler replicates ABAB and says ZW. These generated operands cannot distinguish hardware W/X from W/Z selection because X=Z. CERF currently uses W/Z; do not silently replace from Xenos evidence alone.
3. A2xx predicate compiler: same commit/path `ir2_nir.c` lines962-1028 (`emit_if`): nested predicates use PRED_SETNE_PUSHv, inversion uses PRED_SET_INVs, pop uses PRED_SET_POPs. Scalar SIN/COS are direct NIR mappings lines327-328, supporting radians. https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/ir2_nir.c
4. A2xx side-effect liveness: cached `mesa_ir2_ra.c`30-51 preserves scalar PRED_SETEs..KILLONEs and vector PRED_SETE_PUSHv..KILLNEv independently of destination liveness. https://chromium.googlesource.com/chromiumos/third_party/mesa/+/refs/heads/stabilize-13982.70.B-chromeos-amd/src/gallium/drivers/freedreno/a2xx/ir2_ra.c
5. **Related architecture, not same-chip proof**: Xenia `src/xenia/gpu/ucode.h`, cached `references/gpu_research_20260905/xenia_ucode.h`: scalar1006-1345, vector1359-1713. https://github.com/xenia-project/xenia/blob/master/src/xenia/gpu/ucode.h . Detailed formulas below come from these source comments unless A2xx corroboration noted. Floating-point approximation, NaN handling, denormal behavior, and simultaneous address/predicate writes require care rather than claims of physical precision.

## Scalar missing behavior

Here a=swizzled source3.W, b=current CERF source3.Z; ps=previous scalar, M=FLT_MAX. Results replicate to enabled destination lanes; predicate/kill/address effects must execute even zero write mask. Xenia also specifies **every scalar opcode except RETAIN_PREV updates ps even zero scalar mask**, currently absent in CERF. This is related-chip evidence and can reveal missing constant reads in previously ignored slots; source arity matters (CLR and RETAIN need no source).

| Decimal opcode | Name | Mathematical behavior / boundary |
|---|---|---|
|4|MUL_PREV2s|Return -M when ps==-M or ps nonfinite or b nonfinite or b<=0; otherwise a*ps.|
|7,8,9,10|SETE/GT/GTE/NEs|Compare a to zero, return boolean1/0 (not comparison against b).|
|15|LOG_CLAMP|log2(a), replace negative infinity with -M; negative a remains NaN.|
|18|RECIP_FF|1/a, replace infinities with corresponding signed zero.|
|20|RECIPSQ_CLAMP|1/sqrt(a), replace infinities with corresponding signed M. Negative a NaN is not clamped to0.|
|21|RECIPSQ_FF|1/sqrt(a), replace infinities with corresponding signed zero.|
|23|MOVAs/MAXAs|a0=clamp(floor(a+.5),-256,255); scalar=max(a,b). Address nonfinite conversion must avoid C++ UB.|
|24|MOVA_FLOORs|a0=clamp(floor(a),-256,255); scalar=max(a,b).|
|28,29,30|PRED_SETNE/GT/GTEs|p0=compare(a,0); scalar=p0?0:1. Existing27 handles equal.|
|31|PRED_SET_INVs|p0=(a==1); scalar=0 if a==1,1 if a==0,else a.|
|32|PRED_SET_POPs|t=a-1; p0=t<=0; scalar=p0?0:t. NaN must not turn predicate true.|
|33|PRED_SET_CLRs|p0=false; scalar=M; no source.|
|34|PRED_SET_RESTOREs|p0=(a==0); scalar=a (zero canonicalization unspecified).|
|35,36,37,38|KILLE/GT/GTE/NEs|Kill on compare(a,0), scalar1 on kill else0.|
|39|KILLONEs|Kill a==1, scalar1 on kill else0.|
|42..47|MUL/ADD/SUB_CONST_0/1|Special two-register source decode, not ordinary source3.W/Z. Opcode low bit contributes register index; must verify decoder rather than perform arithmetic on ordinary operands.|
|48,49|SIN/COS|Radians; std::sin/cos acceptable mathematical implementation, not exact hardware approximation guarantee.|
|41,51..63|Reserved/unassigned|No implementation should invent semantics. SCALAR_NONE63 is compiler sentinel, not automatically hardware NOP.|

## Vector missing behavior

Let A,B be swizzled sources1/2. Output scalar replication means all four lanes receive same value before destination mask.

| Decimal opcode | Name | Semantics and confidence |
|---|---|---|
|18|CUBE|Output T,S,2*major-axis,face index. Expects conventional A.zzxy and B.yxzz swizzles; cannot simply read unswizzled vector input. Cubemap face tie ordering and handling malformed arbitrary source pair are not established for i.MX51. Bound implementation explicitly or defer until decoder/model inspected.|
|19|MAX4v|replicate max(A.xyzw). Finite ordinary values straightforward; Xenia comments explicitly dispute tie/NaN priority between ancestor specs.|
|20..23|PRED_SET[E/NE/GT/GTE]_PUSHv|p0=(A.w==0 && compare(B.w,0)); result=(A.x==0 && compare(B.x,0))?0:A.x+1. Not componentwise predicate output. Mesa replicates input scalars and corroborates counter nesting, but arbitrary XYZW distinction comes from Xenia.|
|24..27|KILL[E/GT/GTE/NE]v|kill if ANY lane satisfies compare(A[i],B[i]); replicate1 if killed else0. Latest halt25=KILLGTv. Kill is independent of vector output mask.|
|28|DSTv|{1,A.y*B.y,A.z,B.w}.|
|29|MOVAv/MAXAv|a0=clamp(floor(A.w+.5),-256,255), normal componentwise max(A,B). Xenia header contains apparent copy/paste A.x comparison in y/z/w pseudocode; verify actual translator before use.|
|30,31|Unassigned/sentinel|VECTOR_NONE31 compiler sentinel; do not treat nonzero-mask unknown encoding as valid operation.|

## Implementation cautions / bounded acceptance

- Decode/evaluate both ALU slots against pre-instruction registers. Updating vector dest before reading scalar source risks register aliasing. Predication checks old predicate before either slot executes. Preserve old ps for MUL_PREV/ADD_PREV.
- Killing a fragment must suppress color/depth/memory export effects, not merely stop its shader after outputs have already committed. Existing state.killed is suitable if all draw callers honor it.
- VS kill semantics and vertex kill export62/63 are distinct; do not claim fragment kill covers them.
- Zero-mask pred/kill tests and ps chain tests essential. Arithmetic-only op source arity should avoid requiring unused constants/sources.
- Address operations require a0 state and relative read/write consumption to be useful; can implement register production independently only if unsupported relative modes remain explicit rejection. Samechip address range and addition/wrap need source support.
- Special scalar CONST operations need decoder separately reviewed; arbitrary-swizzle tests should reflect known decoder evidence, not Xenos assumptions.
- All named math opcodes can have an honest mathematical model, but bitexact reciprocal/transcendental/NaN/denormal behavior remains a separate measured-precision task.

### Follow-up translator checks

Xenia actual https://raw.githubusercontent.com/xenia-project/xenia/master/src/xenia/gpu/spirv_shader_translator_alu.cc lines282-372 implements MOVAv/MAXAv as **componentwise** maximum; the header A.x typo is resolved. Lines314-316 avoid reading B when zero output mask (only A.w needed for address update).

Xenia https://raw.githubusercontent.com/xenia-project/xenia/master/src/xenia/gpu/shader_translator.cc lines1343-1383 special CONST scalar decoder: constant index from source3 register field, constant component source3 W swizzle; temporary index from scalar_const_reg_op_src_temp_reg(), component source3 X swizzle. Negate affects both. Exact index helper is cached xenia_ucode.h:1992. Still relatedarchitecture evidence, not a samechip arbitraryencoding test.

## Implemented bounded ALU extension

`codex/gpu-shader-side-effects` working tree shader.cpp now implements scalar27..39 and vector20..27 side effects independently of destination masks; arithmetic scalar4,7..10,15,18,20,21,48,49 and vector19/28. Predicate-gated instructions preserve previous state on gate mismatch. Simultaneous scalar/vector predicate writers explicitly reject because winner ordering has not been established. Vertex-stage kill instructions explicitly reject; fragment kill supported. Ordinary scalar zero-mask ps behavior remains unchanged pending qualification. MAX4 follows explicit ordered comparison sequence from Xenia header (not fmax); exact i.MX51 NaN/tie priority remains unmeasured. Existing source3 W/Z convention retained.
