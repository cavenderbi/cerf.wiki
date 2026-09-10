> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/provenance.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Guest binary provenance — 2026-09-07

Existing extracted PEs, metadata, logs, scripts, and device JSON were read. A subsequent authorized read-only scan and hash of the fixed SEC container established the complete .text linkage below. No image writes, extraction, git operations, or tracked-file changes. No URLs used.

## Identified fixed firmware versus unresolved extraction chain

`D:/Repositories/cerf/build/Release/Win32/devices/sync_2/cerf.json` identifies Ford SYNC 2 board `ford_sync_2`, with primary ROM `EA5T-14D544-BA.sec`. Existing `tmp/disk-cleanup-20260906.json` records that fixed container as 2104594708 bytes, SHA256 `E7603ABF483036A7836901C8F9656AB28E716BC39162E6B10542BE71A2E6FAFF`, retained at `build/Release/Win32/devices/sync_2_runtime_nav/EA5T-14D544-BA.sec`. This is historical manifest evidence, not a new hash of the image.

The original extraction command remains unlocated, but the subsequent direct code-byte comparison below establishes the fixed-container linkage without relying on the extraction command.

`tmp/dump_kernel_region.py` records reading the first 7040 main NAND pages from `build/Release/Win32/devices/sync_2/nand.img` into `tmp/kernel_region.bin`. It was inspected, never executed. Runtime NAND may have evolved; this script is an extraction recipe, not proof of clean fixed-source identity. `tmp/nand-cleanup-20260906.json` preserves historical NAND hashes but those are not a replacement for fixed-ROM provenance.

`tmp/fresh_extract3_run.log` explicitly records `tmp/fresh_extract3_region.bin` (67108864 bytes), IMGFS at offset zero, 498 modules, and fresh_extract3 output. That is the consumer-module extraction chain, not fresh_extract2's.

## Proven PEs and address spaces

Full results (sizes, hashes, .text offsets/sizes/hashes): `pe_provenance.csv`. Exact comparison summaries: `pe_byte_differences.txt`.

| Existing file directory | ipc_ilprot.dll PE base | ipc.dll PE base | IPCMP.dll PE base |
|---|---|---|---|
| tmp/fresh_extract2/fs/Windows | 0xC08D0000 | 0xC0930000 | 0xC0E20000 |
| tmp/nk_extracted/fs/Windows | 0xC08D0000 | 0xC0930000 | 0xC0E20000 |
| tmp/kernel_region_extracted/fs/Windows | 0xC0270000 | 0xC0240000 | 0xC0260000 |

These bases were read directly from PE headers. No guessed base was applied. All three fresh PEs have .text at RVA 0x1000, raw offset 0x200. For a VA within that section, raw offset is `VA - PE.ImageBase - 0x1000 + 0x200`, after range validation.

Fresh hashes:

- ipc_ilprot.dll: `84A61B09DDF1BA6430814766E0B5BA57BFF7234256F1F13F7EDFACCF6A70EBCE`, 75264 bytes; .text raw size 0x11800, hash `9E1AE2FFAF07223F439E5D5F0233BFC5EB0D56A7AFFA722356C301288C279C3E`.
- ipc.dll: `80455C2532F2B8EA95FDC7F37D97CF54F1C289548380A628E39C401ABF1AA537`, 70144 bytes; .text raw size 0x10400, hash `95C52F0D674D408D82ED02E404FAB1413B50E6C311C3809E7D6DEFBB56CB401A`.
- IPCMP.dll: `9F2875681D50C637FB10ECED818ACB18C34B59B6BD9AF6AAD6C8C81BCD9CC8AF`, 18432 bytes; .text raw size 0x3E00, hash `21211A44BD494E3D3934BF6BF31C8EE915E46539C213CAE7904244E5564A0A69`.

