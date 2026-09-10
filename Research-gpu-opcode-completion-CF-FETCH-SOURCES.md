> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_opcode_completion/CF_FETCH_SOURCES.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# CF and fetch opcode audit — 2026-09-07

Audit only; no implementation changes. Examined `tmp/gpu_worktrees/bin-replay-experiment/cerf/socs/imx51/imx51_gpu3d_shader.cpp`, Run and Fetch. Opcode names are not a proof of execution semantics.

## Source hierarchy

- Same-chip NXP opcode enumeration: https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_enum.h . Cached `tmp/faceness_yamato_enum.h`, CFOpcode lines 987–1008, TexInstOpcode lines 1022–1040. Confirms all identities below, including reserved texture opcodes; reserved opcodes must not become fabricated operations.
- Same-chip NXP loop constant representation: https://github.com/nxp-imx/linux-imx/blob/a1638da9d9fda588979360b33390cf612a256829/drivers/mxc/amd-gpu/include/reg/yamato/22/yamato_registers.h#L7282 . SQ_CF_LOOP has unsigned 8-bit COUNT, START and STEP fields. C bitfield signedness alone does not prove the hardware arithmetic interpretation of STEP.
- Related A2xx instruction encoding: https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/freedreno/ir2/instr-a2xx.h . Cached `references/gpu_research_20260905/mesa_instr-a2xx.h`: CF enums/structures 158–243, fetch enums 249–259, texture/vertex structs 296–360.
- Related A2xx compiler: https://chromium.googlesource.com/external/gitlab.freedesktop.org/mesa/mesa/+/e97ad7482b2af1f69176d4af43a26a44c70cdac8/src/gallium/drivers/freedreno/a2xx/ir2.c#393 ; `ir2_assemble.c` 190–225; `ir2_nir.c` emit_tex 669–765. Cached same filenames prefixed mesa_. These are executable compiler evidence for SET_TEX_LOD, not the query operations.
- Xenos corroboration only: https://github.com/xenia-project/xenia/blob/master/src/xenia/gpu/ucode.h . Cached `references/gpu_research_20260905/xenia_ucode.h` CF comments 91–162, structures 264–392, texture comments 603–674. This is a different chip. Its CF EXEC address is 12 bits and loop address 13; Mesa A2xx uses 9 and 10 respectively. Never transplant the Xenos structs or assume its extra loop flag fields.

## CF coverage and proof

CERF executes NOP, EXEC, EXEC_END, boolean conditional EXEC, predicate conditional EXEC, COND_JMP; treats ALLOC and MARK_VS_FETCH_DONE as no-ops. It rejects LOOP_START (7), LOOP_END (8), COND_CALL (9), RETURN (10), COND_EXEC_PRED_CLEAN (13), COND_EXEC_PRED_CLEAN_END (14). It currently ignores address_mode in CF paths, bounds execution at 4096 CF steps, and derives CF extent from the first encountered EXEC address. These are independent control-flow limitations; adding switch cases alone is insufficient.

### Call/return

Mesa gives shared jump/call fields: 10-bit address, force_call bit, predicated_jmp bit, direction, bool address, condition and address_mode. Xenia says calls push return addresses, depth up to four, and return outside a call is a no-op. The stack depth and empty-return behavior are not yet proven on i.MX51. Implementing ordinary bounded push/pop for known absolute call form is approachable after a same-chip compiled subroutine capture; reject unknown forms instead of pretending all modes work. Validate nested calls, false call condition, bool/predicate selection, return PC, malformed target, empty return and overflow. Resolve the exact address_mode/direction semantics before advertising full call/jump support.

### Loops

Same-chip constants establish COUNT/START/STEP; Mesa provides loop_id and target. This supports a counted loop model but does not prove signed step, accumulator width/wrap, nested stack depth, zero count behavior, predicated break, or repeat bit placement. Xenia uses fields Mesa labels reserved, so its loop implementation is a lead rather than a ready decoder. Loop completion also requires usable loop-relative operands: CERF currently rejects relative ALU/fetch addressing, so adding only CF iterations leaves substantial real programs unsupported. Best proof: compile a tiny i.MX51 GLES shader with a dynamic loop and array indexing through the extracted same-chip compiler/driver, retain instruction words plus loop constant upload, then compare repeated color accumulation for counts zero/one/multiple, descending step and nested loops. Compiler unrolling must be excluded by disassembly.

### Predicate-clean and conditional termination

NXP and Mesa name 13/14 COND_EXEC(_UTE)_PRED_CLEAN, and Mesa disassembler treats them as conditional EXEC. Xenia explains them as boolean-conditional EXEC with a scheduling optimization, explicitly contradicting an older sequencer patent's predicate interpretation. Thus they likely need no extra sequential interpreter state, but this remains related-chip semantics until compiler output or same-chip measurement proves it. Do not clear predicate merely because the opcode contains CLEAN.

Current CERF returns for conditional END even when execute=false. Xenia describes and cites actual Xenos shaders requiring termination only when condition succeeds. This is a concrete risk in existing behavior, not established i.MX51 fact. A two-arm same-chip shader where the first conditional END is false is the decisive executable test; similarly exercise predicate changes inside an EXEC, since real sequencer grouping and per-instruction predicates differ from a single invocation interpreter.

## Fetch coverage and proof

Implemented opcodes: vertex fetch 0 and texture fetch 1, both constrained formats/controls. Remaining named opcodes: GET_BORDER_COLOR_FRAC 16, GET_COMP_TEX_LOD 17, GET_GRADIENTS 18, GET_WEIGHTS 19, SET_TEX_LOD 24, SET_GRADIENTS_H 25, SET_GRADIENTS_V 26. Reserved 2/3/4/27 are not implementation targets.

