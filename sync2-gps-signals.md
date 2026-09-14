> Reference snapshot. Imported 2026-09-10 from `docs/sync2_gps_signals.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC 2 GPS signal records

These layouts come from the original `VNIGeneralSvc.dll` consumer code, with the GPS DataManager outputs checked against a live SYNC 2 capture. The inspected module has SHA256 `f769ebe8a04feff2948ddecf52f0adb8007fb2a2b61d6c40828c7c2fcf95043f` and image base `0xC1570000`.

The `GPSData.*` values below are little-endian DataManager **type 3** records assembled by the guest. They are not ILP wire packets. CERF sends individual raw signal values; the guest converts and publishes them. Signal IDs below are full base-zero IDs, abbreviated for readability.

Each sample timestamp comes from offset 16 of the last accepted ILP queue record consumed for that publication. The guest's log labels it in milliseconds. Padding bytes are unwritten stack bytes and must be ignored when decoding or comparing captures.

## Time

`GPSData.Time`, 8 bytes; consumer `0xC15980E0`. Its format string at `0xC157B7E0` names hours, minutes and seconds in that order.

| Offset | Type | Field | ILP signal | Valid raw range / invalid output |
|---|---|---|---|---|
| 0 | uint8 | Hour | `0x11` | 0–23 / 24 |
| 1 | uint8 | Minute | `0x0F` | 0–59 / 60 |
| 2 | uint8 | Second | `0x0E` | 0–59 / 60 |
| 3 | byte | Unwritten padding | — | Ignore |
| 4 | uint32 | Sample timestamp | Queue record | — |

Do not decode the first four bytes as a counter or all eight bytes as FILETIME. All 415 complete time records in the inspected capture have valid hour/minute/second fields.

## Date

`GPSData.Date`, 16 bytes; consumer `0xC1597CEC`.

| Offset | Type | Field | ILP conversion |
|---|---|---|---|
| 0 | uint32 | Year | `0x08 + 2010`; accepted years 2010–2042, otherwise 2000 |
| 4 | uint32 | Month | `0x09 + 1`; accepted 1–12, otherwise 13 |
| 8 | uint32 | Day | `0x0A + 1`; accepted 1–31, otherwise 32 |
| 12 | uint32 | Sample timestamp | Queue record |

## Position

`GPSData.Position`, 24 bytes; consumer `0xC1598F60`.

| Offset | Type | Field | ILP conversion |
|---|---|---|---|
| 0 | int32 | Latitude degrees | `0x07 - 89` |
| 4 | float | Latitude minutes | `0x06 + 0x04 / 10000` |
| 8 | int32 | Longitude degrees | `0x02 - 179` |
| 12 | float | Longitude minutes | `0x01 + 0x00 / 10000` |
| 16 | uint32 | Sample timestamp | Queue record |
| 20 | uint32 | Status | 0 normal; 1 invalid input; 2 when queue status is 1 |

The last word is not reserved. Invalid coordinate fields use 1000 as a sentinel. A negative degree component already carries the hemisphere. At zero degrees, selector `0x03 == 1` negates latitude minutes and `0x05 == 2` negates longitude minutes. Selector values 0 and 3 invalidate the position. A decoder must not apply a second sign to an already negative degree component.

## Tracking

`GPSData.Tracking`, 32 bytes; consumer `0xC1598504`, filter constructor `0xC1598BC8`. The log string at `0xC157BC30` names P, V, H, heading, MSL, actual/inferred, compass, speed, dimension and satellite count. Warning strings explicitly identify the three DOP fields.

| Offset | Type | Field | ILP signal | Conversion / valid raw range / invalid output |
|---|---|---|---|---|
| 0 | float | PDOP | `0x0D` | raw × 0.2 / 0–29 / 1000 |
| 4 | float | VDOP | `0x12` | raw × 0.2 / 0–29 / 1000 |
| 8 | float | HDOP | `0x13` | raw × 0.2 / 0–29 / 1000 |
| 12 | float | Heading | `0x15` | raw × 0.01 / 0–35999 / 400 |
| 16 | int32 | MSL altitude | `0x16` | (raw − 2046) × 10 / 0–4092 / 30000 |
| 20 | uint8 | Actual/inferred position | `0x0B` | 0–1 / 255 |
| 21 | uint8 | Compass direction | `0x0C` | 0–7 / 255 |
| 22 | uint8 | Speed | `0x14` | 0–253 / 255 |
| 23 | uint8 | Dimension | `0x17` | 0–2 / 255 |
| 24 | uint8 | Satellites in view | `0x18` | 0–29 / 255 |
| 25–27 | bytes | Unwritten padding | — | Ignore |
| 28 | uint32 | Sample timestamp | Queue record | — |

`GPS.dll` consumer `0x414C3E28` copies the compass byte into its UI record. Formatter `0x414C3ED0` indexes the string table at `0x414C81C8`: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. This field is independent of the numeric heading at offset 12. The inspected `GPS.dll` has SHA256 `10dcc10fba1c7053c121c2e728355b6546d081856c2f00efe84567f444800e14`.

Speed and altitude units, actual/inferred polarity and dimension enum meanings remain unresolved. Do not infer these from the names or from one observed state. The first three floats are DOP metrics, not speed. Offsets 20–24 are five independent bytes, not uint16 fields followed by a uint32.

For exact numerical comparisons, the guest's scale constants are `0.20000000298023224` and `0.009999999776482582`, with results narrowed to float.

## CERF preset and signal storage

The GPS source initializes automatically to an explicit CERF scenario, not a claimed vehicle default. Its target is the historic Ford Glass House at 1 American Road: **42.31541 N, 83.21044 W**, within the building footprint in [OpenStreetMap way 59150914](https://www.openstreetmap.org/way/59150914) (© OpenStreetMap contributors). Latitude raw values are `0x07=131`, `0x06=18`, `0x04=9246`; longitude values are `0x02=96`, `0x01=12`, `0x00=6264`. `VNIGeneralSvc.dll` constructs the degrees/minutes record, and `GPS.dll` function `0x414C3B54` converts it to decimal degrees. The previous point, 42.3223 N, 83.2158 W, was about 884 metres away.

It supplies the current host UTC date/time, a 180-degree heading, compass S, zero speed and zero altitude in the guest's native units. Zero altitude is not a measured altitude for that location; no feet/metres assumption is needed to encode zero. Time signals `0x11`, `0x0F` and `0x0E` track host UTC hour, minute and second. The other preset values are heading `0x15=18000`, compass `0x0C=4`, speed `0x14=0` and altitude `0x16=2046`. The previous compass value 3 displayed SE even with the numeric heading set to 180 degrees.

The Location menu edits static latitude/longitude, resets to the headquarters, or stops reporting. A restored active fix retains its coordinates and immediately refreshes UTC; a stopped fix remains stopped. The split uses the format-20 keyed `gps` payload (version 1), with startup defaults when that payload is absent. The published signal cache is rebuilt from registered devices. See [the split results](SYNC-2-ILP-split-PR-descriptions) and [Location controls](SYNC-2-component-split-and-command-handling#automatic-location-and-coordinate-control).

The signal catalogue derives widths from `SyncGen2.bcf` (SHA256 `74f5105b36f4791ee23e1306429e3c3ad5e56df5159f0ec58925ecd0364acb8c`). Descriptor width is `(descriptor_u32 >> 26) + 1`; `ipc_ilprot.dll` consumer `0xC08DCE54` reads `(bits + 7) >> 3` little-endian bytes into two 32-bit words. Signals `0x0200009B` and `0x02000217` require all 64 bits. Read replies, single/batched indications and reported values therefore preserve a uint64 value. Format-20 snapshots persist subscriptions and authoritative device payloads rather than the derived reported-value cache.
