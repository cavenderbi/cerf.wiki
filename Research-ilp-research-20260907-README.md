> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Ford SYNC 2 ILP evidence pass — 2026-09-07

## Continued work: bounded transport implementation

[Interrupted-packet implementation](Research-ilp-research-20260907-preemption-implementation) records the isolated parser branch and original-guest-backed packet checks, peer routing, and native state-file continuation validation. Packet preservation and receiver idle timing remain separate claims.

[Executable guest validation](Research-ilp-research-20260907-executable-validation) runs original IPCMP ARM code: 1454 prefix checks, 178 preemption schedules, 58 checksum/length cases and 70 encoder-to-receiver cases. It separates packet reconstruction from idle timing and disproves checksum-only completion detection.

[CAB audit](Research-ilp-research-20260907-cab-audit-README) covers all 20 packaged cabinets and two nested cabinets from the Downloads update ZIP. It found Interrogator's VMCU identity-reporting path, but no separately identifiable VMCU firmware payload.

[VMCU identity producer](Research-ilp-research-20260907-vmcu-identity-producer) now traces the diagnostic reads and fallback behavior: F188 supplies the software part number; FDE2 supplies the version. Existing searched captures provide timeouts, not an actual unit identifier.

[UART contract follow-up](Research-ilp-research-20260907-uart-contract-followup) resolves the head receiver's configured idle interval, distinguishes software TX exhaustion from physical wire idle, and records the local VMCU firmware inventory and diagnostic identity leads. The remote VMCU completion threshold remains unproved.

[Partial-receive snapshot report](Research-ilp-research-20260907-rx-state-implementation) records the next isolated branch, `codex/sync2-vmcu-rx-state`, and 796 continuation tests. [Stream evidence](Research-ilp-research-20260907-stream-evidence) now establishes priority/resume semantics and the idle-event integration prerequisite; the host fixture model remains an ignored research artifact.

[Implementation and regression report](Research-ilp-research-20260907-transport-implementation) records the dedicated `codex/sync2-ilp-transport` worktree, reproduced failures, fix and validation. [Transport evidence](Research-ilp-research-20260907-transport-evidence) now resolves the framing/ACK address mismatch; [provenance](Research-ilp-research-20260907-provenance) now verifies complete transport code sections against the fixed SEC container. These supersede the initial pass's unresolved transport code provenance below. The other protocol semantics remain separately classified.

## Initial pass

This is the first reverse-engineering deliverable, not a claim that ILP semantics are complete. It contains verified facts, inspected implementation assumptions, explicit unresolved hypotheses, and prioritized experiments. All new artifacts remain gitignored.

## Start here

- [Protocol ledger](Research-ilp-research-20260907-protocol): message layouts, transport versus transaction IDs, completion statuses, subscription matching, timing and save/restore audit, exact addresses and binary hashes.
- [Signal/descriptor ledger](Research-ilp-research-20260907-signals): audit of b095dd17, a01a3506, b4060dcb, 4649dd69, d93ac314 and stale tip, byte packing, composite delivery, 64-bit limits, and implementation policies.
- [Consumer ledger](Research-ilp-research-20260907-consumers): newly re-decompiled outside-temperature signed conversion, invalid values, change suppression and timeout; climate override suppression; next consumer experiments.
- All 1294 BCF descriptors (local artifact: `all_bcf_descriptors.csv`): exact file offset and raw descriptor per ID. A correct width is not a semantic name, enum, unit, or default.
- Per-revision `width_audit_*.csv`: exhaustive checks including write signals. The 105 width errors in 4649dd69 are all corrected by d93ac314, but the stale implementation still cannot faithfully store its two 64-bit read signals.

## Most consequential results

1. Empty GetSignalsAssoc responses are failures when the requested count is nonzero, not verified default reads (`ipc_ilprot 0xC08DE3A4`).
2. Scalar notification routing normally requires the subscribed TID as well as SID (`0xC08DB2BC`). TID is a separate 16-bit field from transport sequence.
3. Ordinary signal tuples are byte-rounded, little-endian values; BCF bit widths do not describe adjacent wire bitfields (`0xC08DCE54`).
4. Read signals `0x0200009B` and `0x02000217` are 64 bits. The stale uint32 implementation is insufficient, despite the corrected width table.
5. Composite consumers can require multiple values within a queue drain. One indication per group is a candidate delivery strategy; queue locking must establish actual atomicity.
6. Outside-air temperature uses offset encoding and a separate Fahrenheit table. The consumer distinguishes valid data, unchanged refreshes, forced publications, and stale invalidation. No sample data was injected to make UI state look healthy.

## Next experiments in execution order

| Priority | Experiment | Evidence needed / pass criterion | Implementation branch only if warranted |
|---|---|---|---|
| 1 | Match extracted IPC/IPCMP modules to original bundle and resolve address spaces | Hashed module identity, executable framing/checksum/sequence code; no guessed relocation | `codex/sync2-ilp-transport` |
| 2 | Host-only frame boundary/reliability harness | Guest-produced payload boundary, exact checksum/trailer exclusion, duplicate sequence handling; reproduce a failure before fixing | Same isolated transport deliverable |
| 3 | Trace subscriptions and consumer queue locks | Full request modes/TIDs; matching notification accepted; prove composite queue atomicity | Separate subscription deliverable |
| 4 | Trace 64-bit consumers and packers | Distinct high/low words round-trip; consumer encoding and invalid states established | Separate signal-storage deliverable |
| 5 | Reproduce save/restore at partial receive and queued delivery | Same-build interrupted/resumed behavior equals uninterrupted execution, including timeout state | Separate state deliverable |
| 6 | Resolve physical enum/default gaps only after guest paths exhausted | Measured unit evidence with narrowly defined capture needs | No new USB probe without concrete need and authorization |

Branch names above are proposed future names, not created branches. Test/probe artifacts must not be committed. Transport and retained-state changes must not depend on fabricated signal values.

## Workspace and provenance

Observed checkout is `codex/gpu-pr-02-draw-pipeline`, HEAD `38e5d300b460e4a2c6792e895c9d800fb6c001da`, despite handoff saying main alone was retained. Local main is `5bbd4f79d26f66638c73555945504a1d454acf6d`. Reviewed main via `git show`; no branch switching, merging, GPU worktree resurrection, PR changes, or tracked edits occurred. Existing untracked `.claude/settings.local.json` remains untouched.

Existing extracted modules and Ghidra projects were reused. Some same-name DLL copies differ; hashes and project input metadata anchor each claim. Original bundle-to-extraction manifest identity remains unresolved and must be fixed before adding shipped ROM-address citations. Source URLs: none used; the primary evidence is local guest executable/data. Prior prose was used only to find addresses, not to establish facts by repetition. Forbidden Microsoft source trees were not used.

Fresh analysis outputs include `protocol_decomp.txt`, `protocol_builders.txt`, `protocol_data.txt`, `outside_temperature_decomp.txt`, `outside_temperature_data.txt`, and `temperature_timeout_decomp.txt`. Headless logs distinguish failed sandbox Java-loader attempts from successful read-only analyses. No guest runtime or physical measurement is claimed.

NAND/SEC/SD images, navigation provisioning, registry, USB descriptors, guest events, and NavPlugin return values were not changed. There is no implementation or build to report this pass: the concrete deliverable is the source-linked evidence corpus and exhaustive descriptor checks. Further semantics remain active investigation work, not inferred completeness.
