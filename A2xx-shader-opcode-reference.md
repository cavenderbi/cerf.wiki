# A2xx shader opcode reference

This reference inventories every shader opcode named by the inspected Mesa A2xx headers, explains the instruction encoding and compiler use, and marks where execution semantics remain unresolved. It covers shader microcode, not PM4 command-processor packets, register IDs, or texture surface-format enums. It is not a claim that CERF implements every listed operation.

Source snapshot: `D:\Repositories\mesa`, commit `0126f4388a5e60e6e733ea937b2f9254980bfa9c`, remote `https://github.com/Kenji-NX/mesa.git`; source working tree clean when inspected on 2026-09-10. Documentation belongs to the separate CERF wiki repository.

## Sources and evidence levels

The following links pin the inspected Mesa revision:

- **[H] [instr-a2xx.h](https://github.com/Kenji-NX/mesa/blob/0126f4388a5e60e6e733ea937b2f9254980bfa9c/src/freedreno/ir2/instr-a2xx.h)**: authoritative inventory for this reference; numeric opcode assignments and packed instruction fields.
- **[A] [ir2_assemble.c](https://github.com/Kenji-NX/mesa/blob/0126f4388a5e60e6e733ea937b2f9254980bfa9c/src/gallium/drivers/freedreno/a2xx/ir2_assemble.c)**: actual bytecode emission, operand packing, CF construction, synchronization and export allocation.
- **[N] [ir2_nir.c](https://github.com/Kenji-NX/mesa/blob/0126f4388a5e60e6e733ea937b2f9254980bfa9c/src/gallium/drivers/freedreno/a2xx/ir2_nir.c)**: compiler mappings, conditional lowering, cubemap preparation and texture inputs.
- **[S] [ir2.c](https://github.com/Kenji-NX/mesa/blob/0126f4388a5e60e6e733ea937b2f9254980bfa9c/src/gallium/drivers/freedreno/a2xx/ir2.c)**: vector/scalar scheduling and insertion of explicit LOD setters.
- **[D] [disasm-a2xx.c](https://github.com/Kenji-NX/mesa/blob/0126f4388a5e60e6e733ea937b2f9254980bfa9c/src/freedreno/ir2/disasm-a2xx.c)**: printable names, displayed operand counts and bytecode traversal. This is a diagnostic decoder, not a complete execution specification.
- **[P] [ir2_private.h](https://github.com/Kenji-NX/mesa/blob/0126f4388a5e60e6e733ea937b2f9254980bfa9c/src/gallium/drivers/freedreno/a2xx/ir2_private.h)**: swizzle helpers and export-buffer classification.
- **[R] [ir2_ra.c](https://github.com/Kenji-NX/mesa/blob/0126f4388a5e60e6e733ea937b2f9254980bfa9c/src/gallium/drivers/freedreno/a2xx/ir2_ra.c)**: predicate and kill side-effect preservation.
- **[F] [fd2_program.c](https://github.com/Kenji-NX/mesa/blob/0126f4388a5e60e6e733ea937b2f9254980bfa9c/src/gallium/drivers/freedreno/a2xx/fd2_program.c)**: final vertex-fetch format, stride and offset patching.

Table evidence labels distinguish **C** (Mesa compiler use corroborates the stated ordinary behavior), **I** (identity is established; the description is the mnemonic's intended operation, without full semantics in the inspected code), and **Q** (reserved or compiler-only marker). C does not mean hardware precision has been measured. All opcode names and numbers below come from [H]; counts of displayed source vectors come from [D].

Earlier [ALU source research](Research-gpu-opcode-completion-ALU-SOURCES) and [CF/fetch source research](Research-gpu-opcode-completion-CF-FETCH-SOURCES) contain additional same-chip and related-chip leads. Their historical CERF implementation status is not repeated here as current fact. The [Xenia microcode reference](https://github.com/xenia-project/xenia/blob/master/src/xenia/gpu/ucode.h) describes related Xenos hardware, not A2xx: its additional semantics and wider address fields must not silently become A2xx facts.

## Instruction organization

```mermaid
flowchart TD
    CF["CF stream: 48-bit instructions, packed in pairs"] --> EXEC["EXEC family: address, count, serialize"]
    EXEC --> SLOT["96-bit instruction slot"]
    SLOT -->|"serialize pair bit 0 = 0"| ALU["ALU: vector operation + scalar operation"]
    SLOT -->|"serialize pair bit 0 = 1"| FETCH["FETCH: vertex, texture, query or setter"]
    ALU --> OUT["Registers, exports and side effects"]
    FETCH --> OUT
    CF --> FLOW["Jumps, loops, calls, allocation, termination"]
```

A shader emitted by [A] starts with CF instructions and follows them with 96-bit (three-dword) ALU/FETCH slots. Two 48-bit CF instructions occupy the same storage as one slot. There is no universal opcode field: CF, vector ALU, scalar ALU and FETCH each have a separate namespace.

| Family | Opcode location, bits numbered from zero | Named executable identities | Other entries |
|---|---|---:|---|
| CF | Bits 44–47 of each 48-bit CF | 16 | None missing in the 4-bit space |
| Vector ALU | Dword 2, bits 24–28 | 30 | 30 unnamed; 31 `VECTOR_NONE` |
| Scalar ALU | Dword 0, bits 26–31 | 50 | 41 and 51–62 unnamed; 63 `SCALAR_NONE` |
| FETCH | Dword 0, bits 0–4 | 9 | 27 `TEX_RESERVED_4`; other gaps unnamed |

Thus there are **105 non-reserved named opcode identities**, plus one named reserved fetch value and two compiler sentinels. These are identities, not 105 independently proven execution models.

For EXEC slot `i`, the pair `(serialize >> (2*i)) & 3` selects ALU/FETCH in bit 0 and synchronization in bit 1. `count` is a direct instruction count; [A] emits at most six slots per EXEC. EXEC addresses are in 96-bit slots from the beginning of the shader. Jump targets emitted by [A] are CF instruction indices, so address units differ. The assembler pads CF with NOP to an even count and adds `num_cf / 2` to body addresses. Its comment suggests a 384-slot hardware limit while explicitly questioning whether 512 is possible; neither should be advertised as a proven architectural limit.

## Vector ALU opcodes

`A`, `B`, `C` denote decoded/swizzled hardware sources 1, 2, 3. Ordinary vector operations are componentwise unless stated otherwise; comparison results are floating-point 0 or 1. Destination masks and optional clamp apply separately. Formulas describe ordinary finite inputs, not exact NaN, signed-zero, denormal, rounding or overflow behavior.

| Dec | Hex | Mesa name | Source vectors shown | Operation and evidence |
|---:|---:|---|---:|---|
| 0 | 0x00 | `ADDv` | 2 | C: `A + B`; subtraction is lowered through source negation. |
| 1 | 0x01 | `MULv` | 2 | C: `A * B`. |
| 2 | 0x02 | `MAXv` | 2 | C: componentwise maximum; also used for moves with duplicated input. |
| 3 | 0x03 | `MINv` | 2 | C: componentwise minimum. |
| 4 | 0x04 | `SETEv` | 2 | C: `A == B`. Single-source compiler form supplies zero as B. |
| 5 | 0x05 | `SETGTv` | 2 | C: `A > B`; NIR less-than swaps operands. |
| 6 | 0x06 | `SETGTEv` | 2 | C: `A >= B`. |
| 7 | 0x07 | `SETNEv` | 2 | C: `A != B`. |
| 8 | 0x08 | `FRACv` | 1 | C: fractional part, `A - floor(A)`. |
| 9 | 0x09 | `TRUNCv` | 1 | C: truncate toward zero. |
| 10 | 0x0A | `FLOORv` | 1 | C: round downward to an integral value. |
| 11 | 0x0B | `MULADDv` | 3 | C: `A*B + C`; exact fusion/rounding is not established here. |
| 12 | 0x0C | `CNDEv` | 3 | C: select B if A equals zero, otherwise C; [N] swaps NIR true/false inputs. |
| 13 | 0x0D | `CNDGTEv` | 3 | I: conditional select using A >= 0; expected B/C selection follows CNDE convention, not exercised by inspected NIR mapping. |
| 14 | 0x0E | `CNDGTv` | 3 | I: conditional select using A > 0; same qualification. |
| 15 | 0x0F | `DOT4v` | 2 | C: four-component dot product. |
| 16 | 0x10 | `DOT3v` | 2 | C: three-component dot product. |
| 17 | 0x11 | `DOT2ADDv` | 3 | C: two-component dot plus addend; [N] supplies zero C for dot2. Nonuniform C lane selection is not proven by this lowering; [D] marks arity with a question comment. |
| 18 | 0x12 | `CUBEv` | 2 | C: cube-coordinate preparation; see the concrete compiler sequence below. Arbitrary operand pairs and face ties remain unresolved. |
| 19 | 0x13 | `MAX4v` | 1 | I: reduce A's four components to a maximum; exact tie/NaN priority not specified. |
| 20 | 0x14 | `PRED_SETE_PUSHv` | 2 | I: equality predicate-stack push. |
| 21 | 0x15 | `PRED_SETNE_PUSHv` | 2 | C: nested not-equal predicate push; [N] combines nesting counter and condition. |
| 22 | 0x16 | `PRED_SETGT_PUSHv` | 2 | I: greater-than predicate-stack push. |
| 23 | 0x17 | `PRED_SETGTE_PUSHv` | 2 | I: greater-or-equal predicate-stack push. |
| 24 | 0x18 | `KILLEv` | 2 | I: kill/discard on equality comparison. |
| 25 | 0x19 | `KILLGTv` | 2 | I: kill/discard on greater-than comparison. |
| 26 | 0x1A | `KILLGTEv` | 2 | I: kill/discard on greater-or-equal comparison. |
| 27 | 0x1B | `KILLNEv` | 2 | I: kill/discard on inequality comparison. |
| 28 | 0x1C | `DSTv` | 2 | I: distance-vector operation; full component formula is not specified by inspected Mesa sources. |
| 29 | 0x1D | `MOVAv` | 1 | I: address-register move/update. [D]'s single displayed source does not establish every arithmetic output or address conversion rule. |
| 30 | 0x1E | Unnamed | — | Q: no definition in [H]. |
| 31 | 0x1F | `VECTOR_NONE` | — | Q: IR marker for no vector operation; not evidence of a hardware NOP. |

For cube sampling, [N] supplies `coord.zzxy` as A and `coord.yxzz` as B. It transforms the result with `tmp.xy = tmp.xy / abs(tmp.z) + 1.5`, then emits texture source swizzle YXW. [A] preserves the intrinsic source layout for CUBE and dot operations instead of applying ordinary destination-based component rearrangement. This is stronger evidence than the mnemonic alone but does not define malformed cube inputs or face-selection ties.

For predicate pushes, [A] replicates each selected scalar across its input vector. [N] uses `PRED_SETNE_PUSHv` for nested if statements, `PRED_SET_INVs` for the else branch, and `PRED_SET_POPs` when leaving a nested region. The replication means emitted shaders cannot resolve arbitrary X-versus-W differences in predicate-stack formulas. For vector kills, [R] confirms side effects survive dead output elimination; exact lane reduction and vertex-stage behavior need evidence beyond this compiler.

## Scalar ALU opcodes

Scalar instructions use the encoded source-3 vector. [A] comments that ordinary scalar input appears to come from W and broadcasts the selected component everywhere. For two-input scalar operations it comments that the hardware appears to use ZW and emits ABAB. That replication cannot distinguish all possible hardware lane-selection rules. Below, `a` and `b` mean logical scalar inputs, not a newly asserted universal W/Z decode; `ps` means the previous scalar result implied by PREV-family names.

[D] displays one source vector for every scalar mnemonic, including operations that logically need two scalars and operations with implicit state. Its TODO about ADD/MUL's second source is a reason not to use printed operand count as semantic arity.

| Dec | Hex | Mesa name | Operation and evidence |
|---:|---:|---|---|
| 0 | 0x00 | `ADDs` | C: `a + b`, packed in source 3. |
| 1 | 0x01 | `ADD_PREVs` | I: add input to previous scalar result. |
| 2 | 0x02 | `MULs` | C: `a * b`. |
| 3 | 0x03 | `MUL_PREVs` | I: multiply input by previous scalar result. |
| 4 | 0x04 | `MUL_PREV2s` | I: specialized previous-result multiplication; exceptional-value/guard behavior is not defined in Mesa. |
| 5 | 0x05 | `MAXs` | C: maximum; duplicated input implements scalar move. |
| 6 | 0x06 | `MINs` | C: minimum. |
| 7 | 0x07 | `SETEs` | I: scalar equality-to-zero comparison. |
| 8 | 0x08 | `SETGTs` | I: scalar greater-than-zero comparison. |
| 9 | 0x09 | `SETGTEs` | I: scalar greater-or-equal-to-zero comparison. |
| 10 | 0x0A | `SETNEs` | I: scalar inequality-to-zero comparison. |
| 11 | 0x0B | `FRACs` | C: `a - floor(a)`. |
| 12 | 0x0C | `TRUNCs` | C: truncate toward zero. |
| 13 | 0x0D | `FLOORs` | C: floor. |
| 14 | 0x0E | `EXP_IEEE` | C: base-2 exponential, NIR fexp2. |
| 15 | 0x0F | `LOG_CLAMP` | I: clamped base-2 logarithm variant; exact clamp behavior unresolved here. |
| 16 | 0x10 | `LOG_IEEE` | C: base-2 logarithm, NIR flog2. |
| 17 | 0x11 | `RECIP_CLAMP` | I: clamped reciprocal variant. |
| 18 | 0x12 | `RECIP_FF` | I: alternate reciprocal variant; FF special-value behavior is not specified in Mesa. |
| 19 | 0x13 | `RECIP_IEEE` | C: reciprocal, NIR frcp. |
| 20 | 0x14 | `RECIPSQ_CLAMP` | I: clamped reciprocal-square-root variant. |
| 21 | 0x15 | `RECIPSQ_FF` | I: alternate reciprocal-square-root variant. |
| 22 | 0x16 | `RECIPSQ_IEEE` | C: reciprocal square root, NIR frsq. |
| 23 | 0x17 | `MOVAs` | I: address-register update; rounding, clamping and accompanying scalar result not specified. |
| 24 | 0x18 | `MOVA_FLOORs` | I: floor variant of address update. |
| 25 | 0x19 | `SUBs` | I: scalar subtraction; [N] instead emits ADD with source negation. |
| 26 | 0x1A | `SUB_PREVs` | I: subtraction involving previous scalar result; operand ordering needs independent confirmation. |
| 27 | 0x1B | `PRED_SETEs` | I: set predicate using equality-to-zero. |
| 28 | 0x1C | `PRED_SETNEs` | C: set predicate from nonzero condition; used for non-nested if. |
| 29 | 0x1D | `PRED_SETGTs` | I: set predicate using greater-than-zero. |
| 30 | 0x1E | `PRED_SETGTEs` | I: set predicate using greater-or-equal-to-zero. |
| 31 | 0x1F | `PRED_SET_INVs` | C: invert predicate-stack state for else; not established as ordinary boolean NOT for arbitrary inputs. |
| 32 | 0x20 | `PRED_SET_POPs` | C: pop predicate nesting state. |
| 33 | 0x21 | `PRED_SET_CLRs` | I: clear predicate state; precise scalar output is not specified. |
| 34 | 0x22 | `PRED_SET_RESTOREs` | I: restore predicate state from input. |
| 35 | 0x23 | `KILLEs` | C: kill when selected input equals zero; [N] uses zero input for unconditional terminate. |
| 36 | 0x24 | `KILLGTs` | I: kill when input > 0. |
| 37 | 0x25 | `KILLGTEs` | I: kill when input >= 0. |
| 38 | 0x26 | `KILLNEs` | C: kill when input != 0; [N] uses it for conditional terminate. |
| 39 | 0x27 | `KILLONEs` | I: kill on comparison to one; exact result behavior not given. |
| 40 | 0x28 | `SQRT_IEEE` | C: square root, NIR fsqrt. |
| 41 | 0x29 | Unnamed | Q: no definition in [H]. |
| 42 | 0x2A | `MUL_CONST_0` | I: constant/register multiplication, encoding variant 0. |
| 43 | 0x2B | `MUL_CONST_1` | I: constant/register multiplication, encoding variant 1. |
| 44 | 0x2C | `ADD_CONST_0` | I: constant/register addition, encoding variant 0. |
| 45 | 0x2D | `ADD_CONST_1` | I: constant/register addition, encoding variant 1. |
| 46 | 0x2E | `SUB_CONST_0` | I: constant/register subtraction, encoding variant 0. |
| 47 | 0x2F | `SUB_CONST_1` | I: constant/register subtraction, encoding variant 1. |
| 48 | 0x30 | `SIN` | C: sine; direct NIR fsin mapping supports radians. |
| 49 | 0x31 | `COS` | C: cosine; direct NIR fcos mapping supports radians. |
| 50 | 0x32 | `RETAIN_PREV` | I: retain previous scalar result; exact interaction with output masks is not specified here. |
| 51–62 | 0x33–0x3E | Unnamed | Q: no definitions in [H]. |
| 63 | 0x3F | `SCALAR_NONE` | Q: compiler marker for no scalar operation, not a proven hardware NOP. |

The CONST suffixes are encoding variants, not instructions to multiply/add/subtract literal zero or one. Neither the assembler path nor the disassembler fully explains their special operand decode. Likewise, IEEE in a name does not establish correctly rounded host-library equivalence; CLAMP variants are separate from the instruction's destination clamp bit.

## ALU encoding and shared controls

All ranges below are inclusive, within their dword, directly transcribed from [H].

| Dword | Fields, low to high |
|---|---|
| 0 | vector destination 0–5; vector relative destination 6; low-precision FP16 flag 7; scalar destination 8–13; scalar relative destination 14; export flag 15; vector write mask 16–19; scalar write mask 20–23; vector clamp 24; scalar clamp 25; scalar opcode 26–31 |
| 1 | source-3 swizzle 0–7; source-2 swizzle 8–15; source-1 swizzle 16–23; negate source 3/2/1 at 24/25/26; predicate selector 27–28; relative address 29; const-1 relative/absolute 30; const-0 relative/absolute 31 |
| 2 | source-3 byte 0–7; source-2 byte 8–15; source-1 byte 16–23; vector opcode 24–28; source selectors 3/2/1 at 29/30/31 |

Source selector 1 means register and 0 means constant. A register byte contains a six-bit register number, a register-select bit, and an absolute-value bit. A constant uses the entire eight-bit index; interpreting its top bit as an absolute-value modifier truncates valid indices. [A] asserts that constant sources do not carry the register absolute modifier.

ALU swizzles are relative rotations: lane `i` selects `((swizzle >> (2*i)) + i) & 3`. Thus zero means XYZW, not XXXX. FETCH source swizzles instead use direct two-bit component indices. See [P] `swiz_set`/`swiz_get` and [A] `fetch_swizzle`.

ALU predicate selector bit 1 enables predication and bit 0 chooses condition; [D] prints enabled values 2/3 as NE/EQ. [A] requires paired vector/scalar predicates to match. Scheduling in [S] restricts pairing when source 3 is needed by a three-source vector instruction and keeps scalar predicate setters alone.

Exports are ALU instructions with `export_data`, not separate opcodes. [P] classifies destinations <32 as parameter/pixel, 32–61 as memory, and >=62 as position. [D] names VS export 62 gl_Position, VS export 63 gl_PointSize, and FS export 0 gl_FragColor. [A] has an explicitly uncertain `relative_addr` workaround for export 32 during A20x binning. Do not generalize that workaround into a relative-address specification.

Zero write masks are not sufficient evidence of no effects: [R] preserves scalar predicate/kill operations 27–39 and vector predicate/kill operations 20–27. The assembler zero-initializes the whole slot before filling scheduled halves; it does not simply write NONE sentinels into every unused hardware half. Previous-result state, address effects and simultaneous side-effect writers need explicit execution rules beyond destination liveness.

## Control-flow opcodes

Every possible four-bit value is named. C below means emitted by the inspected assembler; I means the identity/format is available without a complete compiler implementation of its behavior.

| Dec | Hex | Mesa name | Format | Meaning and evidence |
|---:|---:|---|---|---|
| 0 | 0x0 | `NOP` | Generic | C: no operation; CF-pair padding. |
| 1 | 0x1 | `EXEC` | EXEC | C: execute an ALU/FETCH clause. |
| 2 | 0x2 | `EXEC_END` | EXEC | C: execute final clause and terminate; empty terminating clause is permitted by [A]. |
| 3 | 0x3 | `COND_EXEC` | EXEC | I: conditional clause, boolean-constant form. |
| 4 | 0x4 | `COND_EXEC_END` | EXEC | I: conditional clause with termination. |
| 5 | 0x5 | `COND_PRED_EXEC` | EXEC | I: predicate-conditional clause. |
| 6 | 0x6 | `COND_PRED_EXEC_END` | EXEC | I: predicate-conditional clause with termination. |
| 7 | 0x7 | `LOOP_START` | Loop | I: begin loop using loop ID and target. |
| 8 | 0x8 | `LOOP_END` | Loop | I: loop continuation/end. |
| 9 | 0x9 | `COND_CALL` | Jump/call | I: conditional subroutine call. |
| 10 | 0xA | `RETURN` | Jump/call in [D] | I: return from call. |
| 11 | 0xB | `COND_JMP` | Jump/call | C: branch; [A] also uses force_call to encode an unconditional jump. |
| 12 | 0xC | `ALLOC` | Allocation | C: allocate export-buffer capacity. |
| 13 | 0xD | `COND_EXEC_PRED_CLEAN` | EXEC | I: predicate-clean conditional EXEC variant; not evidence of a predicate-clear operation. |
| 14 | 0xE | `COND_EXEC_PRED_CLEAN_END` | EXEC | I: corresponding terminating variant. |
| 15 | 0xF | `MARK_VS_FETCH_DONE` | Generic | I: vertex-fetch completion marker; [D] leaves its meaning questioned. |

### CF payload fields

Bit positions are within one 48-bit CF. All formats end with opcode bits 44–47.

| Format | Remaining defined fields |
|---|---|
| EXEC | address 0–8; reserved 9–11; count 12–14; `yeild` 15 (Mesa spelling); serialize 16–27; `vc` 28–33 (comment questions vertex-cache meaning); bool_addr 34–41; condition 42; address_mode 43 |
| Loop | address 0–9; reserved 10–15; loop_id 16–20; reserved 21–42; address_mode 43 |
| Jump/call | address 0–9; reserved 10–12; force_call 13; predicated_jmp 14; reserved 15–32; direction 33; bool_addr 34–41; condition 42; address_mode 43 |
| ALLOC | size 0–3; reserved 4–39; no_serial 40; buffer_select 41–42; alloc_mode 43 |

`RELATIVE_ADDR=0`, `ABSOLUTE_ADDR=1` are the header names, not a complete formula for target/address-register interpretation. In [A], COND_JMP sets predicated_jmp=1, force_call when unpredicated, condition from the instruction predicate, and direction according to forward versus backward block order. Targets are patched to CF indices; address_mode remains zero. This is an important counterexample to simply interpreting a zero mode as a signed PC displacement.

ALLOC buffer values are 0 no allocation, 1 position, 2 parameter/pixel, 3 memory. [A] uses VS parameter count minus one as size; position size tracks point-size output, and memory exports are handled in 32/33 pairs with a new allocation for destination 32. ALLOC size is not an arbitrary byte allocation.

The inspected assembler emits only NOP, EXEC, EXEC_END, COND_JMP and ALLOC. Loop/call stack depth, empty RETURN behavior, conditional-END behavior when the condition is false, and predicate-clean scheduling are not settled by its output. Related Xenos evidence suggests conditional END terminates only on a successful condition and CLEAN is a scheduling property, but same-chip confirmation is still required; see the linked CF/fetch research.

## FETCH opcodes

All FETCH slots have a five-bit opcode. [A] handles only VTX_FETCH, TEX_FETCH and TEX_SET_TEX_LOD; other values reach an assertion. Enumerated support and compiler emission are different things.

| Dec | Hex | Mesa name | Meaning and evidence |
|---:|---:|---|---|
| 0 | 0x00 | `VTX_FETCH` | C: load vertex data using source scalar, fetch constant, stride, offset and format; [D] prints VERTEX. |
| 1 | 0x01 | `TEX_FETCH` | C: texture sample using coordinates and sampler constant; [D] prints SAMPLE. |
| 2–15 | 0x02–0x0F | Unnamed | Q: no enum entries in this Mesa header; do not infer operations. |
| 16 | 0x10 | `TEX_GET_BORDER_COLOR_FRAC` | I: border-color contribution/fraction query; precise output channels and filtering behavior unspecified. |
| 17 | 0x11 | `TEX_GET_COMP_TEX_LOD` | I: computed texture-LOD query; bias/clamp/output details unspecified. |
| 18 | 0x12 | `TEX_GET_GRADIENTS` | I: coordinate gradient query; lane layout and derivative granularity unspecified. |
| 19 | 0x13 | `TEX_GET_WEIGHTS` | I: texture filtering-weight query; exact output and mip rules unspecified. |
| 20–23 | 0x14–0x17 | Unnamed | Q: no enum entries. |
| 24 | 0x18 | `TEX_SET_TEX_LOD` | C: set scalar texture LOD state before a sample; [D] prints SET_TEX_LOD. |
| 25 | 0x19 | `TEX_SET_GRADIENTS_H` | I: set horizontal gradient state; precise component layout/lifetime unspecified. |
| 26 | 0x1A | `TEX_SET_GRADIENTS_V` | I: set vertical gradient state; precise component layout/lifetime unspecified. |
| 27 | 0x1B | `TEX_RESERVED_4` | Q: explicitly reserved; not an executable operation to implement. |
| 28–31 | 0x1C–0x1F | Unnamed | Q: no enum entries. |

[D] prints a question mark for queries, gradient setters and the reserved entry even though [H] gives them symbolic identities. A question mark in disassembly therefore does not necessarily mean the numeric identity is unknown.

### Vertex-fetch layout

| Dword | Fields |
|---|---|
| 0 | opcode 0–4; source register 5–10; source address mode 11; destination register 12–17; destination address mode 18; must_be_one 19; constant index 20–24; constant index selector 25–26; reserved0 27–29; source component 30–31 |
| 1 | destination swizzle 0–11; format_comp_all 12; num_format_all 13; signed_rf_mode_all 14; reserved1 15; surface format 16–21; reserved2 22–23; exp_adjust_all 24–29; reserved3 30; predicate enable 31 |
| 2 | stride 0–7; offset 8–29; reserved4 30; predicate condition 31 |

[F] patches format, numeric interpretation, exponent adjustment, stride and offset after assembly. It copies Gallium vertex-element byte stride and byte offset directly into these fields. Surface-format numbers belong to `a2xx_sq_surfaceformat`, not the FETCH opcode namespace. [D] interprets format_comp_all as signed/unsigned and num_format_all=0 as normalized, while [H] still marks some numeric-format semantics as uncertain.

[A] sets must_be_one, enforces the 5-bit constant index and 2-bit selector bounds, and writes different reserved0/reserved3 values for the first versus subsequent IR instructions. Its comment is observational; these fields must not be renamed as proven architectural flags.

### Texture-fetch layout

| Dword | Fields |
|---|---|
| 0 | opcode 0–4; source register 5–10; source address mode 11; destination register 12–17; destination address mode 18; fetch_valid_only 19; constant index 20–24; denormalized coordinates 25; source swizzle 26–31 |
| 1 | destination swizzle 0–11; mag filter 12–13; min filter 14–15; mip filter 16–17; anisotropic filter 18–20; arbitrary filter 21–23; volume mag filter 24–25; volume min filter 26–27; computed LOD 28; register LOD 29–30; predicate enable 31 |
| 2 | register gradients 0; sample location 1; LOD bias 2–8; unused 9–15; X offset 16–20; Y offset 21–25; Z offset 26–30; predicate condition 31 |

The register-LOD field is **two bits** in A2xx [H]. Do not replace it with Xenos's one-bit field. Unsigned C bitfields for bias/offset do not establish numerical signedness or fixed-point scaling; these sources do not supply a complete interpretation.

Filter values: point=0, linear=1, basemap=2 (mip only), fetch-constant default=3. Anisotropic values are disabled=0, ratios 1:1 through 16:1 at 1–5, and fetch-constant default=7; 6 is unnamed. Arbitrary filter values 0–5 name 2x4 symmetric/asymmetric, 4x2 symmetric/asymmetric, and 4x4 symmetric/asymmetric; 7 uses the fetch constant, 6 is unnamed. Sample location is centroid=0 or center=1.

FETCH destination swizzle uses three bits per lane: 0–3 select XYZW, 4 selects zero, 5 selects one, 6 is unknown, and 7 preserves the destination lane (printed underscore). Hence 0xFFF preserves all lanes. Source swizzles use direct two-bit selections: one component for vertex fetch, up to three for texture fetch. FETCH predicate enable is dword 1 bit 31, with the condition in dword 2 bit 31.

[S] inserts TEX_SET_TEX_LOD immediately before a TEX_FETCH carrying a second IR source and copies its predicate. [A] gives the setter a selected scalar source, destination register zero and all-preserve destination swizzle; its meaningful effect is texture state. The following sample sets use_reg_lod when it has that extra source. Normal samples enable computed LOD for fragment shaders, use center sampling, and take filter defaults from the fetch constant. [N] accepts both bias and explicit-LOD inputs through this path. That alone does not prove whether every combination of computed/register LOD adds, replaces or clamps the value; the existing CF/fetch research records this unresolved distinction.

## Decoder and emulator implications

1. Decode CF first to determine whether a 96-bit slot is ALU or FETCH; low opcode bits alone do not identify the family. Keep CF-index and slot-address units separate.
2. Extract fields explicitly from dwords in a portable decoder. Mesa's packed C bitfields document its layout but are not a portable serialization API for every compiler/ABI.
3. Preserve full eight-bit constant indices and distinguish ALU relative swizzles from FETCH direct swizzles. The inspected diagnostic printer uses six-bit register subfields in its ALU printing path, so it is not a lossless oracle for every constant operand.
4. Treat scalar/vector operations as paired with shared source-3 and predicate constraints. Destination-mask checks alone cannot erase predicate/kill effects, and side-effect ordering must be specified before implementation.
5. Keep unknown values, reserved values and NONE sentinels distinct. Absence from Mesa's compiler output is not proof that hardware rejects an opcode; an enum name is not proof of complete execution semantics.
6. Do not infer all query/setter behavior from their shared texture layout. LOD state, gradients, resource formats, helper invocations and sampler controls are separate requirements.
7. Validate uncertain behavior with same-chip compiler fixtures and hardware observations: arbitrary scalar swizzles, CONST decode, dot addend channels, address conversion, predicate-stack outputs, PREV lifetime, exceptional arithmetic, conditional termination and texture queries are the principal gaps.

Coverage was checked against all four enums in [H], including their unnamed ranges, the reserved texture entry and both NONE markers. This is a source-derived opcode reference; no GPU execution or numerical-precision tests were performed for this document.
