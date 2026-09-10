> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/vmcu_identity_producer.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# VMCU identity producer — 2026-09-07

## Established path

Read-only Ghidra inspection of existing vni_proj identifies VNIDiagSvc.dll C155FD04 as the producer of the OutboundDIDs VMCU identity values. Project input path, base, hash and section sizes are in vmcu_diag_identity.txt. The SHA256 agrees with the scanned fresh_extract3 file. Decompiled bodies are in vmcu_diag_refs.txt, vmcu_diag_readers.txt and vmcu_diag_transport.txt. These replace the earlier string-only leads.

| Published value | Diagnostic ID | Request payload | Successful response interpretation |
|---|---|---|---|
| OutboundDIDs.VMCUSoftwarePN | F188 | 22 F1 88 | Positive prefix 62 F1 88; following bytes widened individually to UTF-16, terminated; caller requires nonempty string |
| OutboundDIDs.VMCUVersion | FDE2 | 22 FD E2 | Positive prefix 62 FD E2; caller requires at least four data bytes, then formats the first three with `%x.%x.%x` |

These are application diagnostic payloads, not complete UART packets or a proven physical CAN address. No request was transmitted. The version is formatted in hexadecimal components; do not interpret the displayed components as decimal or treat the fourth required byte as a fourth displayed component.

## Exact helpers and checks

- C155F804 builds a three-byte request: 0x22, high DID byte, low DID byte. WSASend transmits it. WSARecvFrom accepts a response with length greater than three, service byte 0x62, and both DID bytes matching. It copies at most the supplied capacity after the three-byte prefix and returns the copied length. A response starting 0x7F takes the failure path; other unmatched responses are skipped while receiving continues. Socket receive failure also fails. This is inspected guest behavior, not a claim of complete standards conformance.
- C155FB18 requests at most buffer-character-count minus one bytes through C155F804, widens each byte into the caller's ushort buffer, and terminates it. C155FD04 passes capacity 0x40 for part-number strings.
- In C155FD04, F188 success publishes through DPSetValueString using pointer literal C15603B0 -> C1557338 (`OutboundDIDs.VMCUSoftwarePN`). FDE2 uses C1560394 -> C15571BC (`OutboundDIDs.VMCUVersion`), with format literal C15603A0 -> C1557260 (`%x.%x.%x`). Constants were independently resolved with Python struct against PE section mappings.
- C155FD04 opens the transport using VNI_OpenDiagnosticTP. VNILib.dll export 43391E14 creates WSASocketW(0x21,4,3,...) and sets send/receive timeouts. C155FD04 binds/connects ten-byte custom socket addresses and changes a transport socket option. Do not infer a physical CAN identifier from those fields without the socket-provider address decoder.

## Failed reads can look like identity values

C155FD04 falls back to DPGetValueString when a read fails or the part string is empty. If DPGetValueString returns 2, it writes a placeholder; otherwise it leaves the prior namespace value alone. The inspected code does not independently establish the symbolic meaning of status 2.

Pointer C15603A8 -> C15574A0 is `XXXX-YYYYYY-ZZ`; C1560398 -> C15571B0 is `0.0.0`. Thus neither placeholder is measured identity, and an existing namespace value can survive a failed current read. Success diagnostic messages are stronger evidence than a bare cached value. No placeholder was added to CERF.

## Existing capture search

The searched tmp .log/.txt/.json corpus contained no successful `VMCU Version =`, `VMCU S/W Part Number =`, `NSVAL_OutboundDID_VMCU`, or `VMCUSoftwarePN` result outside this research directory. The empty search output is vmcu_identity_existing_hits.txt. Worktree/analysis copies were excluded from that search. Three existing physical-probe return directories were separately searched for identity fields; they contained GPU capture material and no identity result. Incidental F188/FDE2 substrings in SHA256 hashes are not diagnostic evidence.

Existing emulator logs instead reproduce failed reads, for example aebisect_98b3ab77_200s.log:6365 reports `readDID(0xF188): NO MORE RESPONSES. Sts[10060]`; line8837 reports the corresponding FDE2 failure. File vmcu_usb_probe_1786961811.log was checked and its header identifies a CERF emulator run; its filename does not make it physical evidence.

Current root FordSync2VmcuDiagChannel handles TP_SEND with a send-completion response and does not synthesize the requested diagnostic identity payload. This is consistent with timeouts but is not a controlled before/after reproduction for those historical builds. Booting the emulator again cannot reveal an unmodelled physical unit's firmware identity.

## Provenance limits

VNIDiagSvc SHA256 52e9dfb525311c2b8c33cc03f914bafef03b62bfb385357117718f5b165a13eb; VNILib SHA256 d03845c66f7bf18e928d3692ab21c5e03d5b00c609707b791568c8b8761ac4e9. Both existing Ghidra projects identify their fresh_extract3 input files with matching hashes.

Read-only exact searches for complete .text raw sections of VNIDiagSvc, VNILib and BezelDiagnostics in the fixed SEC did not find a contiguous match (vmcu_diag_sec_matches.json). Unlike the earlier matching transport code, these modules have not gained complete SEC code-section linkage in this pass. Compression or extraction transformations are possible explanations, not established facts. This report is anchored to the named extracted binaries and matching project hashes; no new production ROM citation is justified by this pass.

## Next concrete input

Obtain the actual unit's VMCU software part number and version from an existing diagnostic report or its diagnostic display, ideally corroborated by a successful F188/FDE2 read. This is a much narrower prerequisite than an internal-UART hardware capture. BezelDiagnostics has references to displaying these fields, but the exact button/menu path was not established here. Do not give an invented service-menu sequence.

Use the real part number/version to locate matching companion firmware; then inspect its receiver's delimiter/idle handling. The identities alone do not prove a timing threshold. If firmware cannot be obtained, passive bidirectional internal UART capture remains the empirical route. No new USB probe, diagnostic request, hardware operation, image write, production edit, build, or commit occurred. All new artifacts remain ignored under tmp.
