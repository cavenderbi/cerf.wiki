> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_signal_semantics.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Ford SYNC 2 - ILP vehicle-signal semantics (derived)

Derived from the ROM by RE. Every row is SigID -> MsgID -> Climate state-struct
offset -> published property name.

**The map is runtime-confirmed.** The guest's own ActionScript trace
`ClimateUserData: enumerateProperties` dumps all 93 climate properties with live
values into NKDBG on every boot; 76 of them match the names derived here exactly,
including `Front_Left_Temp_Setpt`, `Front_Rt_Temp_Setpt`, `LHS_Temp_Display` and
`RHS_Temp_Display`. Grep a CERF log for `ClimateUserData: \[` to re-check.

## Derivation chain

- SigID -> MsgID: `VNIClimateSvc.dll` CGEAThread `sub_C15366B0` (and the EATC /
  CGEA 1.3 run methods) register listeners as `(obj, vtable, ctx, SigID, MsgID, ...)`.
  **`sub_C15366B0` uses TWO helpers**: `sub_C153C0E0` 45 times and `sub_C153A114`
  twice (`0x020001DA`/MsgID 1015 and `0x020001DB`/MsgID 1016). A sweep that matches
  only the first helper silently loses those two - it did once here.
- MsgID -> state offset: `FEClimate.dll` `sub_40EB7C28` switches on MsgID and stores
  the value at `*(param_1 + 0x50) + N`.
- state offset -> property name: `FEClimate.dll` `sub_40EB9930` publishes each named
  property from `*(this + 0xa0) + N`.
- The two bases are the SAME struct: the switch is called with an interior pointer
  `this + 0x50` (proved by `FUN_40eb6c5c(param_1 + -0x50)`, where `FUN_40eb6c5c`
  reads `*(param_1 + 0xa8)` and is called elsewhere with the object base).
- Widths: `Windows\SyncGen2.bcf` (BLBF v9) section 5 descriptor array,
  entry `(SigID - 0x02000000)`, `(u16 @ +2) >> 10`, plus 1.

## Climate signal map

