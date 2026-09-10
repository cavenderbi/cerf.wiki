> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/gpu_source_expansion_20260906/PACKAGE_RECOVERY.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Same-chip package recovery and remaining leads

2026-09-06. Research-only continuation. No installation, execution of downloaded code, media changes or production edits.

## Recovered verified package

The historical recipe's mirror successfully supplied `amd-gpu-bin-mx51-11.09.01.bin` when its HTTP redirect was followed. Origin: https://download.ossystems.com.br/bsp/freescale/source/amd-gpu-bin-mx51-11.09.01.bin . This is the mirror named by Freescale's historical layer configuration, not an arbitrary download source. Cached as `references/gpu_source_expansion_20260906/mirror-response.bin`.

Bytes: 3344816. SHA256: `f0db68a764b5fb199729e7435f606b8d12b61ca97990336c647b7e81f4a584d9`, exactly matching the independently retrieved recipe at https://github.com/Freescale/meta-fsl-arm/blob/dora/recipes-graphics/amd-gpu-x11-bin/amd-gpu-bin-mx51_11.09.01.bb . This supersedes earlier notes saying no archive had been obtained.

The shell wrapper was read, not executed. Its declared 3329229-byte payload is bzip2-compressed tar, following 341 header lines. Python read the payload in memory to inventory members and inspect ELF metadata; no generic archive extraction was performed. `package_inventory.txt` preserves all member names/sizes. No low-level register/programming guide appeared in that inventory; it contains API headers, libraries and applications.

## Concrete new leads

`libGLESv2.so.2` retains `.dynsym`, `.symtab`, and DWARF sections. Symbol-table values (ELF values, not WinCE addresses):

| Symbol | ELF value | Size |
|---|---|---:|
| rb_context_check_faceness | 000B6D8C | 176 |
| rb_context_activatetile | 000C82D4 | 388 |
| rb_context_endtiling | 000C8210 | 196 |
| rb_binning_setconfig | 000B421C | 448 |
| rb_binning_grow_binid_buffer | 000B4458 | 492 |
| rb_primitive_drawelements | 000BE838 | 3680 |
| rb_primitive_drawarrays | 000BF698 | 2752 |
| rb_surface_untile | 000D2650 | 620 |

See `package_rb_symbols.txt` for the complete rb-prefixed inventory. Duplicate rows come from both dynamic and ordinary symbol tables. Matching names with the original SYNC2 librenderboy family is a concrete comparison lead, not proof of identical implementations. No RESET/FETCH behavior has been inferred from names.

Other strings identify GSL GMEM-shadow binding and multiple Yamato DX revisions. `package_symbol_leads.txt` preserves them. Compiler shader-disassembly symbol names are present too; no attempt was made to execute those functions.

## DWARF result: limited coverage

`inspect_package_debug.py` inspects the archive member in memory with pyelftools 0.33 installed only in the temporary research directory. It found eight compilation units in libGLESv2: panel/platform code and compiler-runtime assembly/C, not renderer structure definitions. The only face/bin-matching DIE member was panel `numBinsWeight`. Therefore presence of `.debug_info` must not be advertised as discovery of faceness cursor fields. `package_debug_units.json` and `package_debug_names.json` record this negative result.

A compilation-unit path identifies the build source package name `amd-gpu-src-11.09.01` and the Linux mx51 build. This is a new search string, not evidence the proprietary source package is publicly available or permitted to copy.

## Provenance boundary

The wrapper contains a Freescale agreement distinguishing open-source files and proprietary components, and includes restrictions on reverse engineering. No installer prompt was accepted and no claim about legal applicability is made here. This pass inspected inventory, strings and ELF/DWARF metadata; it did not disassemble the proprietary Linux renderer or copy its implementation into CERF. The original guest-ROM analysis and public NXP/Android source remain the behavioral references already used by the project. Keep source provenance explicit before using further package-derived implementation details.

## Other leads pursued this pass

* Cached Xenia command_processor.cc contains bin mask/select conditional execution, but a search found no FACENESS/BIN_SIZE implementation. That is a bounded result for this file, not the whole emulator or its history. It reinforces that Xenos bin-mask predication must not be equated with Z430 face-stream replay.
* `gpu-sdk1008.tgz` discussion found at https://community.nxp.com/t5/i-MX-Processors/gpu-sdk1008-tgz-samples-aborting/td-p/299749 . Direct retrieval hit a site challenge; web retrieval also failed. Search result alone does not establish package contents or target compatibility.
* The NXP release-note search identifies `amd-gpu-bin-mx51-11.09.01_201112.tar.gz` as a replacement release. That version could provide an implementation comparison; not downloaded this pass. Lead: https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/51402/1/MX53_LINUX_BSP_201112_Patch_release.pdf . This PDF has not yet been visually inspected, so the replacement detail remains search-level evidence.
* Specific programming-guide/FACENESS searches still did not retrieve a behavioral programming manual. Generic Yamato searches returned unrelated equipment manuals and were discarded.

## Next useful work

Prioritize the original guest's `rb_context_check_faceness`, tile activation/end-tiling and bin-configuration paths using these corroborating names. Compare their emitted base/reset/flush transitions with physical used-range captures. The recovered package now exists with strong provenance for any appropriately scoped later comparison; do not ask for another ordinary Navigation screenshot as a substitute for this analysis.