**High-confidence equivalence:** each nk_extracted PE differs from its fresh_extract2 counterpart by exactly one byte in the entire file, at raw offset 0x44. PE header begins at 0x40; COFF Machine is 0x01C0 in fresh and 0x01C2 in nk. File lengths and every other byte match. This establishes code/data equality and identical address spaces despite full-file hash differences. It does not identify which extraction command stamped the header.

`tmp/verify_r5/ipc_ilprot.dll` is fully byte-identical by SHA256 to fresh_extract2, so its `ilp_dump.txt` and v5ilp project have an identified candidate binary. Ghidra import log `tmp/ghidra_run.log:1092` and `tmp/ghidra_run3.log:1010` explicitly identify fresh_extract2/ipc_ilprot.dll; full Ghidra project byte provenance can be verified independently by the protocol agent.

**Not interchangeable:** kernel_region_extracted versions have five sections rather than four, different PE bases, differing .text hashes, and many changed bytes. Equal .text sizes alone do not prove rebasing equivalence. No attempt was made to normalize or transfer function addresses between them.

## Extraction metadata cautions

`fresh_extract2/rom_meta.json` lists 183 modules with global ROMHDR 0x8FF12CE8, physfirst 0x8FF00000, physlast 0x8FF13F0C. `nk_extracted/rom_meta.json` lists 181 modules, ROMHDR 0x80DA25C0, physfirst 0x80100000, physlast 0x80DA40F8. The differing global metadata does not negate the directly verified individual-file equivalence.

`kernel_region_extracted/rom_meta.json` lists 232 modules, including duplicate names for all three IPC modules. It also has two SyncGen2.bcf file records, at load VA 0x80BBD578 (compressed) and 0x80613068 (uncompressed). Therefore a basename alone is not sufficient to identify an XIP region or the selected reconstructed output. All three extracted BCF copies currently have equal SHA256, established separately in signals.md, but their metadata records still differ.

Fresh attributes.ini records original timestamps/attributes for IPC files and BCF; these are useful discriminators, not source-authentication proof:

- IPCMP.dll: FILETIME 0x01D1DC48BAFD830E.
- ipc.dll: FILETIME 0x01D1DC47C12CB12E.
- ipc_ilprot.dll: FILETIME 0x01D1DC47C0C64E3E.
- SyncGen2.bcf: FILETIME 0x01D1495BC20A94E0; metadata load VA 0x80BBD578, uncompressed size 10236, original compressed size 4296.

The initially proposed fixed-container comparison was completed below. Do not substitute NAND-derived duplicates automatically.

## Fixed-container linkage established by direct read-only comparison

Authorized follow-up verified the current `build/Release/Win32/devices/sync_2/EA5T-14D544-BA.sec` SHA256 as `E7603ABF483036A7836901C8F9656AB28E716BC39162E6B10542BE71A2E6FAFF`, matching the historical manifest. Read-only File.OpenRead scanning found a unique first-256-byte .text match for each module. Full contiguous raw .text comparisons then found **zero differing bytes**, including the section padding:

| Module | SEC file offset | PE raw offset | Compared bytes |
|---|---|---|---|
| ipc_ilprot.dll | 0x86DED4 | 0x200 | 0x11800 |
| ipc.dll | 0x898ED4 | 0x200 | 0x10400 |
| IPCMP.dll | 0xA6AED4 | 0x200 | 0x3E00 |

Results: `sec_text_matches.csv`. Temporary read-only scanner source: `ReadOnlyScan.cs`; it was compiled in memory with Add-Type, not committed. No bytes were extracted from the SEC to files, and the SEC was never opened for write.

**Confidence high:** every code byte in the three analyzed .text sections is present unchanged in the named fixed firmware container. Together with directly read PE image bases and fresh/nk file equivalence, this supports a truthful citation of `ford_sync_2, EA5T-14D544-BA.sec, module, VA` for instructions/literals within those .text sections. Preserve the artifact hashes and SEC offsets in this ledger for reproducibility. This comparison does not yet independently authenticate reconstructed import tables or other synthetic PE structures; cite/recheck those separately if a behavior depends on them.