| MsgID | SigID | state | property |
|---|---|---|---|
| 1000 | `0x020001B9` | +1 | RrDefrost_HtdMirrorReq |
| 1001 | `0x020001BA` | +2 | MultipleButtonPressReq |
| 1002 | `0x020001BB` | +3 | Rear_Right_Temp_Setpt |
| 1003 | `0x020001BC` | +4 | Rear_Left_Temp_Setpt |
| 1004 | `0x020001BD` | +5 | Front_Rt_Temp_Setpt (= RHS_Temp_Display) |
| 1005 | `0x020001BE` | +6 | Front_Left_Temp_Setpt (= LHS_Temp_Display) |
| 1006 | `0x020001BF` | +7 | Rear_Control_Status |
| 1007 | `0x020001C0` | +8 | Rear_System_Mode_Req |
| 1008 | `0x020001C1` | +9 | AC_Request |
| 1009 | `0x020001C2` | +10 | Recirc_Request |
| 1010 | `0x020001C3` | +11 | Overriding_ModeReq |
| 1011 | `0x020001C4` | +12 | Forced_Recirc_Req |
| 1012 | `0x020001C5` | +13 | Windshield_ModeRequest |
| 1013 | `0x020001C6` | +14 | Floor_Mode_Request |
| 1014 | `0x020001C7` | +15 | Panel_Mode_Request |
| 1015 | `0x020001DA` | +44 | _(override of Front_Rear_Blower_Req)_ |
| 1016 | `0x020001DB` | +6 | _(override of Front_Left_Temp_Setpt)_ |
| 1017 | `0x020001E6` | +16 | PasRrCondSeatSftBttnSt |
| 1018 | `0x020001E7` | +17 | DrvRrCondSeatSftBttnSt |
| 1019 | `0x020001E8` | +18 | PasFrCondSeatSftBtnStt |
| 1020 | `0x020001E9` | +19 | DrvFrCondSeatSftBtnStt |
| 1021 | `0x020001EB` | +21 | Rear_Defrost_Soft_Bttn_Stt |
| 1022 | `0x020001EC` | +22 | MyTemp_Soft_Bttn_State |
| 1023 | `0x020001ED` | +23 | Recirc_Soft_Button_State |
| 1024 | `0x020001EE` | +24 | Max_AC_Soft_Button_State |
| 1025 | `0x020001EF` | +25 | Rear_Heat_Bars_Displayed |
| 1026 | `0x020001F0` | +26 | RearPowerButtonState |
| 1027 | `0x020001F1` | +27 | Rear_Fan_Bars_Displayed |
| 1030 | `0x020001F4` | +30 | AC_Sft_Button_State |
| 1031 | `0x020001F5` | +31 | Rear_Neutral_Bar_Displayed |
| 1032 | `0x020001F6` | +32 | RearCoolBarsDisplayed |
| 1033 | `0x020001F7` | +33 | Dual_Button_State |
| 1034 | `0x020001F8` | +34 | Front_AUTO_Soft_Btn_Stt |
| 1035 | `0x020001F9` | +35 | Front_Power_Soft_Btn_State |
| 1036 | `0x020001FA` | +36 | Front_Defrost_Soft_Btn_Stt |
| 1037 | `0x020001FB` | +37 | Front_AUTO_FAN_State |
| 1038 | `0x020001FC` | +38 | Front_AUTO_MODE_State |
| 1039 | `0x020001FD` | +39 | CC_Bar_Sft_Btn_FlrWs_State |
| 1040 | `0x020001FE` | +40 | CC_Bar_Sft_Btn_Floor_State |
| 1041 | `0x020001FF` | +41 | CC_Bar_Sft_Btn_PnFlr_State |
| 1042 | `0x02000200` | +42 | CC_Bar_Sft_Btn_Pnl_State |
| 1043 | `0x02000201` | +43 | Rear_Sft_Control_Stat |
| 1044 | `0x020001EA` | +20 | HtdStrWhl_SftBtt_Stt |
| 1046 | `0x020001C8` | +44 | Front_Rear_Blower_Req |
| 2000 | `0x0200010E` | +45 | AirToFloorMode |
| 2001 | `0x0200010F` | +46 | AirToPanelMode |
| 2002 | `0x02000110` | +47 | AirToScreenMode |
| 2004 | `0x02000115` | +48 | _(string-published)_ |
| 2005 | `0x02000108` | +49 | BlowerSpeed |
| 2006 | `0x02000230` | +50 | BlowerSpeedMAX |
| 2007 | `0x02000231` | +51 | BlowerSpeedMIN |
| 2008 | `0x02000114` | +52 | DefrostMode |
| 2010 | `0x02000105` | +63 | bAirToFloorModeChanged |
| 2014 | `0x02000116` | +57 | SystemMode |
| 2017 | `0x02000111` | +53 | ECOMode |
| 2018 | `0x02000107` | +54 | HeatingStatus |
| 2019 | `0x0200010D` | +55 | MonoMode |
| 2025 | `0x02000113` | +56 | RecircMode |
| 2026 | `0x02000112` | +57 | SystemMode |
| 2027 | `0x02000109` | +58 | _(string-published)_ |
| 2028 | `0x0200010A` | +59 | _(string-published)_ |
| 2029 | `0x0200022E` | +60 | TempRangeOffset |
| 2030 | `0x0200022F` | +61 | TempRangeStart |
| 2033 | `0x02000234` | +62 | EATC_MAXACMode |
| 93000 | `0x0200038C` | +72 | Max_Defrost |
| 93001 | `0x02000388` | +73 | Rear_Defrost |
| 93002 | `0x0200039C` | +74 | AC |
| 93003 | `0x02000387` | +75 | Recirc |
| 93004 | `0x02000395` | +76 | Front_AUTO |
| 93005 | `0x02000394` | +91 | Front_AUTO_Label |
| 93006 | `0x02000399` | +77 | Dual |
| 93007 | `0x0200038D` | +78 | Max_AC |
| 93008 | `0x02000393` | +79 | Front_Power |
| 93009 | `0x0200038B` | +80 | MyTemp |
| 93011 | `0x02000392` | +81 | Heated_Front_Windshield |
| 93012 | `0x02000384` | +82 | Windscreen |
| 93013 | `0x02000389` | +83 | Panel |
| 93014 | `0x02000396` | +84 | Floor |
| 93015 | `0x020003A2` | +90 | Front_Blower_Speed |
| 93018 | `0x02000397` | +85 | LHS_Heated_Seat |
| 93019 | `0x02000383` | +86 | RHS_Heated_Seat |
| 93022 | `0x02000391` | +89 | Heated_Steering_Wheel |
| 93023 | `0x02000432` | +118 | _(string-published)_ |
| 93024 | `0x02000444` | +119 | _(string-published)_ |
| 93026 | `0x02000431` | +26 | RearPowerButtonState |
| 93028 | `0x02000445` | +58 | _(string-published)_ |

Named: 78 of 84.

### Front temperature setpoints - fully confirmed

Every link verified directly in the binaries, not inferred:

- `VNIClimateSvc.dll` `sub_C15366B0` pairs MsgID `0x3EC`/`0x3ED` with SigID
  `0x020001BD`/`0x020001BE` (literal pool slots `DAT_c1536ea0` / `DAT_c1536e9c`;
  the neighbouring `0x3EB` carries the SigID `0x020001bc` as an inline literal).
- `FEClimate.dll` `sub_40EB7C28` case `0x3EC` stores the byte at `*(param_1+0x50)+5`
  and case `0x3ED` at `+6`, each running it through the formatter `sub_40EBABCC`.
