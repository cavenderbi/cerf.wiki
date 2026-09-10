> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/nav_install_experiment_20260904/README.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Authorized official navigation installer experiment

User authorized beginning this experiment on 2026-09-04. All mutable images
and executable outputs live in this directory. Original images are not passed
to the experiment executable. `baseline_clone_hashes.json` records independent
source/copy SHA-256 verification for NAND, SEC, and A4 media before boot.

The complete official EA5T-14F657-AG ZIP is carried unchanged in a disposable
MBR/FAT32 image. `install.lst` is a navigation-only manual-selection manifest
derived from the official package selector syntax and ZIP path. It is a test
selection list, not claimed to be a byte-identical official outer update list.
No AutoInstall option is present. The ZIP's own install.lst, setup DLL, and
1,253-file payload are unchanged.

The temporary stack source change is guarded by CERF_NAV_INSTALL_EXPERIMENT.
It redirects the hardcoded A4 media path to the clone and attaches the standard
existing UsbMassStorageDevice on the hub's existing second port. USB device
descriptors, SD CID handling, debounce/event behavior, Nav return values, and
guest registry are not altered by this build change. Prior bridge source is
retained as ford_sync2_usb_sd_bridge.cpp.before. Build output is in bin and
intermediate output in obj; the baseline cerf.exe is not overwritten.

The preserved original NAND is the complete before-image of runtime registry
state. A decoded mutable-registry export is not yet available; static .rgu
defaults must not be represented as that export. Runtime logs will be collected
before the manual install selection and on any subsequent reboot.

Rollback: shut down the identified experiment instance, then discard only this
directory's disposable run images if desired. Keep original baseline images and
reports. Never copy E-drive's zero-byte NavPlugin into any image.
