> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/sync2_media_consistency_scope.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# SYNC 2 removable-media consistency scope

Proposal only; no implementation or PR posting. Scope the existing USB PR around
CERF's CompactFlash configuration/UI conventions, without rewriting PCMCIA or
implementing other SoCs' currently empty SD/USB controllers.

## Configuration and ownership

- Add `additional_packages.sd_cards` and `additional_packages.usb_disks`, following
  CF's `file`, `name`, and `insert_on_launch` entries. SD entries additionally
  accept optional `cid` (exactly 32 hex digits). CID belongs to the selected media,
  not a global reader default. Ordinary USB disks do not need it.
- For the current board's one SD slot and one USB disk port, reject multiple
  launch selections for the same slot. Do not silently select the first entry.
- Device-relative image paths use the existing resolver; manual browsing may
  select an absolute path. Open existing files only, writable as today; display
  an actionable error if opening fails. Missing media never creates an image.
- Replace the unmerged PR's `rom.sd_card_image`, `rom.usb_disk_image`, and
  `rom.sd_card_cid` configuration, updating documentation and disposable configs.
  No permanent compatibility layer is proposed for unpublished fields.
- Keep disk ownership and CID together in one media binding owned by the
  attached storage device (or its immediate slot owner), so replacing a device
  cannot leave a reference to a closed/reused DiskImage. Avoid a general new
  abstraction spanning CF, NAND, SD, USB, and ATA.
- Add friendly package category labels in launcher/bundles.py; reuse existing
  package enumeration/download behavior. No proprietary packages are added.

## Insert/eject controls

- Expose SD and USB storage controls through HostWidget/HostWidgetRegistry, using
  the existing USB/storage groups, file dialog and configured-media menu patterns.
  Show the current media name and allow insert/eject. Selecting another configured
  SD image selects its paired CID; a manually selected image has no inferred CID.
- Apply changes while the emulator/host scheduler is quiesced. Match PCMCIA's
  generation guard so a stale menu action cannot eject a newer selection.
- Use USB port/hub connection-change reporting. Preserve the validated board
  topology, descriptors, and hardware debounce behavior; do not synthesize Nav
  events or substitute registry/plugin results.
- Keep the PR's present attachment semantics for the first implementation.
  Modelling a permanently connected reader with independently removable media
  would need grounded SCSI no-media/unit-attention behavior and is a separate
  hardware-fidelity task, not an incidental UI change.

## Correct saved-state restoration (required together)

- Frame each saved USB device body and include a stable device kind plus media
  binding (path and optional CID). Persist hub topology/port count and distinguish
  a resident device from a temporarily disconnected port.
- Reconstruct the saved device tree before applying endpoint/controller state.
  Compare both device kind and binding. Saved empty ports remove startup media;
  changed launch configuration must not silently substitute a different image.
- Restore USB address, configuration, endpoint stalls, hub port status/change
  bits, transport phase, pending IN bytes/offset, partial OUT data and command
  state. Bound decoded lengths and report truncated/malformed state cleanly.
- Restore force-detach state and remaining debounce timing; do not restart a
  fresh 17-second sequence on every resume. Start workers only after bindings
  and protocol state are restored, using the existing quiesce/restore lifecycle.
- Missing/unopenable saved images must stop restore with a clear failure before
  the guest resumes. Do not silently resume with empty or replacement media.
- Image contents remain external writable storage, as with existing CF. This
  does not introduce disk snapshots or promise rollback of writes. A same-path
  file replaced externally cannot be authenticated solely by path/CID; document
  that limit rather than claiming content identity.
- Use the existing state compatibility/version mechanism to reject older USB
  layouts. If the global format version must change, explicitly note that older
  snapshots for other devices will also require cold boot. Do not silently read
  the old unframed layout as the new one.

Evidence: UsbHostPort currently saves IsConnected only, conditionally consumes
the child body, and has no saved binding. UsbMassStorageDevice omits its buffers
and base USB state. UsbHub omits base USB state. The board debounce thread has no
saved timing. PCMCIA frames type/binding/body, but its current recreation check
only compares type; that same-type/different-image case must not be copied.

## Change areas and sequencing

1. Media entries and ownership: core/device_config.h, core/config_loader.cpp,
   core/sd_card_cid.h, Ford Media Hub/reader, launcher/bundles.py, usage docs.
2. Restore completeness: peripherals/usb/{usb_device,usb_host_port,usb_hub,
   usb_mass_storage_device}, i.MX51 host restore ordering, board debounce,
   state compatibility handling. Keep the factory small and limited to actual
   USB device kinds; do not build a speculative plugin framework.
3. Insert/eject UI: board slot widgets plus existing host-widget/file-dialog
   facilities, wired through the same binding/attach path used at startup.

These are dependency-ordered implementation commits within the USB PR, not three
independently complete features. Restore correctness is required before calling
media handling consistent. No PCMCIA refactor or unrelated GPU/SoC work belongs
in this change; record PCMCIA's binding-check issue separately.

## Acceptance evidence

- Two configured SD images retain distinct CIDs; an image without CID still
  serves ordinary storage while its vendor CID query fails.
- Missing files, invalid CID and conflicting launch selections report errors
  without creating files or opening original baseline media.
- Insert/eject/reinsert follows hardware port notifications and the driver can
  enumerate media again; stale UI actions cannot affect a replacement.
- Save/resume with empty ports, both occupied ports, a changed launch image/CID,
  and missing saved media follows the saved binding or fails clearly.
- Save/resume during partial READ/WRITE and during debounce preserves byte order,
  transport progress and timing; restored addresses still route to devices.
- Existing CompactFlash behavior is unchanged. Production build passes.
- With disposable installed NAND and matching media/CID, native map/version/
  security checks and Navigation still succeed. A fresh official installation
  using this branch remains a separate required end-to-end validation task.
- Keep probes, test harnesses, logs and image evidence outside committed history,
  following the user's request to remove tests from the PR. Record exact build
  identities and validation limitations; do not claim GPU stability/routing.

## Explicit exclusions

No speculative registry, descriptor, guest-event or NavPlugin-return changes;
no GPU fixes; no complete SD protocol emulator; no arbitrary USB peripheral
browser; no global storage-framework rewrite; no CF backend migration; no new
read-only/COW mode or automatic whole-image hashing. Preserve all baseline images.