- `sub_40EB9930` publishes `*(this+0xa0)+5` as **Front_Rt_Temp_Setpt** and `+6` as
  **Front_Left_Temp_Setpt** (via `FUN_40eb7770`, the string publisher), and the same
  two buffers again as **RHS_Temp_Display** / **LHS_Temp_Display**.
- The `*(param_1+0xa8)` platform switch selects state `+6`/`+5` for CGEA 1.2, and
  `+0x3b`/`+0x3a` for CGEA 1.3.

So the two temperatures on the home-screen climate quadrant are `0x020001BE` (left)
and `0x020001BD` (right); `0x020001BB`/`0x020001BC` are the rear-zone setpoints.

## Override signals 1015 / 1016 - the 0x96-tick suppression pair

`FEClimate.dll` `sub_40EB7C28` handles MsgIDs `0x3F7` and `0x3F8` **above** the
`*(param_1+0x58) == 1` platform switch, so they run on every CGEA variant:

| MsgID | SigID | writes | arms | suppresses |
|---|---|---|---|---|
| 1015 | `0x020001DA` (5 bits) | `state+0x2C` | `+0x60`, ts `+0x64` | case `0x416` = MsgID 1046 `0x020001C8` Front_Rear_Blower_Req |
| 1016 | `0x020001DB` (8 bits) | `state+6` | `+0x68`, ts `+0x6C` | cases `0x3EB`/`0x3ED` = `0x020001BC`/`0x020001BE` |

Each suppressed case opens with `if (flag) { if (Ordinal_535() - ts < 0x96) return;
flag = 0; }`. Case `0x3F8` also runs the byte through `sub_40EBABCC` and publishes
string id `0x17B37` - the same id case `0x3ED` publishes, i.e. it is a direct
override of the front-left temperature display, not a separate field.

Consequence for a VMCU model: reporting `0x020001DB` non-zero on a cyclic re-assert
permanently masks `0x020001BC` and `0x020001BE`. That is faithful guest behaviour,
not an emulator bug.

## Outside air temperature

- **SigID `0x02000205`**, 8 bits (SyncGen2.bcf idx 517, width_code 7, msgidx 0x8D).
- `VNIGeneralSvc.dll` `sub_C1595F14` builds the filter descriptor `{0x02000205, 1,
  0, 0, 0, 0}` and hands it to `SetSignalFilters`; `sub_C1595E34` drains the record
  queue and calls the converter. **Runtime-confirmed**: CERF observes the type-5
  registration for `0x02000205` at t+10.3 s with TID 330.
- `sub_C1595E34` accepts a queue record only when its field `+4` is 2, 3 or 4 - the
  same acceptance test as `VNIClimateSvc.dll` `CVNISignalListener::ReadSignals`
  `sub_C153A2E8`, which is why the VMCU must send type-0x0A StatusCode `0x00`
  (mapped to 2 by `ipc_ilprot.dll` `sub_C08DD3FC`) and not `0x20` (mapped to 0).
- `VNIGeneralSvc.dll` `sub_C1595D40` converts the raw byte:
  - `Celsius = (raw - 0x50) / 2`
  - `Fahrenheit` = int16 lookup table at VA `0xC15AA340`, indexed `raw * 2`
  - `raw >= 0xFE` -> invalid sentinel (C=100, F=0xFF)
- It publishes EVM message `0x4A46` with a 4-byte payload `{int16 C, int16 F}`.
- `SMService.dll` `sub_42C5F828` case `0x4A46` writes DataManager
  `Vehicle.OutsideAirTempC` (msg +0x0C) and `Vehicle.OutsideAirTempF` (msg +0x0E).
- `Desktop.exe` reads it (`DPGetValueDWORD`, `Plugins.OutsideAirTempInfo`) and renders
  it beside the clock on the home screen.

Table spot-checks (all exact conversions; `0x50` is freezing):

| raw | C | F |
|---|---|---|
| `0x50` | 0 | 32 |
| `0x78` | 20 | 68 |
| `0x8C` | 30 | 86 |
| `0x8F` | 31 | **89** |
| `0xA0` | 40 | 104 |

Corroborated against a photograph of a real SYNC 2 head unit reading 89 F,
which implies raw `0x8F`.

## Home-screen climate quadrant (from photographs of a real unit)

- System OFF -> a power-button **icon**.
- System ON  -> left/right setpoint **text** (e.g. `LO   LO`).
- `Front_Power_Soft_Btn_State` (SigID `0x020001F9`, 1 bit) is the likely gate;
  `Front_Power` (`0x02000393`) is the CGEA 1.3 equivalent. Exposed in the CERF
  vehicle-signals widget; still NOT runtime-confirmed as the gate.
