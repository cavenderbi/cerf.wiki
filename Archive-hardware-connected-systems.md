> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_review_20260904/snapshots/main/files/docs/sync2/hardware_connected_systems.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Ford SYNC 2 / MyFord Touch: Connected Hardware Notes

This is a hardware-oriented companion to the CERF SYNC 2 navigation notes. It
describes the modules that the SYNC computer expects around it; exact wiring,
module names, and buses vary by vehicle line and model year.

## System boundary

The central SYNC computer is the **Accessory Protocol Interface Module
(APIM)**. It runs the SYNC/MyFord Touch software and drives the center-stack
display, while the **Audio Control Module (ACM)** remains the radio/audio
head unit in many vehicle configurations. The APIM communicates with vehicle
modules over CAN and exchanges audio/source functions with the ACM. This
separation is important for CERF: a booting APIM does not imply that the
vehicle's radio, display controls, or navigation peripherals are emulated.

## Hardware connected to the APIM/SYNC system

| Hardware | Role relevant to emulation | Evidence |
| --- | --- | --- |
| APIM | Main application computer: processor, RAM/flash, power management, Bluetooth/Wi-Fi/FM, audio codec, vehicle-bus transceivers | The public SYNC teardown identifies a Freescale i.MX51-class application processor, MC9S12XEP100 microcontroller, BCM4325-based wireless module, CS42448 audio codec, NAND, SDRAM, and CAN/bus transceivers. |
| 8-inch touch display / front control panel | Video output and touch/button input for MyFord Touch; commonly packaged with or directly cabled to the APIM | Ford retrofit documentation identifies the 8-inch APIM/display assembly and its ribbon connections. |
| ACM / radio | AM/FM/Sirius/CD or media audio path; the APIM presents the broader SYNC UI and control layer | Ford's MyFord Touch guide lists AM, FM, Sirius, CD, and MP3 sources; Ford's SYNC architecture separates APIM and ACM. |
| Media hub | Two USB ports, SD-card slot, and (vehicle-dependent) RCA video inputs; USB devices and SD media become SYNC sources | Ford owner documentation describes USB and SD sources; MyFord Touch system descriptions list the media hub and RCA inputs. |
| Navigation SD card | Removable map database and navigation content. It is required for embedded navigation to operate; it does not by itself activate navigation on an unprovisioned APIM | Ford states that the navigation SD card must be present, and the official map page says the card will not activate navigation on a system not equipped for it. |
| GPS antenna / GPS receiver path | Supplies position/time data used by the navigation application; retrofit guides list a GPS antenna as a required SYNC 2 component | SYNC 2 conversion documentation lists the GPS antenna alongside the APIM, display, and USB hub. |
| VMCU / vehicle CAN network | Supplies vehicle state, configuration, and diagnostic values; includes signals used by SYNC's navigation-installation checks | CERF's reverse-engineering notes have confirmed the `NAV_APP_ENABLED` OID path and external-event path, but not the complete real-vehicle provisioning source. |
| Steering-wheel / center-stack controls and instrument-cluster displays | Physical input and secondary UI surfaces; MyFord Touch vehicles can have configurable 4.2-inch cluster displays and steering-wheel controls | Ford/MyFord Touch system descriptions identify the 4.2-inch cluster displays and five-way steering-wheel controls. |
| Cellular/USB modem (optional by vehicle) | Connectivity for services/hotspot features, separate from the core APIM navigation data path | MyFord Touch documentation describes USB-connected phones/media and optional USB broadband connectivity. |

## Navigation-specific implications for CERF

The minimum useful navigation model is not just “mount an SD card.” It needs
to represent at least these layers:

1. APIM application state and navigation provisioning.
2. Media-hub SD detection and card identity/content validation.
3. GPS input or a deterministic position/time source.
4. VMCU/CAN values and external events delivered to the APIM.
5. Display/touch output and the navigation app's registration/launch path.

The official Ford UI evidence distinguishes three states: navigation with a
map card, navigation with the card removed (“Insert Nav SD Card”), and a
system that has no navigation application/version. Therefore the upper-right
header is a useful integration signal, but it is downstream of both
provisioning and map/security validation.

## Confidence and cautions

The APIM chip inventory comes from a third-party teardown of a SYNC generation
2 board and should be treated as representative, not a vehicle-specific
schematic. Ford owner manuals and retrofit guides are stronger evidence for
the external modules and user-visible behavior. Exact connector pinouts,
module placement, CAN channel assignment, and whether GPS processing is
inside the APIM or provided through a vehicle-specific receiver should be
verified against the target vehicle's workshop wiring diagrams.

## Sources

- [Electronics360: Ford SYNC (2nd generation) teardown](https://electronics360.globalspec.com/article/3192/ford-sync-2nd-generation-teardown)
- [Ford SYNC 2 navigation owner information](https://www.fordservicecontent.com/Ford_Content/vdirsnet/OwnerManual/Home/Content?ProcUid=G1703955&Uid=G1843581&buildtype=web&countryCode=USA&div=f&languageCode=en&userMarket=NZL&vFilteringEnabled=False&variantid=3991)
- [Ford/HERE SYNC 2 map update and navigation requirements](https://ford.navigation.com/sku/GM5T-19H449-AJ/en_US/FordNA/USD)
- [Ford MyFord Touch with Navigation user guide](https://www.fordservicecontent.com/Ford_Content/catalog/owner_guides/11mftnv1e.pdf)
- [SYNC 2 conversion installation guide](https://infotainment.com/cdn/uploads/2011-2016-Ford-Explorer-MyFord-Touch-Sync-2-to-Sync-3-with-Apple-CarPlay-and-Android-Auto-Installation-Guide.pdf)
