> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/history_without_media_doc_20260905/media_hub_installation.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC 2 Media Hub media

Configure existing disposable images in the device's cerf.json, using the same
additional-package structure as CompactFlash:

```json
{
  "rom": {"primary": "EA5T-14D544-BA.sec"},
  "additional_packages": {
    "sd_cards": [
      {"file": "sdcard_clone.img", "name": "SD card", "insert_on_launch": true}
    ],
    "usb_disks": [
      {"file": "installer_clone.img", "name": "Installer", "insert_on_launch": true}
    ]
  }
}
```

An SD entry may also contain `cid`: the matching physical card's raw 16-byte
register, encoded as exactly 32 hexadecimal digits in register/display order.
The reader returns those bytes unchanged, including CRC/end byte. No identity
is inferred from image contents. Omitted CID permits ordinary storage but the
vendor CID request fails; navigation media needs its matching CID. Invalid CID
or multiple launch selections for the same slot fail configuration loading.

Paths are device-relative or absolute. Images must already exist and are opened
writable; use copies, never original baseline images. The unpublished
`rom.sd_card_image`, `rom.usb_disk_image`, and `rom.sd_card_cid` fields are replaced
by these entries. Legacy fields report a migration error rather than silently
mounting different media. Other devices' CompactFlash configuration is unchanged.

The host's Actions menu and USB widgets expose Media Hub SD and Media Hub USB.
Select a configured entry, browse to an existing image, or eject. Browsing does
not invent a CID; use a configured SD entry when identity is needed. Swaps occur
while emulation is quiesced and signal hardware USB disconnect/reconnect. A
stale menu action cannot replace a more recently inserted or restored image.

Saved states include the image path/name, SD CID, USB device/endpoint state,
in-flight transfers, and remaining hub debounce time. Restore reconstructs the
saved devices, regardless of current launch selections. A missing/unopenable
saved image stops restore with an error. Keep the images at their saved paths.
Image contents are external writable storage: loading a saved state does not
roll back disk writes or detect externally replaced same-path content.

State format is now v14. Previous v13 snapshots, including other device types,
require a cold boot; they are not interpreted using the new USB layout.

The optional installer disk retains its existing USB descriptor and may mount
as SDMemory2. Use Install Applications in the normal guest UI with the authentic
Global Navigation App installer, then restart. Do not rename navigation DLLs or
set provisioning registry values manually. No navigation payload is distributed.

Release/Win32 production build and focused transport/restore checks pass,
including partial reads/writes, saved media/CID replacing current selections,
missing images, and debounce restoration. A full emulator snapshot restored
successfully and the resumed run displayed Navigation. The cold-boot run passed
native map/version/SD-security checks but still displayed Insert Nav SD Card;
the differing header behavior remains unresolved. Both runs hit the existing
GPU3D opcode C0173D00 halt. Sustained operation, map rendering, and routing remain
unverified.

Runtime validation used disposable copies of NAND from the earlier official
installation experiment. A complete installation from fresh NAND has not been
repeated with these changes. Local logs and probes are retained under
tmp/media_consistency_validation and are not included in the source changes.