- The real unit's EATC panel mirrors the same `LO` / `A/C ON` state.
- CERF currently draws the button frame but not the icon glyph (an unrelated
  resource-loading issue), i.e. it is rendering the system-OFF mode correctly.

## Compass

- `Compass.dll` subscribes to EVM message `0x61A9` (25001), class 25, reads 44-byte
  messages, and uses **byte 33** as an octant index 0-7 against the `NWSEN` rose.
- On a real unit the compass rose renders in the home screen's Navigation quadrant
  (next to the street name), not only in a separate scene.
- The PUBLISHER of EVM 25001 is still unidentified. A literal dword scan finds only
  consumers (`NavPlugin`, `GPS.dll`, `Menu`, `AuxMediaService`); the publisher builds
  the id through a generic `EVMWritePubQ` helper.



## The clock - NOT a vehicle signal

The top-centre `12:00  77deg` is one text field,
`_level0.MenuConsoleObject.txtDateAndTime`, built from CE system time plus the
outside-air-temperature string:

- `RefreshTextElement: Changing _level0.MenuConsoleObject.txtDateAndTime text to: 12:00   77deg`
- `SetTemperatureString: New UI string = [77deg]`  (the OAT half - SigID 0x02000205)
- `UpdateClockString: '1:1:0:0'` - month 1, day 1, hour 0, minute 0, i.e. the CE
  epoch base. Rendered as `12:00` because
  `SyncUtil.GetDefaultClockDisplay: IDS Clock Setting is 2` selects 12-hour format.
- `ClockSettings::init_UserBias(): Get UserBias from registry, UserBias = 0`

`Desktop.exe` formats it through `Plugins.NLS` -> `NLS::getTimeFormat()` ->
`NLS::GetSystemTime()`. Nothing on the vehicle bus feeds it: across the whole ROM
only `timesvc.dll` (the stock CE NTP/DST service, `Software\Microsoft\Clock`,
AutoDST) and `cmd.exe` import `SetLocalTime` (coredll ordinal 24).

CE seeds its system time from the OAL's real-time clock, which on this board is the
i.MX51 **SRTC at 0x73FA4000** - `nk.exe` maps exactly that base in the path that
`FUN_801033B8` / `FUN_801033C0` guard before delegating through the OEM function
table (`FUN_801049E8` -> `(**(code **)(*DAT_80104A08 + 0x18))()`).

CERF models the SRTC as a plain register file with no counter
(`cerf/socs/imx51/imx51_srtc.cpp`), so the guest reads zeros and falls back to
1 Jan 00:00 -> `12:00`.

**Blocker for implementing it.** The i.MX51 Reference Manual deliberately omits the
SRTC register map: Chapter 55 (page 2523) documents only the block diagram, the
features and the three security modes, and ends with *"For detailed information
about the SRTC, contact your Freescale representive."* The RM also defines the three
SRTC states - Initialization / Non valid / Valid - and a read is only authentic in
the Valid state, which is consistent with the guest falling back to a default. So
register offsets must come from a different permitted source: the guest OAL itself,
or the Linux `drivers/rtc/rtc-mxc_v2.c` model.

## Climate soft buttons (the on-screen button row)

The guest names each button as it initialises them, in NKDBG:
`End: <name> button pressed.`

| Trace name | SigID | property |
|---|---|---|
| A/C | `0x020001F4` | AC_Sft_Button_State |
| Front Power | `0x020001F9` | Front_Power_Soft_Btn_State |
| Dual | `0x020001F7` | Dual_Button_State |
| Max AC | `0x020001EE` | Max_AC_Soft_Button_State |
| MyTemp | `0x020001EC` | MyTemp_Soft_Bttn_State |
| Recirculation | `0x020001ED` | Recirc_Soft_Button_State |
| Rear Defrost | `0x020001EB` | Rear_Defrost_Soft_Bttn_Stt |
| Heated steering wheel | `0x020001EA` | HtdStrWhl_SftBtt_Stt |
| Driver front heated/cooled seat | `0x020001E9` | DrvFrCondSeatSftBtnStt |
| Passenger front heated/cooled seat | `0x020001E8` | PasFrCondSeatSftBtnStt |
| Rear | `0x02000201` / `0x020001BF` | Rear_Sft_Control_Stat / Rear_Control_Status |

Panel layout comes from
`SetCGEA_1_2SmartSkins: mcDriverSidePanel=_level0.Climate.mcLeftHandSidePanel ___
mcPassengerSidePanel=_level0.Climate.mcRightHandSidePanel`, and the strategy in use
is `Strategy - CLIMATE_CGEA_12`.

### Runtime properties with no SigID yet (17 of 93)

