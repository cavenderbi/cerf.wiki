> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_review_20260904/snapshots/main/files/docs/sync2/bt_hci.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Ford SYNC2 Bluetooth - scoping notes

## What exists

`ford_sync2_bt_hci.cpp` emulates just enough of a Broadcom BCM4325-class HCI
controller on UART1 to satisfy the guest driver's bring-up sequence: `HCI_Reset`,
`Read_BD_ADDR`/`Write_BD_ADDR`, the BCM `HCI_DOWNLOAD_MINIDRIVER`/`VS_WriteRAM`/
`VS_LaunchRAM` patchram sequence, and the specific probe set `btd`'s init routine
(`sub_C06A3238`) requires (`Inquiry_Cancel`, `Read_Buffer_Size`, `Read_Page_Timeout`,
`Read_Local_Features`). Grounded via decompiled guest addresses already cited in the
file (`sub_C06A3238`, `sub_C06A3E74`, `sub_C0777xxx` family) plus BlueZ `btdev.c`
reference values for buffer/feature-mask fields.

There is no L2CAP, RFCOMM, SDP, or profile layer (A2DP/HFP) anywhere in CERF -
confirmed via a repo-wide `grep` for those terms, zero hits outside this file's own
scope. Pairing, hands-free calling, and Bluetooth audio streaming are all
unimplemented.

## CORRECTED this session: the driver was never dead - the 90s test window was too short

**This section previously claimed the driver "never starts in a stock boot" and
proposed a lazy-start-via-UI hypothesis. That was wrong, and is retracted below with
the evidence that overturned it - kept in full per this project's documentation
discipline, not deleted.**

A 90-second boot genuinely shows zero HCI traffic. But device bring-up on this ROM
does not complete until much later: a `GetProcAddress` trace (reusing the
already-verified `0x4005B62C` hook from a prior session, see `docs/sync2/
navigation_ui.md`) shows the Device Manager activating a large batch of
`<Prefix>_Init`/`_PreDeinit`/`_Deinit` stream drivers starting around **t+118s**,
including `BTA_Init` (t+121.5s), `BTM_Init` (t+124.1s), `BTP_Init` (t+121.4s),
`HFP_Init` (t+123.9s), `OPP_Init` (t+123.8s) - the actual Bluetooth profile stack.

A follow-up **180-second** boot confirms it directly on the `[BT]` UART channel:

```plaintext
[t+124.977915s] [BT] HCI_RESET -> Command Complete
[t+124.999317s] [BT] HCI_DOWNLOAD_MINIDRIVER -> CC + launch announcement
[t+124.999732s] [BT] patchram cmd #1 (op 0xFC4C) -> CC
[t+125.054074s] [BT] Read_BD_ADDR -> Command Complete
[t+125.090358s] [BT] Write_BD_ADDR -> CC (address stored)
[t+125.172554s] [BT] Inquiry_Cancel -> CC status=0x0C (Command Disallowed)
[t+125.173274s] [BT] Read_Buffer_Size -> CC (ACL 192 x1, SCO 72 x1)
[t+125.173790s] [BT] Read_Page_Timeout -> CC (0x2000)
[t+125.174270s] [BT] Read_Local_Features -> CC (BR/EDR 2.1 mask)
```

**The entire bring-up sequence in `ford_sync2_bt_hci.cpp` fires and succeeds cleanly
once given enough boot time.** It is not dead code, was never gated behind a UI
trigger, and needed no fix. The only thing wrong was the test window used to check
it. **Any future boot-based test of this board's driver bring-up needs at least
~130s, not the 60-90s used by default elsewhere in this session's other threads** -
this likely affects the validity of quick negative results found the same way in
other investigations (camera I2C, navigation) and should be re-checked before
trusting a "never fires" conclusion from a short boot.

The missing-protocol-layer facts above (no L2CAP/RFCOMM/SDP/A2DP/HFP application
logic) remain accurate and unaffected by this correction - those genuinely don't
exist in CERF regardless of boot length.