### Strongest next candidate: SET_TEX_LOD

Mesa ir2.c 393–414 inserts SET_TEX_LOD immediately before TEX_FETCH when its IR carries a second source and copies the fetch predicate. ir2_assemble.c 208–225 selects one source component and writes destination swizzle all-preserve; normal TEX_FETCH selects use_reg_lod when there is a second source. ir2_nir.c routes explicit LOD and bias through that source. This is strong evidence for a per-invocation LOD register written from the selected scalar, not an ordinary destination-register write.

Required implementation: keep explicit LOD in shader invocation state, predicate gate its write, and connect the texture sampler's use_reg_lod/use_comp_lod combination to explicit versus biased computed LOD. Current texture sampler rejects these modes; accepting opcode 24 alone is not coverage. Test LOD register overwrite/persistence, predicated-off writes, zero destination mask, fractional and clamped mip selection, and fresh invocation isolation. Compiled Mesa code currently sets use_comp_lod by stage even for its txl/txb path; therefore derive exact combination behavior from same-chip compiler output and do not assume that detail is fully proven by the generic NIR op names.

### Gradients and queries

NXP/Mesa identities and field widths are established. Xenia describes GET_GRADIENTS output XZ=ddx(source.xy), YW=ddy(source.xy), but explicitly has a TODO to verify coarse/fine behavior on Adreno 200. GET_COMP_TEX_LOD bias/clamp/explicit-gradient behavior and GET_WEIGHTS mip choice are also uncertain in Xenia comments. These comments cannot establish i.MX51 exact output.

CERF only carries raster-generated gradients for directly interpolated input registers and invalidates them on ALU/fetch writes. Consequently arbitrary GET_GRADIENTS or implicit LOD after coordinate ALU needs quad execution (including helper invocations), or a proven equivalent; setting extra fields is insufficient. SET_GRADIENTS H/V is simpler explicit state, but component layout, lifetime and sampler use_reg_gradients interaction need a same-chip instruction fixture. Border fraction/weights require shared address/filter calculations with sampling, including wrap, border, offset, filter, mip and format rules. They must not return guessed zeros.

## Bounded validation package

1. Pure interpreter tests for encoding, instruction predicate gates, unchanged destinations for setter opcodes, state reset per invocation, call/loop budgets and target bounds. Test expected values independently from implementation helpers.
2. Same-chip compiler fixtures: static versus dynamic branch, conditional end alternatives, dynamic counted loops, function that is not inlined, texture2DLod/texture2D bias and explicit gradients if supported. Record assembly and prove actual targeted opcodes occur; API shader features do not guarantee opcode generation.
3. One hardware batch with each case independent and resumable: small target readbacks/CRC plus complete instruction words, constants, render setup and outcome. Fail one case without abandoning others. This is only needed for unsettled behavior, not for every arithmetic opcode.
4. Replay actual Navigation shaders after ALU completion; inventory executed CF/fetch words rather than count only enum coverage. New opcode coverage is not proof of missing texture formats, relative addressing or quad semantics.

Priority: finish grounded ALU coverage; implement verified explicit LOD path as one coherent deliverable; prove and implement CF relative/call/loop semantics together; then quad/gradient execution and queries. Do not claim all opcode support while reserved encodings, unsupported resource modes or unresolved semantics are silently accepted.

## Follow-up: exact LOD combination, bounded binary chase

Same-chip package: https://download.ossystems.com.br/bsp/freescale/source/amd-gpu-bin-mx51-11.09.01.bin ; analyzed existing extracted `references/gpu_source_expansion_20260906/libGLESv2.so.2` with existing read-only LinuxGpu headless Ghidra project. Raw outputs: `lod_assembler.txt`, `lod_setup.txt`. Ghidra base is 0x10000. Symbol-discovery scripts in this folder are temporary and uncommitted.

- `R500MachineAssembler::AssembleTextureFetch`, ELF symbol 002F0D28 / Ghidra 00300D28, emits exactly the texture-fetch shape under investigation despite its class name: opcode five bits, source/destination six bits, fetch constant five bits. At raw output 461–465, it copies texture-options ushort[7] to dword1 bit28 and ushort[8] to dword1 bits29–30. This confirms the A2xx two-bit register-LOD field independently of Xenos, which models only one bit.
- The special IR-opcode branch for 0x6e–0x71 forces computed LOD on and register LOD off; mapping those internal opcode numbers to their class names remains necessary before attributing shader behavior.
- `OpcodeInfo::SetupTextureFetch`, Ghidra001A4E80, initializes computed LOD (options offset0x0e) to1 and register LOD (offset0x10) to0. This is setup, not final instruction lowering.
- `IrSample_B_EXT::Setup` at001BDFAC and `IrSample_L_EXT::Setup` at001BE398 are identical wrappers around that generic setup, each adding two to an IR field at0x60. They do not explain final bias/explicit distinction.
- `IrFetchTextureLOD::Rewrite` at001C5210 delegates to `OpcodeInfo::ReWriteSampleLToSampleLZ`. `CFG::ConvertSampleGToSampleL` at0028296C is now decompiled in lod_setup.txt, a further lowering lead rather than completed proof.

Concrete result: same-chip encoding and default state are now corroborated, but **exact computed/register LOD combination arithmetic is not yet closed**. Mesa emit_tex merges bias/lod sources; its assembler distinguishes use_comp_lod only by stage. It cannot prove fragment explicit-LOD behavior. The remaining bounded task is locating the same-chip lowering writes to texture-options offset0x0e/0x10 for SampleB versus SampleL, or collecting one disassembled shader of each through that compiler. Do not implement an inferred addition/override rule merely from the operation names. No renderer files were changed.