`AutoMode` (boots to 4), `Front_Blower_Request`, `LHS_Cooled_Seat`,
`RHS_Cooled_Seat`, `Left_Front_Temp_Setpt`, `PwPck_D_Stat` (boots to 10),
`Rear_Auto_Button_State`, `Rear_Control_Button_State`, `Save_My_Temp`,
`TempDriverSet`, `TempCoDriverSet`, plus the computed mirrors `LHS_Temp_Display`,
`RHS_Temp_Display` and the `b*Changed` flags. The `b*Changed` entries and the
`*_Display` pair are computed inside FEClimate, not bus signals; the rest are the
remaining RE targets.

### Asset tree (from URLStream traces)

The UI is Flash. Every screen loads from `//8inchSkins/Ford/Sync/`, e.g.
`Apps/Home/Home.swf`, `Apps/Menu/ClockSettings/ClockSettings.swf`,
`Components/SyncDialog.swf`, `Themes/Theme.XML`. Grep a CERF log for
`URLStream: Requesting` for the full list.


## ILP signal directions - which signals are read, pushed, and written

Measured on a 140 s boot with a temporary per-SigID log in `AppendGetAssocReply`,
plus the permanent type-5 filter log. The write set is static: `VNISending.dll`
exports one `Set<Name>` per head-written signal, each calling
`FUN_433A4E14(<SigID>, value, ...)`, so the SigID is a literal in the body.

| direction | ILP type | count | who initiates |
|---|---|---|---|
| head reads a value | 4 `GetSignalsAssoc` | **187** distinct | head polls the VMCU |
| head subscribes to a value | 5 `SendFilterOverIPC` | **48** distinct | VMCU pushes type-0x0A |
| head writes a value | 2 `SetSignalsAssoc` | **80** exported setters | head pushes to the VMCU |

### The climate signals are read AND pushed - both paths must work

**45 of the 48 subscribed signals are also polled** by `GetSignalsAssoc`. The head
does not pick one mechanism; it subscribes for change notification *and* reads the
current value. A VMCU model that only answers the push, or only answers the read,
is half a model. CERF serves both from the same `reported_[]` store.

The 3 subscribed-but-never-polled signals are `0x020001DA`, `0x020001DB` (the
override pair) and `0x02000205` (outside air temperature) - push-only.

### The head's writes are a disjoint set

`written AND read = 0`. `written AND subscribed = 0`. Not one of the 80 signals the
head writes is a signal it also reads or subscribes to. The two directions never
touch the same SigID, so a VMCU that reports values cannot fight a head that writes
them - there is no shared cell to contend over.

Three head-writes land inside the climate block CERF models, and all three sit in
the same `0x020001C8`..`0x020001E6` gap that also hid the override pair:

| SigID | setter | CERF |
|---|---|---|
| `0x020001DC` | `HtdStrgWhl_Button_Stat_Send` | ignored |
| `0x020001E0` | `Rear_Temp_Button_Status_Send` | ignored |
| `0x020001E4` | `Rear_Blower_Bar_Status_Send` | ignored |

The `_Send` suffix and the pairing are the pattern: the head announces *the button
the user pressed*, and separately subscribes to *the resulting state* the climate
module computes. On a real vehicle the module closes that loop. CERF acks type-2
without parsing it, so pressing an on-screen climate button changes nothing.

**Closing that loop is the next real feature**: parse type-2, map each `*_Send`
request onto the state signal it drives, and push the new state back. That would
make the touchscreen climate controls live instead of display-only.

### Units

| SigID | setter | bits |
|---|---|---|
| `0x02000050` | `SetDisp_VehUnitTripCoUsrSel` | 2 |
| `0x02000051` | `SetDisp_VehUnitTempUsrSel` | 2 |

Both are head-writes. `Menu.dll` `SettingsHandler::HandleMessage` carries two debug
strings - one says trip units changed and it is *setting* the signal, the other says
temperature units changed and it is **NOT** setting `VehUnitTempUsrSel`. At boot the
head logs `QueryTemperatureState nUnitTemperature = 0` while `getDisUnit(): Distance
Unit: 1`, which is consistent: the distance unit has a value, the temperature unit
does not. If that reading is right the temperature unit never reaches the VMCU and
cannot be observed, which is why CERF's widget carries a manual Units toggle
defaulting to Metric. **Not yet confirmed by decompiling `HandleMessage`** - the
"NOT setting" string could be one branch of a conditional.

### Full head-write set (80)

