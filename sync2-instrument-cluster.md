> Reference snapshot. Imported 2026-09-10 from `docs/sync2_instrument_cluster.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC2 and the instrument-cluster displays

Research date: 2026-09-09. Static search and documentation only. CERF source inspected at `295ea3fdbc94c30948ae67a14dd58252d31614f8`; no emulator or guest behavior was changed.

**SYNC2 supports exchanging information with a compatible instrument cluster. CERF does not currently reproduce the cluster displays.** The evidence points to native SYNC2 services sending structured media, phone and navigation messages to a separate cluster, rather than Flash rendering two additional screens inside the APIM.

## What the photograph shows

| Area | Interpretation | SYNC2 relationship |
| --- | --- | --- |
| Left LCD, labelled **Engage**, with kW, EV and MPG | Hybrid vehicle information display | Vehicle/cluster instrumentation; no matching Engage renderer found in the inspected SYNC2 Flash assets. |
| Right LCD, showing **Bluetooth Audio Stream Detected** | Instrument-cluster infotainment display | SYNC2 has explicit media, phone and navigation interfaces for this kind of display. |
| Center speedometer and gear indicators | Instrument cluster | Not the SYNC2 center touchscreen. |

Ford documents the right display as a place to inspect/change entertainment sources and presets, handle incoming calls, and view or activate navigation routes using the right steering-wheel controls. Non-navigation vehicles can show a compass instead. [Ford MyFord Touch manual, “Accessing and Adjusting Modes Through Your Right Vehicle Information Display”](https://www.fordservicecontent.com/Ford_Content/vdirsnet/OwnerManual/Home/Content?ProcUid=G1730079&Uid=G1730067&buildtype=web&countryCode=USA&div=f&languageCode=en&moidRef=G1495603&userMarket=CAN&vFilteringEnabled=False&variantid=3618).

Ford describes Engage as engine/high-voltage-battery power and fuel-economy instrumentation. This matches the left panel's visible content; the photograph alone does not establish the exact vehicle model, year, cluster part number or installed SYNC generation. [Ford information-display description](https://www.fordservicecontent.com/Ford_Content/vdirsnet/OwnerManual/Home/Content?ProcUid=G1919403&Uid=G1919401&buildType=web&countryCode=USA&div=f&languageCode=EN&userMarket=USA&vCode=&vFilteringEnabled=False&variantid=6039).

Independent first-hand C-Max hardware research identifies a separate IPC assembly, its own strategy/calibration, and MS-CAN/I-CAN connections. This corroborates the separate-controller model for a related dual-display hybrid cluster, but does not identify the photographed vehicle's wiring. [Cellivar's IPC hardware notes](https://github.com/Cellivar/ford-c-max/blob/main/systems/modules/IPC.md).

## Flash findings

The inspected local Ford skin collection contains **343 SWFs**. All were readable as uncompressed or zlib-compressed SWFs. A decoded ASCII-string scan found:

- The exact photographed wording, **Bluetooth Audio Stream Detected**, in `Media.swf`, `MediaConsoleObject.swf`, `AVLineIn.swf` and `RdsDabStationList.swf`.
- No `VehicleHasDualScreenCluster`, `SendDisplayTP`, `Navigation_Repeater` or `MediaInformation_St` strings.
- A `CLUSTER_SET` constant in `SystemApp.swf`. Decompilation shows that it is a language-selection warning about other vehicle displays potentially retaining their previous language, not a cluster renderer or enable switch.
- No matching Engage/Empower instrument application. Substring hits for “engage” belonged to unrelated parking/reverse text.

The decoded string scan is bounded negative evidence, not proof that every asset or dynamically constructed call is absent. More specific ActionScript inspection shows the center-screen/native-plugin split:

| Decompiled asset | Evidence |
| --- | --- |
| `MediaConsoleObject.swf`, `Common/Loc.as:24` | Defines `BT_AUDIO_DETECTED` with the photographed wording. Shared wording does **not** prove shared rendering. |
| Same SWF, `Control/MediaControl.as:43` | Bluetooth selection delegates to `pluginCommands.BTStereo(paramValue1)`. |
| `AppConsole.swf`, `SyncBaseControl.as:6` | Instantiates command/state plugins and registers views as listeners. |
| Same SWF, `ACPlugins.as:31` | Creates media, phone and other native-facing plugin objects. |
| Same SWF, `SyncUtil.as:258` | `SecondaryState` parses a dotted app-state name; it does not select a second physical display. |
| `SystemApp.swf`, `SystemApp_Constants.as:30`, `SystemApp.as:209` | Defines/localizes the other-displays language warning. |

The existing AppConsole and navigation Map exports were inspected, and MediaConsoleObject/SystemApp were freshly exported with JPEXS. The Ford/Lincoln skin directory names describe branding variants; their presence alone is not evidence of separate cluster output.

## Native cluster support

The decisive evidence is in the extracted guest DLLs. `VNISending.dll` contains `VehicleHasDualScreenCluster` and diagnostics explicitly suppressing caller/media transmission for vehicles without a dual-screen cluster. Navigation senders have separate diagnostics for vehicles without a navigation-screen cluster.

Preserved Ghidra decompilation in `tmp/export_decompiled.txt`, checked against the extracted binary identity, shows these serializers:

| Interface/function in `VNISending.dll` | Analysis address | Observed output |
| --- | --- | --- |
| `Bluetooth_Phone_Interface::BTCallerIdentification_St` | `0x433A789C`, `0x433A7990` | Caller data passed to `VNI_SendDisplayTP(0xB6, length, payload)`. |
| `Navigation_Repeater_Interface::CurrentStreetName_St` | `0x433A7CA8`, `0x433A7D8C` | Street text passed to `VNI_SendDisplayTP(0xC0, ...)`. |
| `Navigation_Repeater_Interface::Destination_Info_St` | `0x433A7E70`, `0x433A7F80` | Destination fields/text through the same navigation path. |
| `Navigation_Repeater_Interface::StreetName_St` | `0x433A8090`, `0x433A8148` | Street text through the same navigation path. |
| `Navigation_Repeater_Interface::NavigationSymbolInfo_St` | `0x433A8200` | Packed navigation status, a numeric field and symbol pairs through `0xC0`. |
| `Media_Player_Server_Interface::MediaInformation_St` | `0x433A8344`, `0x433A846C` | Status fields plus three text values through `VNI_SendDisplayTP(0xB7, ...)`. |

These are analysis-image addresses, not asserted live CE addresses. The `0xB6`, `0xB7` and `0xC0` values are **arguments to the guest API**, not established CAN arbitration IDs or VMCU channel IDs. The payload construction is structured data/text, not a framebuffer transfer. Both narrow and wide text overloads exist.

Other corroborating evidence from the binaries:

- `Media.dll` imports both `MediaInformation_St` overloads.
- `btphone.dll` contains an active-call timer specifically for updating call duration on the cluster.
- `NavPlugin.dll` contains `NavCluster` update-thread, route-computation, arrival-guidance and list-browser diagnostics. This is more than a static “navigation installed” flag.
- `VNILib.dll` exports `VNI_SendDisplayTP` and reports failures of `IOCTL_VNIGENERALSVC_SENDDISPLAYTP`.
- `VNIGeneralSvc.dll` contains `SendDisplayTPData`, `DisplayTPThread`, `CDisplayTPListener` and `CVNIDisplayTPListener::SetupSocket` diagnostics, including message-parsing and socket-service-type setup failures.

Together these establish a native display-data path behind the Flash/plugin layer. The best-supported architectural interpretation is:

```text
SYNC2 center-screen Flash apps <-> native media/phone/navigation services
                                      |
                         VNISending -> VNILib -> VNIGeneralSvc
                                      |
                             display transport / vehicle network
                                      |
                         separate instrument-cluster controller
                                      |
                              cluster LCD presentation
