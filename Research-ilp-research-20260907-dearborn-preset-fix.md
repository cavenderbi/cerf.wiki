> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/dearborn_preset_fix.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Dearborn GPS preset correction — 2026-09-09

The existing preset encodes 42.3223, -83.2158, about 884 metres from the historic Ford Glass House. It also supplies compass SID 0x0C=3 (SE), independently of heading SID 0x15=18000 (180 degrees). This explains a Dearborn location away from the building and inconsistent compass/heading outputs.

The isolated `codex/sync2-gps-dearborn` branch starts at cd0efc96. Two tracked files change: the vehicle widget preset and its GPS documentation. Latitude minutes/fraction become 18/9246; longitude minutes/fraction become 12/6264. The encoded point is 42.31541, -83.21044. Compass becomes 4 (S). Numeric heading stays 18000. The menu explicitly names the historic Glass House and south. Re-selecting the preset is necessary for an existing saved state, whose stored signal values are otherwise preserved.

## Evidence

- Public OpenStreetMap API way 59150914, downloaded to `ford_glass_house_osm.xml`: building name Ford World Headquarters, address 1 American Road, Dearborn. `check_dearborn_coordinates.py` independently verifies that the selected point is inside this building footprint and the previous point is outside. `dearborn_coordinates_result.json` records the coordinate decomposition and 883.837645 m separation. The intended landmark is the historic headquarters, not the replacement campus announced by Ford in 2025. Sources: https://api.openstreetmap.org/api/0.6/way/59150914/full and https://www.fromtheroad.ford.com/us/en/articles/2025/key-facts-new-ford-world-headquarters . Map data © OpenStreetMap contributors.
- Original VNIGeneralSvc.dll C1598F60 builds signed degree/minute position; C1598504 builds tracking, including heading and the separate compass byte. Existing decompilations are `gps_probe_consumers.txt` and `gps_tracking_probe_consumer.txt`.
- Original GPS.dll 0x414C3B54 converts the position record to decimal degrees. Function 414C3E28 copies tracking byte21 to the UI compass field; 414C3ED0 indexes the eight-pointer table at 414C81C8. Literal extraction proves N/NE/E/SE/S/SW/W/NW for values 0 through 7. See `gps_ui_decomp.txt` and `gps_ui_literal_evidence.txt`. SHA256 10dcc10fba1c7053c121c2e728355b6546d081856c2f00efe84567f444800e14.

## Validation

`check_dearborn_guest.py` reads the production preset and executes the original ARM code for both VNIGeneralSvc publishers, then the GPS UI position converter and compass record/formatter. COREDLL forwarded arithmetic exports are resolved to original FPCRT implementations, with VFP enabled in Unicorn. Synthetic inputs replace the queue, and hooks replace logging/EVM wrappers and capture the selected `%s` string at printf. No publisher conversion or compass table lookup is replaced with a host implementation.

Result: position status0, latitude42.31541001001994, longitude-83.21043999989827, heading exactly180.0, compass4 and text S. Source timestamp12345678 is retained. All eight compass inputs select the expected strings. `dearborn_guest_result.json` records module hashes and zero failures. All24 preset values fit the original BCF-derived catalogue widths. The original preset fails the corrected-position assertion, returning42.32229998906453,-83.21579999923706 (`dearborn_old_preset_failure.log`).

Harness setup first attempted to execute forwarded export strings as instructions; resolving COREDLL forwarders to FPCRT corrected that setup. FPCRT then required VFP enabled for its real arithmetic instructions. Those were harness corrections, not emulator production changes.

Build validation is recorded in `dearborn_build.log`. The initial isolated invocation disabled manifest integration and could not resolve the existing nlohmann include path. The final invocation keeps manifest integration enabled, disables only package installation, and uses the previously verified existing dependency directory. No dependency was downloaded or production build configuration edited.

These are original-function tests, not a complete guest boot or an observed live navigation-map update. No guest binary, snapshot, NAND/SEC/SD image, registry, USB media, or GPU implementation was changed. No tests or research artifacts are committed.

Final validation: isolated Release/Win32 production build completed with exit 0 at local 2026-09-09 19:16:17; cerf.exe is 8420352 bytes. Committed as 0561c8ce22a1efa7bb8f649e985de052af6dacf5 on codex/sync2-gps-dearborn; its worktree is clean. Root sync2-ilp-signals remains cd0efc96 and retains only its pre-existing local changes.