| `0x02000035` | SetRBDSMode_Rq |
| `0x02000036` | SetTagMode_Rq |
| `0x02000037` | SetHDMode_Rq |
| `0x02000038` | GetTagInfo_Rq |
| `0x02000039` | AlertStatus_Rq |
| `0x0200003C` | InfoRefresh_Rq |
| `0x0200003D` | GetESN_Rq |
| `0x0200003E` | FactoryReset_Rq |
| `0x0200003F` | DirectTune_Rq |
| `0x02000040` | SetOperationMode_Rq |
| `0x02000041` | SR_Replay_Rq |
| `0x02000042` | SetCategory_Rq |
| `0x0200004F` | SetDisp_LangSel_Rq |
| `0x02000050` | SetDisp_VehUnitTripCoUsrSel |
| `0x02000051` | SetDisp_VehUnitTempUsrSel |
| `0x02000052` | SetBezel_Beeps_Rq |
| `0x02000054` | CamraZoomMan_D_Rq |
| `0x02000055` | CamraOvrlStat_D_Rq |
| `0x02000056` | DistanceBarSetting |
| `0x02000057` | CamraAutoTowbarZoom_Rq |
| `0x02000058` | CamraOvrlDyn_D_Rq |
| `0x02000060` | LanguageUpdate_Rsp |
| `0x02000067` | VR_TempDriverSetReq |
| `0x02000068` | VR_BlowerSpeedSetReq |
| `0x02000069` | VR_DefrostModeReq |
| `0x0200006A` | VR_AutoModeReq |
| `0x0200006B` | BTIncomingCall_Rsp |
| `0x0200006C` | BTEndTelService_Rsp |
| `0x0200006D` | SelectPTYCodes_Rq |
| `0x0200006E` | SetREG_Rq |
| `0x0200006F` | CDSetRepeat_Rq |
| `0x02000070` | CDSetIntroScan_Rq |
| `0x02000071` | StorePreset_Rq |
| `0x02000073` | SetTAMode_Rq |
| `0x02000074` | SetAFMode_Rq |
| `0x02000075` | SetTUServiceLink_Rq |
| `0x02000076` | CDSetShuffle_Rq |
| `0x02000077` | SetNEWSMode_Rq |
| `0x02000078` | SetOccupancy_Mode_Rq |
| `0x0200007D` | SetMidRange_Rq |
| `0x02000082` | SetOperationMode_Rq |
| `0x02000084` | SetDSPProgram_Rq |
| `0x02000089` | SetSpeed_Comp_Vol_Rq |
| `0x0200008A` | SetFade_Rq |
| `0x0200008B` | SetBalance_Rq |
| `0x0200008C` | SetTreble_Rq |
| `0x0200008D` | SetBass_Rq |
| `0x0200008F` | SetShaker_Rq |
| `0x02000091` | MFD_SetVolume_Rq |
| `0x0200009C` | SkipTrack_Rq |
| `0x0200009D` | CDSetCompression_Rq |
| `0x0200009E` | StationListScan_Rq |
| `0x020000A8` | GetCDTOCData_Rq |
| `0x020000AA` | FreezeStationList_Rq |
| `0x020000AB` | SetRadioSeekMode_Rq |
| `0x020000AC` | SetCurrentSLStation_Rq |
| `0x020000AD` | SetCurrentPreset2_Rq |
| `0x020000BB` | SetCurrTUBand_Rq |
| `0x020000F0` | SetDisp_LangSel_St |
| `0x020000F3` | Audio_Demo_CMND_Rq |
| `0x020000F4` | Audio_Visualizer_Rq |
| `0x020000F5` | Surround_Sound_Upmix_Rq |
| `0x02000128` | BTPhoneSts_St |
| `0x0200012C` | BTBatteryLevel_St |
| `0x02000174` | RouteActive_St |
| `0x020001DC` | HtdStrgWhl_Button_Stat_Send |
| `0x020001E0` | Rear_Temp_Button_Status_Send |
| `0x020001E4` | Rear_Blower_Bar_Status_Send |
| `0x02000214` | NumberOfTracks_St |
| `0x02000254` | LongTermParking_Rq |
| `0x02000280` | RequestESCIRestrictConf |
| `0x02000284` | RequestAudioLimitConfig |
| `0x02000298` | DistanceToDestination_Rq |
| `0x02000354` | ChimeSoftWarning_Rq |
| `0x0200036C` | DriverResetFactorySettings_Rq |
| `0x02000370` | PassengerSeatMemoryCommand_Rq |
| `0x020003A8` | Rear_Button_Status_2nd_Send |
| `0x020003AC` | Voice_Blower_Limit_Rq |
| `0x020003D8` | ChargePortLightRing_St |
| `0x02000460` | TrailerSetup_St |

### Reproducing

- reads: add a deduped `LOG` of each requested SigID in `AppendGetAssocReply`
- subscribes: already permanent, grep a log for `ILP filter SigID`
- writes: regex `\(0x(2[0-9a-f]{6})\s*,` over each function body in the
  `VNISending.dll` decompile


## Master signal map

`tmp/sync2_signal_map.tsv` carries every signal in the database, one row each:
`SigID, bits, msgidx, can_message, dir, owner, name`. It covers all three
associations - 1294 signals, not the 1129 of base 0x02 alone. Signals with no name
are still listed, with whatever width, CAN message, observed direction and owning
service could be grounded for them.

