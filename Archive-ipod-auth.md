> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_review_20260904/snapshots/main/files/docs/sync2/ipod_auth.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# IPDACP.dll - full decompilation findings

**Status: closed for this investigation.** Piece 2 (protocol semantics) was pushed
as far as RE permits - transport, dispatch, and the full 74-entry Lingo command-ID
table are documented and one real protocol-framing bug (`ford_sync2_ipod_auth.cpp`
commit `711077cd`, the opcode-`0x90` 3-byte header) was found and fixed from it.
Piece 1 (USB enumeration) is genuinely blocked, not merely unstarted: the guest's
own HID report-descriptor bytes live only on the physical auth chip, with zero
guest-side representation to decompile. Both walls are hardware-access walls, not
effort walls - resuming either needs a real connected device capture, not more
static analysis of this ROM.

Source: `sync_2` bundle, `references/extracted-roms/sync_2/nand_flat/fs/Windows/IPDACP.dll`
(18,432 bytes). Analyzed headless with Ghidra 12.1.2 (IDA MCP was unavailable this
session), imported at the PE's own declared base `0xC0B30000`. Every real (non-thunk,
non-import-stub) function was decompiled; the full raw output is preserved at
`tmp/ghidra_ipdacp_proj/all_funcs.log` for anyone continuing this.

**Base-address caveat:** `ford_sync2_ipod_auth.cpp`'s existing comments cite addresses
in the `0xC0D8xxxx` range (`sub_C0D82F20`, `sub_C0D83AC0`, `sub_C0D8383C`) for the same
module, captured live in an earlier session. This session's static import loaded at
`0xC0B30000` instead - the same "PE header base != true XIP runtime base" mismatch
documented for `canio.dll` elsewhere in this investigation. The two address sets
describe the same code; this document uses the `0xC0B3xxxx` addresses actually seen
this session and does not attempt to reconcile them without a live trace.

## Module shape

Standard WinCE stream-interface driver (`ICI_*` exports = Init/Deinit/Open/Close/
Read/Write/Seek/PowerUp/PowerDown/IOControl), talking to the physical Apple
authentication coprocessor over eCSPI1 via `CSPDDK.dll`'s `DDK*` functions
(`DDKGpioWriteDataPin`, `DDKGpioReadDataPin`, `DDKGpioSetConfig`, `DDKIomuxSetPinMux`,
`DDKClockGetFreq`, `DDKClockSetGatingMode`). Also imports `AUTOCOMP.dll` (not further
investigated this session - name suggests an unrelated audio-compression component
loaded into the same process, not part of the auth path).

An open handle's first dword is validated against `0x49493243` ('C2II' in ASCII,
little-endian) before any IOCTL proceeds - the repeated `C2II` string seen at multiple
offsets in the raw file is this same magic. This is a standard WinCE stream-driver
handle-validation pattern, not protocol-specific.

## ICI_IOControl (`0xC0B328E8`) - dispatch table

| IOCTL code | Handler | Behavior |
| --- | --- | --- |
| `0x303415` | inline, before the handle-magic check | Buffer-validity probe: writes 0 or 1 to `*param5` depending on whether the caller's stack address looks sane (`&local_5c` vs `0x10000`/`0x7fffffff`). Generic stream-driver contract, not device-specific. |
| `0x321004` | inline | GET current state: returns `param_1[9]` (a per-handle state field, range 0-4, see below). |
| `0x321008` | inline | SET state: accepts 0-4 (clamps 2-3 to 4). State 4 triggers `param_1[7]--` then writes byte `0x05` to chip register `0x10` via `FUN_c0b33b60(param_1, 0x10, {5}, 1)`. Any other state calls `FUN_c0b32550` (power-cycle, see below) and increments `param_1[7]`. |
| `0x321000` | inline | Fixed-size (0x30-byte) info blob: zero-fills the buffer, sets byte 0 to `0x13`, reports size 0x30. Looks like a capability/version query; the `0x13` tag and the rest of the 48 zero bytes were not decoded further this session. |
| `0x104000D` | `FUN_c0b32194` -> `FUN_c0b3393c` | Main transact/query path (see below). Uses `PUP_MemoryUnpackerCopyDataPtr` to resolve the actual payload pointer/length from `param_3`, then validates and dispatches. |
| `0x1040011` | `FUN_c0b32550` | Power-cycle the auth chip: power up (`FUN_c0b322f0`) then power down (`FUN_c0b32268`), or power down directly if already up. |
| `0x10400C9` | `FUN_c0b32194` -> `FUN_c0b3393c` | Same validated-transact path as `0x104000D`, called directly on `param_3`/`param_4` instead of through the memory-unpacker indirection. |
| anything else | - | `dwErrCode = 0x32` (`ERROR_NOT_SUPPORTED`). |

