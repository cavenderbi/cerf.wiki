> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/ilp_research_20260907/uart_contract_followup.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# UART completion contract follow-up — 2026-09-07

## Result

The head-unit receive configuration is now resolved from matching IPCMP code plus extracted registry values: requested 250000 baud, 8N1, and ICD=1 (idle longer than eight frames with RX FIFO empty). The nominal eight-frame duration is 320 microseconds. This is NOT evidence that the off-chip VMCU uses the same threshold. No production change or hardware probe was performed.

## Code and data evidence

IPCMP.dll identity and complete executable-section match to EA5T-14D544-BA.sec are recorded in provenance.md. Existing full decompilation ipcmp_all.txt was inspected directly; literal-pool words and configuration strings were independently read from the PE with Python struct using section RVA-to-file mapping.

- C0E211D0 reads required configuration names through the UNICODE_STRING table C0E21164 (pointer at C0E21434): imx31BaseAddress, iMX31IntLine, iMx31BaudRate. Adapter offsets +8/+12/+16 retain them.
- C0E21A6C passes those values to C0E2355C, which passes them to C0E222C4. The UART object stores base at +0 and baud at +4; C0E22388 configures it.
- C0E22388 writes UCR1=0x600, UCR2=0x402E, UCR3=4, UCR4=0x8000, UFCR=0x4290. Tool decoding: ICD=1; WS=1, PREN=0, STPB=0; IRTS=1 (transmitter ignores external RTS); RXTL=16, TXTL=16, RFDIV=5 (divide by one). UCR1 RXDMAEN/TXDMAEN are clear; the inspected service path writes UTXD directly.
- C0E22388 and C0E2249C compute UBIR=(baud*480000/24000000)-1, UBMR=29999. The literal words at C0E22498/C0E224F8 both equal 24000000. At requested 250000 baud this yields UBIR=4999. Clock accuracy/current clock-tree state was not measured; 250000 is the requested setting, not a physical measurement.
- C0E236A0 contains C0E229B0 (RX callback); C0E236A4 contains C0E22C40 (TX generator), confirming callback wiring.

Extracted Registry/boot.hv SHA256 5b27a5def7a44231d295bbbc01c6d1b66e5e43b66605be175793519dfd12611d: IPCMP key file offset 0x6294, child Parms 0x6380; iMx31BaudRate value entry 0x648C=250000, imx31BaseAddress entry 0x63A8=0x73FC0000, iMX31IntLine entry 0x63E4=32. Registry/default.hv SHA256 d22389a7e7742b04c70edb68c81e2e3c212bafea2c65444ff1a3327f495379e3 agrees: IPCMP 0x10A1C, Parms 0x10B08, baud entry 0x10C14, base 0x10B30, interrupt 0x10B6C. Values were read using existing HvFile in tmp/hv_patch.py with bytecode disabled; no mutation method was called.

Provenance limitation: a read-only exact-byte search for each entire extracted hive in the fixed SEC found no match. These registry values are confirmed in the local extraction, but do not yet have the independent complete-section linkage established for IPCMP executable code. Compression/container representation may explain the absence; this was not proved. Do not elevate this to a measured physical-unit configuration.

## Sender completion is not wire idle

C0E2213C loops while UTS.TXFULL is clear, calls the TX generator, and writes each returned byte to UTXD. A zero generator result clears UCR1.TRDYEN and returns. Otherwise it enables TRDYEN and continues filling the FIFO. It does not wait for USR2.TXDC before returning and does not manufacture a second delimiter.

C0E23130 queues a packet then calls C0E224FC, which calls C0E237EC to signal the service event. Thus a later enqueue can restart service. Neither return from one MMIO write nor clearing TRDYEN proves a physical idle interval: bytes may remain in FIFO/shift register, and later writes may follow before they drain. CERF's current instantaneous OnGuestTx interface loses that timing information. Treating interrupt-disable as immediate remote idle would be an unsupported shortcut.

## Manual verification

MCIMX51RM Rev.1 Table59-8 (PDF2764): ICD=01 means idle for more than eight frames. Table59-9 (PDF2766) confirms parity, word length, stop bits and IRTS; newly rendered uart_word_format_bits.png was visually inspected. Table59-12 confirms RFDIV=101 divides by one. Section59.4.5.1 (PDF2794), visually inspected earlier, also requires RX FIFO empty. Extracted relevant text is uart_config_manual.txt. Arithmetic performed in Python: ten serial bits per 8N1 frame /250000 =40 microseconds; eight frames=320 microseconds. This is the head receiver's nominal threshold, not its total software dispatch latency or the VMCU threshold.

## Local firmware inventory and next leads

vmcu_inventory.txt enumerates file counts/extensions and name-based candidates in twelve existing extraction trees. No named VMCU/VBF/S-record/hex image was found there. Repository-wide extension search found no VBF/S-record image; one EA5T-14F657-AG.cab exists in tmp/sync2_pr_stack/analysis. No assertion is made about unidentified embedded payloads, compressed data, or other disks. Hundreds of generic .bin files in extraction trees include section dumps, so absence of a filename is not proof of absence of firmware.

ASCII/UTF-16 string scans of DLL/EXE files in fresh_extract2 and fresh_extract3 are saved in vmcu_string_leads.json with hashes and file offsets. They found no explicit VBF filename or MCU firmware/flash string, but found concrete identity consumers:

- BezelDiagnostics.dll: file offsets 0x56F0/0x577C reference OutboundDIDs.VMCUVersion; 0x5960/0x59D4 reference VMCUSoftwarePN.
- VNIDiagSvc.dll: 0x63BC/0x63F0 reference VMCUVersion; 0x6538/0x6570 reference VMCUSoftwarePN.

These are string leads, not yet decompiled data producers or actual returned version/part-number values. They give a targeted path to identifying the correct companion firmware: trace the diagnostic value producer and check existing unit records for its actual version/part number, then locate that exact firmware payload. Generic head-unit updater names do not establish a VMCU image.

If matching VMCU firmware cannot be obtained, a passive timestamped capture of both internal UART directions remains the next empirical route. Isolated final packets and preemption/resume sequences would constrain completion behavior. Response delay includes processing latency and alone does not reveal an exact idle threshold. Controlled gap testing is a separate experiment if passive traffic cannot discriminate the rule. No USB probe, serial connection, device write, guest boot, or new capture was attempted.