| | count | of 1129 |
|---|---|---|
| signals in `SyncGen2.bcf` | 1294 | - |
| named | 244 | 22% |
| observed in live traffic | 350 | 31% |
| carrying a CAN message name | 167 | 15% |

`dir` is what was seen on the wire, not what is theoretically possible:
`R` polled by `GetSignalsAssoc`, `S` subscribed by a type-5 filter, `W` written by
the head. 139 are `R` only, 45 `RS`, 3 `S` only, 163 `W` only. **No signal carries
both a read/subscribe and a write** - the two directions never share a SigID.

### Where the names come from

1. **`VNISending.dll` setters (163).** One exported `Set*`/`*_Send`/`*_Rq` per
   head-written signal, each passing its SigID to `sub_433A4E14`. 91 of them also
   carry the C++ mangled form `W4Value@<SignalName>@<CanMessageName>@@`, which is
   where the CAN message names come from. Two traps here, both of which cost me a
   wrong answer first: the SigID is an inline immediate only when ARM can encode it
   as a rotated immediate, otherwise it is a literal-pool `DAT_` that must be read
   out of the PE - and `VNISending.dll` has ImageBase `0x433A0000`, so a lookup
   against the wrong base silently returns nothing rather than failing.
2. **The climate property chain (78).** `VNIClimateSvc.dll sub_C15366B0` (SigID ->
   MsgID) then `FEClimate.dll sub_40EB7C28` (MsgID -> state offset) then
   `sub_40EB9930` (offset -> published name). Runtime-confirmed by the guest's own
   `ClimateUserData: enumerateProperties` dump.
3. **CAN message propagation.** `msgidx` in the descriptor array is the CAN message;
   33 of those indices are named from source 1, so every signal sharing an index
   inherits the message name.

### Vehicle state properties

`SMService.dll FUN_42C5F828` translates EVM messages into these DataManager
properties, which is what the HMI actually reads:

`Vehicle.RemoteStartStatus`, `Vehicle.DayNightStatus`, `Vehicle.ParkLampStatus`,
`Vehicle.OutsideAirTempC`, `Vehicle.OutsideAirTempF`, `Vehicle.FuelLevelState`,
`Vehicle.DimmingLevel`, `Vehicle.VehicleInfo`, `Vehicle.GGCCData`,
`Vehicle.DateTime`, `Vehicle.AdjustDateTime`.

Grounded SigIDs so far:

| SigID | property | evidence |
|---|---|---|
| `0x02000205` | `Vehicle.OutsideAirTempC` / `F` (EVM `0x4A46`) | `sub_C1595D40` read line by line |
| `0x02000047` | `Vehicle.DayNightStatus` (EVM `0x4A47`) | `FUN_C159609C` takes its value directly |
| `0x0200040F` | `Vehicle.DayNightStatus`, mapped 0->0, 1..2->1, else 3 | same function |

The EVM-id-to-property pairing for the remaining nine was derived by proximity
inside `FUN_42C5F828` and is **not** reliable - `0x4A46` picked up three property
names that way, and only the outside-air pair is confirmed. Treat the rest as leads.

**`Vehicle.DateTime` / `Vehicle.AdjustDateTime` deserve a second look at the clock
conclusion.** The earlier finding was that the clock is pure CE system time with no
vehicle source. These two properties show the vehicle *can* supply date and time, so
the open question is whether anything drives the CE clock from them, or whether they
only feed a settings screen. Nothing in the ROM imports `SetLocalTime` except
`timesvc.dll` and `cmd.exe`, so the second reading is more likely - but it is
untested.

### Module ownership

`VNIGeneralSvc.dll` references 256 distinct SigIDs and `VNIClimateSvc.dll` 112, so a
signal can be attributed to its owning service by which module names its constant.
All six reader services are decompiled and every SigID constant they reference is
attributed in the `owner` column:

| service | SigIDs referenced |
|---|---|
| `VNIGeneralSvc` | 256 |
| `VNIClimateSvc` | 112 |
| `VNIRadioSvc` | 75 |
| `VNIAudioSvc` | 64 |
| `VNIBEVSvc` | 63 |
| `VNIButtonSvc` | 52 |

621 distinct signals are attributed, and exactly one is claimed by two services, so
the services own effectively disjoint sets - which service names a SigID is a
reliable way to find the module that defines its meaning.


## GPS — signals, and a whole namespace CERF was blind to

### The signal database has three associations, not one

`SyncGen2.bcf` carries **1294** signals across three descriptor sections, not the 1129
I mapped earlier. The top byte of a SigID selects the section:

| SigID base | bcf section | descriptors |
|---|---|---|
| `0x00xxxxxx` | 1 | 43 |
| `0x01xxxxxx` | 3 | 122 |
| `0x02xxxxxx` | 5 | 1129 |