```

The lower display transport's socket configuration, VMCU channel, framing and CAN mapping were not established here. Fresh headless native-decompiler attempts failed to load the analysis script; native function-body findings above come from the preserved export, with binary identity verified. No cluster firmware or live vehicle bus trace was inspected. The exact origin of the cluster's fonts, artwork and photographed Bluetooth status text therefore remains unproven.

## Where CERF stops

| Existing component | Current behavior and implication |
| --- | --- |
| [SYNC2 board context](https://github.com/cavenderbi/cerf/blob/main/cerf/boards/ford_sync2/ford_sync2_context.cpp) | Identifies the emulated center panel as 800 × 480. No cluster display is registered here. |
| [VMCU peer](https://github.com/cavenderbi/cerf/blob/main/cerf/boards/ford_sync2/ford_sync2_vmcu_peer.cpp), `OnGuestTx` | Dispatches power, As-Built OIDs, ILP signals and diagnostic transport. There is no cluster/display-transport handler; unrecognized reliable-data channels reach a fatal error. This does not establish which channel the missing display path would use. |
| [ILP signal service](https://github.com/cavenderbi/cerf/blob/main/cerf/boards/ford_sync2/ford_sync2_ilp_signals.cpp), `NoteHeadWrite` | Logs accepted guest writes, subject to a log limit. It does not maintain a cluster presentation from those writes. Signal support is not equivalent to cluster emulation. |
| [Diagnostic channel](https://github.com/cavenderbi/cerf/blob/main/cerf/boards/ford_sync2/ford_sync2_vmcu_diag_channel.cpp) | Provides open/close/config/send completions. Its send case acknowledges the operation; it does not decode or render cluster content. |
| As-Built handling in the VMCU peer | Replies with grounded OIDs and omits others. The guest's cluster feature checks still matter; no claim is made that this session's guest had those features enabled. |

Source searches found no instrument-cluster renderer, `VNI_SendDisplayTP` consumer, navigation-repeater implementation or media-information display decoder in CERF. The existing vehicle/signal controls are not an emulated IPC.

Consequently, enabling a hidden Flash screen or adding another view of the existing framebuffer is not supported by this evidence as a solution. Future implementation would first need the actual display-transport and cluster configuration contracts, then a receiving cluster model. Reproducing the original visuals would additionally require cluster firmware/assets or a deliberately recreated presentation. The left hybrid instrumentation needs its own vehicle-data/presentation investigation.

## Reproducibility and remaining questions

Local inputs are ignored research artifacts, not files distributed with this note:

- Native binaries: `tmp/fresh_extract3/fs/Windows/`.
- Preserved native bodies: `tmp/export_decompiled.txt`; native image identity: `tmp/ilp_research_20260907/nav_oid_identity.txt`.
- Ford SWFs: `tmp/worktree_cleanup_20260904/directories/cerf-sdcard-mount-5e34f9/tmp/restore_payload/8inchSkins/Ford/`.
- Existing ActionScript: `tmp/ilp_worktrees/top-bottom-nodes/investigation/{decompiled,map}/scripts/`.
- Fresh exports and tool logs: `tmp/sync2_cluster_research/`.

SHA-256 identities:

| Input | SHA-256 |
| --- | --- |
| `VNISending.dll` | `24e5a06ba126509a93aca8fa6518e2e158243c19a7594950f5b00c0623f792b3` |
| `VNILib.dll` | `d03845c66f7bf18e928d3692ab21c5e03d5b00c609707b791568c8b8761ac4e9` |
| `VNIGeneralSvc.dll` | `f769ebe8a04feff2948ddecf52f0adb8007fb2a2b61d6c40828c7c2fcf95043f` |
| `NavPlugin.dll` | `61e06b443e30348bcf3ff234220784b5a0ef2ec107ad30202516a3d6e12402a2` |
| `Media.dll` | `5a1a7f20042171f2cb953b0c5f25a0d32b9aa9a605178390a4a09efdbb91912a` |
| `AppConsole.swf` | `eafd307da54ddb43e50e23ff86629207265b7c44af11621d2493621951bf3fec` |
| `MediaConsoleObject.swf` | `320402041962e0b601755bd0ef3f8b06f197ff186072444eec045dea20a29c63` |
| `SystemApp.swf` | `ad1909199b72e3fe36486279fd74ca2cfd43a4975b9dbfb76d1b53a6ce83ff71` |

The extracted SWFs have not been proven byte-identical to a current running guest. Support across every SYNC2 vehicle/cluster variant is not established. Concrete next research targets are the dual-screen/navigation configuration checks, `VNI_SendDisplayTP` into `VNIGeneralSvc`, its display socket setup and receive parser, and the photographed cluster's own hardware/firmware. No build or runtime test was needed for this documentation-only change.
