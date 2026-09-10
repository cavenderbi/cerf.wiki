> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/stream_state_contract.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# IPCMP stream state contract and integration review — 2026-09-07

Independent read-only architecture review. Read `CLAUDE.md`, relevant rules/style, `agent_docs/hibernation.md`, UART endpoint/base implementation, VMCU peer, Bluetooth HCI peer, StateReader/Writer, hibernation walk, reset service, and existing plain device classes. No tracked edits or guest-image access.

## Exact integration seam

- `cerf/socs/imx51/imx51_uart2.h`: Imx51Uart2 inherits FreescaleUartBase.
- `cerf/socs/freescale_uart_impl.h:58`: SaveState writes ctrl_ then calls endpoint_->SaveState(w). Restore at line 62 mirrors it. No separate endpoint registration in hibernation is required.
- `cerf/socs/uart_endpoint.h:21`: virtual endpoint Save/Restore seam already exists.
- `FordSync2VmcuPeer::OnReady`: resolves UART2 and AttachEndpoint(this). `OnGuestTx` is invoked by UART EmitTx, whether guest UTXD or SDMA TX. It runs on the guest/JIT thread.
- Existing peer Save/Restore writes link state, peer_tid, three TX sequence fields, PM pushed flag, then diagnostic-channel state. Add stream owner Save/Restore symmetrically at one stable point. Do not introduce another hibernation section or register a duplicate endpoint.
- `Hibernation::Save` pauses JIT and holds EmulationFreeze::SnapshotSection. Restore does likewise, iterates registered peripherals and afterward calls PostRestore. A parser mutated only from JIT TX has no worker and needs no new mutex or WorkerSection.

## What belongs in the snapshot

Active partially encoded frame bytes, suspended partially encoded frame bytes, whether a delimiter was seen/pending, discard/overflow mode, and any other persistent state that changes interpretation of the next input byte must survive a full restore. If state tracks literal bytes remaining or RLE zero runs incrementally, preserve those too. If decoding is deferred until complete frame, those derived cursors need not exist or be saved.

Use explicit uint8 flags/enums and uint32 length prefixes followed by WriteBytes for vectors, with identical reads/order. Bound restored lengths before allocation to the parser's own maximum, following local runtime-error handling for invalid state. Read failure must not manufacture valid output. Vector capacity, temporary checksum accumulation, local decoded-output scratch, host pointers, and callbacks are not serialized. A completed output immediately routed synchronously within OnGuestTx is not a pending output queue and adds no persistent state.

The hibernation guide's exclusion of TX-line accumulators concerns host logging machinery. This parser is guest protocol state, not a console line buffer: losing a suspended frame changes received transactions. Strong local precedent: `ford_sync2_bt_hci.cpp:151` serializes mid-command byte array and count specifically to resume handshake correctly. The peer's current comment calling tx_frame_ transient must not carry over to a stateful preempt/resume codec.

The contract is same-build exact mirroring only. Do not add schema versions, old-layout migration, or table-reorder compatibility machinery. Do not claim that a parser-only round-trip proves the whole machine snapshot.

## Minimal ownership recommendation

A dedicated plain `FordSync2IpcmpStream` value member with own cpp/h and own parser fields is a reasonable bounded responsibility: byte feed → optional complete validated packet, plus Save/Restore. Keep routing, ACK generation, UART injection, channel services, and all VMCU transaction state in FordSync2VmcuPeer. Parser should not take emulator/service pointers or invent a reusable codec interface/factory. Caller owns transient completed-packet output; no callback storage is needed if one completed frame can be returned per byte.

This is a distinct state owner, not a second cpp containing methods of FordSync2VmcuPeer. Repository forbids spreading one service across sidecar cpp files merely to pass 500 lines. Concrete plain state-owning precedent exists: `cerf/boards/odo_arm720/p2_fpga_serial.{h,cpp}` owns registers and Save/Restore; `cerf/peripherals/ps2_mouse/ps2_mouse.{h,cpp}` is a non-Service sub-device. If parser requires access to other services, revisit service ownership rather than passing those dependencies through helper arguments.

## Reset/lifecycle boundaries

UartEndpoint exposes no Reset or PostRestore hook. FreescaleUartBase presently does not register a reset listener, and peer has no OnShutdown/reset handler. Existing CPU reset listener mechanism is `cerf/socs/guest_cpu_reset.h` RegisterResetListener, registered during OnReady and invoked at delivery on JIT thread. This capability does not itself prove APIM CPU reset resets the companion VMCU or serial stream. Do not add such a reset coupling without guest/hardware evidence. Default construction supplies cold parser state; full Restore loads exact parser state; protocol reset/resync controls belong to the verified stream FSM.

The parser owns no IRQ line; Restore should not emit an ACK, reroute a completed packet, or inject UART bytes. No PostRestore is needed for parser state alone. UART reattachment is host wiring from OnReady, not a serialized pointer.

## Meaningful image-free verification

Use the actual parser translation unit and actual StateWriter/StateReader if practical (Windows-native compiler is available), with small temporary files under tmp/ilp_research_20260907. Writer.Commit is required; writer/reader scope must close handles before replacing files. Linking state_stream.cpp requires its logging symbols; use the already established test shim approach if needed, but do not claim shim storage proves native file I/O.

For each short stream in a corpus, at every byte boundary:

1. Feed prefix into reference parser, save its state.
2. Restore a fresh parser from that state and independently restore an already-dirtied parser, ensuring restore overwrites stale flags/buffers.
3. Feed identical suffix to each and compare all completed packets and final serialized state with uninterrupted execution.
4. Require reader/writer Ok and exact byte count consumed. No output may occur during Restore itself.

Corpus should include an incomplete literal run, zeros run, first delimiter awaiting next byte, valid ordinary frame, malformed/discard state, overflow discard, suspended low-priority frame with incomplete high-priority frame, high-priority completion awaiting low resume marker, resume marker, and invalid resynchronization sequences. Include one long batch to cover the previous truncation regression. For long corpus use strategically chosen split points rather than quadratic all-offset runs. Feed bytes through peer harness too to compare ACK count/order and dispatched payloads with uninterrupted run.

This proves same-build parser continuation without touching guest images. Actual-device save/restore remains a separate integration test required before claiming whole-device hibernation correctness.

## Separate existing UART limitation

FreescaleUartBase holds rx_fifo_ but currently saves only ctrl_ and endpoint state, and provides no PostRestore IRQ re-drive. This is a pre-existing gap for a queued non-SDMA receive path. It is outside parser ownership: adding parser serialization does not repair nor worsen that gap. Parent was notified. Do not use an isolated parser harness to claim that queued UART replies survive full-machine save/restore.