Every earlier map covered base `0x02` only. A live boot subscribes to **381** signals by
type-5 filter — 320 in base 2, 27 in base 0, 34 in base 1 — so CERF, which recognises 48,
silently drops 333 filter registrations including every base-0 and base-1 one.

### GPS is base 0x00, and it is not a serial device

`gpsid.dll` is the stock Microsoft GPS Intermediate Driver, but it never binds: the guest's
complete stream-device list on a clean boot is `bxx0: cam1: com1: dsk1: gsl1: hcd1: hic1:
i2c2: ici1: ipcmp mcm1: nds0: vnb0: vng0: vpu1: wav1:` — no `gpd0:`, no NMEA port. GPS
arrives over the vehicle network into `VNIGeneralSvc`'s GPSThread, which registers filters
exactly the way outside-air temperature does (`sub_C15A0D44`, a descriptor whose first
field is the SigID) and publishes four DataManager namespaces.

Base-0 SigIDs are small integers, which is why they read as array indices in a decompile
until you know the association scheme.

**GPSData.Position** — registered by the constructor that publishes it

| SigID | bits | CAN msg |
|---|---|---|
| `0x00000000` | 14 | `0x0003` |
| `0x00000001` | 6 | `0x0003` |
| `0x00000002` | 9 | `0x0003` |
| `0x00000003` | 2 | `0x0003` |
| `0x00000004` | 14 | `0x0003` |
| `0x00000005` | 2 | `0x0003` |
| `0x00000006` | 6 | `0x0003` |
| `0x00000007` | 8 | `0x0003` |

**GPSData.Date** — registered by the constructor that publishes it

| SigID | bits | CAN msg |
|---|---|---|
| `0x0000000A` | 5 | `0x0004` |
| `0x00000009` | 4 | `0x0004` |
| `0x00000008` | 5 | `0x0004` |

**GPSData.Time** — registered by the constructor that publishes it

| SigID | bits | CAN msg |
|---|---|---|
| `0x0000000E` | 6 | `0x0004` |
| `0x0000000F` | 6 | `0x0004` |
| `0x00000011` | 5 | `0x0004` |

**GPSData.Tracking** — registered by the constructor that publishes it

| SigID | bits | CAN msg |
|---|---|---|
| `0x0000000D` | 5 | `0x0004` |
| `0x0000000B` | 1 | `0x0004` |
| `0x0000000C` | 4 | `0x0004` |
| `0x00000012` | 5 | `0x0005` |
| `0x00000013` | 5 | `0x0005` |
| `0x00000014` | 8 | `0x0005` |
| `0x00000015` | 16 | `0x0005` |
| `0x00000016` | 12 | `0x0005` |
| `0x00000017` | 3 | `0x0005` |
| `0x00000018` | 5 | `0x0005` |

Field names come from the validators' own range-check warnings in `VNIGeneralSvc.dll`:
`GPS_Latitude_Degrees/Minutes`, `GPS_Longitude_Degrees/Minutes`, `GPS_Heading`,
`GPS_MSL_altitude`, `GPS_Sat_num_in_view`, `GPS_dimension`, `GPS_Pdop/Hdop/Vdop`,
`GPS_Actual_vs_Interpolated`, `GPS_UTC_Hours/Minutes/Seconds` and `GPS_Compass_direction`.
Widths corroborate the reading — the two 14-bit fields and the 9-bit and 8-bit fields in
msg `0x0003` fit minutes / longitude-degrees / latitude-degrees, the 16-bit and 12-bit
fields in msg `0x0005` fit MSL altitude and heading, and Time's 6/6/5 fit minutes /
seconds / hours.

### Two earlier threads resolve here

**The compass is a GPS field.** `GPS_Compass_direction` is a `GPSData.Tracking` member, not
a magnetometer reading. The `Compass.dll` EVM `0x61A9` consumer is downstream of this.

**The clock is set from GPS**, which corrects the earlier "no vehicle time source"
conclusion. `SyncClockSvc!GPSMonitorThreadProc` exists and the UI carries "Clock Reset to
GPS Time"; `GPSData.Date` and `GPSData.Time` are its input, and `Vehicle.DateTime` /
`Vehicle.AdjustDateTime` are the DataManager side. Nothing outside `timesvc.dll` and
`cmd.exe` imports `SetLocalTime`, so how the CE clock is finally written is still open.

Current state on a clean boot: `SyncClockSvc!GPSMonitorThreadProc: Lost GPS. Sent
EVM_GPS_AVAILABLITIY(0)` — the guest reports no GPS because nothing answers these filters.

### What emulating GPS requires

The same mechanism already built for climate and outside-air temperature: recognise these
SigIDs, accept their type-5 filters, and push type-0x0A indications. The work is extending
`IndexOf` and the grounded table past base `0x02` — the wire path is unchanged.