## Packet validation - `FUN_c0b32194` (`0xC0B32194`)

```cpp
if (buf != NULL && (len - 3) < 0x80 && buf[1] <= (len - 2) && (buf[0] & 0x7F) < 0x59)
    return FUN_c0b3393c(handle, buf, len);
return ERROR_INVALID_PARAMETER;
```

So every outbound packet is `[opcode:1][length:1][payload...]`, opcode's low 7 bits
must be `< 0x59` (89 decimal - a plausible-sized command-ID space), bit 7 of the
opcode is a separate flag (checked again inside `FUN_c0b3393c`), and the payload must
fit both an 0x7F total-size ceiling and the declared length byte.

## Transaction engine - `FUN_c0b3393c` (`0xC0B3393C`)

Per-transaction sequence, all through eCSPI1:

1. Opcode `0x90` is special-cased: its length byte is actually `param_2[2]` rather
   than `param_2[1]` (`bVar8 = (opcode == 0x90)`), i.e. `0x90` is a distinct 3-byte-
   header command class layered on top of the normal 2-byte header.
2. Chip-select asserted low (`DDKGpioWriteDataPin(3, 0x18, 0)`), `StallExecution(50us)`.
3. `FUN_c0b33848(handle, 50)` polls with a 50-tick timeout before the first SPI burst.
4. `FUN_c0b33370` (the raw eCSPI FIFO pump, see below) clocks the header out.
5. If `(opcode & 0x80) != 0`, the payload is byte-swapped into the TX staging area via
   `FUN_c0b3210c` before the second `FUN_c0b33370` burst - so bit 7 of the opcode means
   "this command carries an outbound payload", independent of the `0x59`-range opcode
   value itself.
6. Response bytes are byte-swapped back out via `FUN_c0b3208c` into `handle+0xD0`.
7. Special case: if opcode was `0x90` and its (3rd-byte) sub-code equals `5`, the
   function returns immediately after the response copy, skipping the final
   `FUN_c0b33848(handle, 1000)` 1000-tick completion wait every other command does.
8. Chip-select deasserted high, `Sleep(1)`, and an `EventModify` signals transaction
   completion either way.

`0x90` with sub-code `5` reads as a "fire and confirm, don't wait for completion"
variant, consistent with it being the same opcode class as the `0x321008` SET-state
handler's state-4 write of byte `5` to register `0x10` noted above - both send a
single `5` and neither blocks. This session did not identify what register `0x10`
or opcode `0x90` correspond to in any documented sense (see Licensing below).

## Raw SPI pump - `FUN_c0b33370` (`0xC0B33370`, 1196 bytes, largest function in the module)

Bit-width dispatch on the payload's declared unit count (`buf[8]`): 1-8 units ->
8-bit-per-transfer function pointers, 9-0x10 -> 16-bit, 0x11+ -> 32-bit - i.e. this
is a generic eCSPI burst-transfer engine parameterized by transfer width, not
protocol-specific. It programs the eCSPI control/config registers directly
(`piVar2[3]+8`, `piVar2[3]+0xC`) and polls `ECSPI_STAT`-style status bits (`&4` TXFIFO
empty, `&8` RXFIFO ready, `&0x80` burst-complete) via `WaitForSingleObject` on an
interrupt event with a 500ms per-chunk timeout. `FUN_c0b3208c`/`FUN_c0b3210c` (also
decompiled, see log) are just endianness-swapping block-copy helpers feeding this
FIFO, confirming this layer is transport plumbing, nothing about it constrains or
reveals the actual authentication semantics above it.

## Power sequencing

- `FUN_c0b322f0` (power up): guarded by `param_1[7]==0 && param_1[8]==0`, sets
  `param_1[8]=1`.
- `FUN_c0b32268` (power down): guarded by `param_1[8]!=0`, drives GPIO2 pin 3 low
  (`DDKGpioWriteDataPin(2, 3, 0)`), calls `FUN_c0b33de4` (not decompiled further -
  see log), clears `param_1[8]`.
