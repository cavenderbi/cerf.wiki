> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/cab_audit/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# EA5T-14D544-BA CAB audit — 2026-09-07

## Result

Inspected all 20 CABs found in the outer update ZIP and its nested ZIPs, plus two nested CABs embedded in SafeMode. No separately identifiable VMCU firmware payload was found. A useful identity-reporting component was found: BT4T-14D546-EE contains Interrogator.dll, which collects VMCU information for XML output. No installer or guest component was executed.

Archive source: C:/Users/brand/Downloads/EA5T-14D544-BA.zip. Each CAB's complete source chain, SHA256, size, extracted directory and file inventory is in inventory.json; nested_cabs.json covers the two additional cabinets. 7-Zip listing and extraction succeeded for every CAB. Member paths were checked for absolute paths, traversal, drive prefixes and colons before extraction into this ignored directory. Compressed names are preserved; renamed destination clues come from each cabinet's MSCE metadata. Payloads were inspected as data only.

## Contents

- BT4T-14D546-EE: Interrogator reporting DLL.
- AKB/HB/LB/NB: PopupDLL plus graphics, popup configuration and SQLite UI data.
- InstallPluginFixer: AppCAB helper and installation_swupdatepatch.dll.
- PrepPKS: CloseVCA helper.
- BT4T-14D546-FB: DPSFix helper.
- AHB/AJB: SaveNavFavs/RestoreNavFavs helpers.
- ADB: ULDRUpdate.dll and a 17,459,388-byte payload named uldr_eol.sec by installer metadata, stored as uldr_eol.002. Strings include IPL loader messages and head-unit ULDR update routines. This identifies it as a head-unit loader image, not a discovered VMCU firmware image.
- AEB/AGB: UpdatePreparer/UpdatePostProcessor helpers.
- AFB: SafeMode plus nested USBRemoved and AlreadyCurrentVersion CABs. Both nested cabinets contain PopupDLL/UI assets and configuration; neither yielded VMCU/firmware/VBF/S-record/hex string hits.
- BE/DF/14F496-AE/14F497-AE/14F657-AG/14F496-VE: AppCAB installers for the separately inventoried application/resource data.

installer_metadata.txt records the readable setup settings and raw MSCE metadata strings. Per-payload ASCII/UTF-16 string dumps and firmware_string_hits.json preserve offsets. This was inventory, metadata and string inspection plus targeted Interrogator decompilation; it is not proof against an unidentified embedded or compressed blob in every executable. ULDR was not flashed or booted. No registry/navigation settings were applied.

## Interrogator evidence

File INTERR~1.999 in CAB SHA256 e2764d4b943b53c9... is a PE DLL identified by its export metadata as Interrogator.dll. Full SHA256, project path and image base are in interrogator_identity.txt. The new isolated Ghidra project analyzed only this copied CAB member. Decompiled outputs: interrogator_refs.txt, interrogator_install.txt and interrogator_paths.txt.

- Function 10008A30 gets `VMCUSoftwarePN` from `Software\\Ford\\DataManager\\gns\\OutboundDIDs` using helper 100086A0. Literal pointers 10008BBC -> 10003920 and 10008BC0 -> 10003BEC were resolved directly from PE bytes. This is the cached diagnostic value already traced in vmcu_identity_producer.md, not an independent measurement.
- Function 100076BC opens `IBD0:` (pointer 100078CC -> 10001D6C), submits selector 0xD2 to control 0x228008 with a 64-byte output buffer, and treats the result as a byte string. The string reference labels this the VMCU version getter. The routine does not visibly test the control call's return before emitting its success log, so that message alone must not be treated as proof of valid data. The lower IBD handler and selector semantics were not decompiled here.
- The DLL includes XML labels `VMCUFordPartNumber` and `Version`. It also contains `ENG_VMCU_9.30` and `ENG_MGM_VMCU_9.5.0`; these are static strings, not evidence that either version is installed on the user's unit.
- Install_Exit at 10006290 builds report paths, calls the report generator via 10005EF4, copies the resulting temporary XML and removes the temporary file. 10005B20 starts with `\\Logfile.xml` and attempts a temporary filename using prefix `MGM`. Filename construction at 10005EF4 starts with `Sync_`; Install_Exit appends `.xml`. `SyncMyRide` is present in initialization references, but the full destination-selection initialization was not traced, so no exact universal USB pathname is claimed.

## Existing report search

Read-only searches in Downloads, E:/Probes, available G:/, D:/syncextpack and D:/tmp did not find a matching VMCU XML report or MsgLog copy. The sole SyncApps.xml filename match was an application resource, not an Interrogator report. No fresh report was generated and no new USB probe was prepared.

The result provides another possible source for the actual unit identity: an existing `Sync_*.xml` update report. It does not resolve the VMCU serial-idle contract or identify a matching VMCU firmware image. The user need not re-run the update to support this audit.