- `FUN_c0b32550` (`0x1040011`'s handler): power up then immediately power down if the
  chip was idle, or power down directly if it was already up - a full power-cycle
  reset, not a toggle.

None of this maps a real electrical reset sequence to a datasheet - the existing GPIO
pin assignments (port 3 pin 0x18 / 0x1B for chip-select and a second control line,
port 2 pin 3 for power) come only from this decompile, no chip-level reference.

## What CERF's existing stub does and does not cover

`ford_sync2_ipod_auth.cpp`'s `FordSync2IpodAuth`
implements only the SPI byte-exchange shape (`Exchange()`'s 3-phase register/len/data
state machine) generically enough to satisfy `sub_C0D82F20`'s boot-time non-0xFF
check on identity registers 0-3. It does not implement:

- The `0x90`/sub-code protocol class this session found in `ICI_IOControl`.
- The `0x321008` state machine (0-4, with state 4's register-0x10 write of byte 5).
- Any response content beyond a constant "present" marker - real devices almost
  certainly expect structured, possibly challenge-response data on specific
  registers, none of which this session decoded.

## Real command semantics found in IPDSvc.dll - update, continued RE pass

`ford_sync_2 IPDACPAPI.dll` (7,168 bytes, the thin user-mode wrapper `IPDSvc.dll`
actually links against) exports `ICIRead`/`ICIWrite`/`ICIReset`/`ICIPower`, confirming
the driver's opcode-and-length framing documented above is really a **register
number** (`ICIRead(reg, ...)`/`ICIWrite(reg, ...)`, both funnelled through the same
`0x104000D` transact IOCTL with a `read`/`write` direction flag) - not an opaque
opcode space. `ICIReset` maps directly to the `0x1040011` power-cycle IOCTL found
earlier.

`ford_sync_2 IPDSvc.dll` (293,376 bytes, the service that owns `ICI1:` and the actual
iPod protocol state machine) contains a real, complete **Lingo command-ID lookup
table** in its own `.data` section (file offsets `0x432E8`-`0x43538`, `{name-string-
pointer, command-id}` pairs, 74 entries after dedup) used by its own debug-name
lookup / logging code. This is guest-derived data, not a copied spec - it is the
actual numeric command-ID table the shipped ROM's own iPod service uses at runtime:

| ID | Command | ID | Command |
| --- | --- | --- | --- |
| 0x002 | GETCURRENTPLAYINGTRACKCHAPTERINFO | 0x048 | GETACCSAMPLERATECAPS |
| 0x004 | SETCURRENTPLAYINGTRACKCHAPTER | 0x049 | RETACCSAMPLERATECAPS |
| 0x005 | GETCURRENTPLAYINGTRACKCHAPTERPLAYSTATUS | 0x04B | REQUESTIPODSERIALNUMBER |
| 0x007 | GETCURRENTPLAYINGTRACKCHAPTERNAME | **0x050** | **AUTHENTICATEV2** |
| 0x009 | GETAUDIOBOOKSPEED | 0x059 | SETEVENTNOTIFICATION |
| 0x00B | SETAUDIOBOOKSPEED | 0x05A | GETSUPPORTEDEVENTNOTIFICATION |
| 0x00C | GETINDEXEDPLAYINGTRACKINFO | 0x05F | GETDIGITALAUDIOVERSION |
| 0x00E | GETARTWORKFORMATS | 0x06A | REQUESTIPODSOFTWAREVERSION |
| 0x010 | GETTRACKARTWORKDATA | 0x070 | GETIPODFREESPACE |
| 0x011 | REQUESTTRANSPORTMAXPAYLOADSIZE | 0x071 | STORAGEGETIPODCAPS |
| **0x012** | **REQUESTPROTOCOLVERSION** | 0x072 | OPENIPODFEATUREFILE |
| 0x014 | REQUESTIPODNAME | 0x073 | STORAGERETDEVICECAPS |
| 0x016 | RESETDBSELECTION | 0x074 | STORAGEGETDEVICECAPS |
| 0x017 | SELECTDBRECORD | 0x075 | STORAGEDEVICEACK |
| 0x018 | GETNUMBERCATEGORIZEDDBRECORDS | 0x077 | WRITEIPODFILEDATA |
| 0x01A | RETRIEVECATEGORIZEDDATABASERECORDS | 0x078 | CLOSEIPODFILE |
| 0x01C | GETPLAYSTATUS | **0x07C** | **GETIPODSTATEINFO** |
| 0x01E | GETCURRENTPLAYINGTRACKINDEX | 0x0B8 | SETREMOTEEVENTNOTIFICATION |
| 0x020 | GETINDEXEDPLAYINGTRACKTITLE | 0x0B9 | REMOTEEVENTNOTIFICATION |
| 0x022 | GETINDEXEDPLAYINGTRACKARTISTNAME | 0x135 | GETUIMODE |
| 0x024 | GETINDEXEDPLAYINGTRACKALBUMNAME | 0x136 | RETUIMODE |
| 0x026 | SETPLAYSTATUSCHANGENOTIFICATION | 0x137 | SETUIMODE |
| 0x028 | PLAYCURRENTSELECTION | 0x13F | OPENDATASESSIONFORPROTOCOL |
| 0x029 | PLAYCONTROL | 0x141 | DEVICEACK |
| 0x02A | GETTRACKARTWORKTIMES | 0x142 | DEVICEDATATRANSFER |
| 0x02C | GETSHUFFLE | 0x143 | IPODDATATRANSFER |
| 0x02E | SETSHUFFLE | 0x14B | GETIPODOPTIONSFORLINGO |
| 0x02F | GETREPEAT | | |
| 0x031 | SETREPEAT | | |
| 0x032 | SETDISPLAYIMAGE | | |
| 0x033 | GETMONODISPLAYIMAGELIMITS | | |
| 0x035 | GETNUMPLAYINGTRACKS | | |
| 0x037 | SETCURRENTPLAYINGTRACK | | |
| 0x038 | SELECTSORTDBRECORD | | |
| 0x039 | GETCOLORDISPLAYIMAGELIMITS | | |
| 0x03B | NAVIGATEVIDEOHEIRARCHY | | |
| 0x03C | GETDBITUNESINFO | | |
| 0x040 | GETDBTRACKINFO | | |
| 0x042 | GETPBTRACKINFO | | |
| 0x045 | ENTERREMOTEUIMODE | | |
| 0x047 | ACCESSORYACKNOWLEDGE | | |

This is real semantic ground truth: **`AUTHENTICATEV2` = command `0x50`**, directly
answering what `ICIWrite`'s opcode-and-payload path is for at the protocol level -
the SPI transaction traced above (`FUN_c0b3393c`'s opcode/sub-code framing) is how
the guest issues this and the surrounding commands to the physical auth chip.
`REQUESTPROTOCOLVERSION` (0x12) and `GETIPODSTATEINFO` (0x7C) are the two calls
`IPDSvc.dll`'s own log strings name explicitly in the authentication sequence
(`"Cannot initialize connection and start authentication to %s device yet"`,
`"Protocol version is %x"`, `"iPod (v2 chip) authentication failed"`).

A second, separate string set (`GETCOLORDISPLAYIMAGELIMITS`, playback/display/
storage-file commands 0x00-0x1xx) shows this table is the **full iPod Lingo command
set** `IPDSvc.dll` supports, not an auth-only subset - `AUTHENTICATEV2` is one entry
in a much larger General/Extended-Interface/Storage Lingo command space the service
implements end to end. A separate adjacent table (file offset `0x43280`-`0x432B8`,
not fully extracted this session) pairs `IPC_Play`/`IPC_NextTrack`/`IPC_FF`/
`IPC_SetShuffleTracks`/`IPC_SetRepeatOff`/etc-style internal command names against
their own string constants - CERF-guest-internal dispatch names, not iPod-protocol
wire IDs, and out of scope for this pass.

Register-level correlation (which `ICIRead`/`ICIWrite` register number carries
`AUTHENTICATEV2`'s challenge/response payload specifically) was not resolved this
session - the command-ID table above lives in `IPDSvc.dll`, while the register-
number-to-opcode framing lives in `ipdacp.dll`'s `FUN_c0b3393c`, and connecting the
two needs tracing `CiPodServiceController`'s actual call into `ICIWrite`/`ICIRead`
with the `0x50` command ID, which this session did not do due to time.

## Register map for `ICIRead`/`ICIWrite`, and the piece-1/piece-2 bridge

`ford_sync_2 IPDSvc.dll FUN_41942008` (the iPod-service init/enumeration routine -
it calls `IHDGetReportDescriptors` at its very top, `IHD` matching `IPDHID.dll`'s own
naming) issues a fixed, ordered sequence of `ICIRead(buf, register, timeout)` calls
against the auth chip during bring-up:

| Register | Read shape | Role (inferred from surrounding code) |
| --- | --- | --- |
| `3` | `local_b4` set to 0,1,2,3 before each read (a sub-index), single byte each | Small state/config queries - one of them (`local_b2`) selects the device state stored at `piVar1[0x5a]`/`[0x5b]` (values 0-3), gating everything that follows. |
| `6` | one read, sub-index `6` or `4` depending on state | A follow-up config field, stored at `piVar1[0x5f]`. |
| `4` | sub-indices `0x11`/`0x12`, `0x20`, `0x30` | 2-byte fields (`CONCAT11`) stored at `piVar1[0x5d]`, `[0x5c]`, `[0x5e]` - version-shaped fields (register 4's sub-index depends on the state read from register 3, i.e. "get version" for whichever chip variant was detected). |
| `0x82` | sub-indices `0x31`-`0x37`, **128 bytes per read**, 7 reads | Bulk paged data, copied verbatim into a growing buffer (`piVar1+0x62` onward) - 7 x 128 = 896 bytes. |
| `0x33` | sub-index `0x38`, **49 bytes** | Final, shorter chunk appended after the bulk pages. |

The bulk-paged buffer assembled from registers `0x82`/`0x33` (896 + 49 = 945 bytes
total) is exactly the buffer `IHDGetReportDescriptors` is called with earlier in the
same function - **the physical Apple auth chip stores a USB HID Report Descriptor
blob on itself, which `IPDSvc.dll` reads out over SPI (through the same `ICIRead`
path documented above for `ipdacp.dll`) and hands to `IPDHID.dll` to construct the
synthetic HID device the guest's USB/HID stack ultimately sees.** This is the
concrete bridge between piece 1 (USB-side enumeration) and piece 2 (the auth chip):
they are not independent subsystems - the auth chip is *also* the source of the
USB-side device identity data, not just the authentication secret.

This also answers the open question from the prior session's write-up (which
register carries which command): `AUTHENTICATEV2` and the rest of the Lingo command
table found in `IPDSvc.dll`'s `.data` section (see above) are a **separate, higher-
level protocol carried over the iPod's own accessory *data* channel, not over these
low-level `ICIRead`/`ICIWrite` chip registers** - `FUN_4193a7fc` (the function that
actually calls `ICIWrite` with a Lingo-sized buffer) writes to a fixed register `3`
regardless of which Lingo command is being sent, with the command ID embedded in the
payload bytes rather than selecting a distinct chip register. Registers `4`/`6`/
`0x82`/`0x33` are chip-identity/HID-descriptor registers used only during the
one-time bring-up sequence above, disjoint from the Lingo command-ID space.

### What this means for piece 1

Implementing a real virtual USB iPod device would require serving this same 945-byte
HID Report Descriptor blob (or a functionally equivalent one) to the guest's USB HID
class driver. **That blob's actual bytes exist only on the physical auth chip** -
there is no guest-side code that generates or hardcodes it, so it cannot be
recovered by decompiling `IPDSvc.dll`/`IPDHID.dll`/`ipdacp.dll` further. Writing a
plausible-looking HID report descriptor from general USB HID knowledge (not
grounded in this specific chip's real output) would be exactly the kind of invented
peripheral behavior CLAUDE.md's "no hacks" rule forbids, so this document stops
piece 1 here rather than shipping unverified descriptor bytes.

## Licensing note (why this stops here)

Per the earlier scoping conversation: the actual Apple accessory protocol semantics
(what register 0x10's value 5 means, what opcode class 0x90 is for, what a real
identity-register response looks like) are gated behind Apple's MFi program and were
never openly published. This document only records what is independently visible
in `IPDACP.dll`'s own machine code - packet framing, dispatch codes, SPI transport
mechanics, power sequencing - and stops short of asserting semantics for values this
session could not independently verify from a permitted source. Continuing past this
point (matching a specific register/opcode to a specific accessory-protocol meaning)
would require either a licensed protocol document CERF cannot use, or purely
behavioral RE against a real connected device - out of scope for this pass.
