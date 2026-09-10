# CERF — cavenderbi fork notes

Personal reference and research documentation for [cavenderbi/cerf](https://github.com/cavenderbi/cerf), a fork of [gweslab/cerf](https://github.com/gweslab/cerf).

## Start here

- [Contributor onboarding and architecture](Onboarding): boot, services, JIT, memory, devices, display, state, and a SYNC 2 walkthrough.

- [Reference](Reference): CE application toolchain setup, GPU binning/depth/dithering, GPS signals and instrument-cluster research.
- [User guides](User-guides): configuration, command line, networking, input, ROMs and ActiveSync.
- [SYNC 2 research](SYNC-2-research): ILP/VMCU protocols, vehicle signals, navigation, removable media and archived reference notes.
- [GPU research](GPU-research): rendering investigations, physical-probe evidence, experiments and validation reports.

## About these notes

Imported from `docs/` and `tmp/` on 2026-09-10. Each page records its source path. Research notes preserve historical findings, proposals and caveats; an old “passed” or “unsupported” statement describes the original experiment, not necessarily the current fork. The instrument-cluster note was an uncommitted local document at import time.

The wiki has its own Git history. New documentation belongs in this wiki, with Mermaid diagrams and separate documentation commits. Imported documentation under `docs/` remains in the code checkout; verified imported `tmp/` documentation copies were removed after migration. Their recorded paths are provenance. Raw logs, ROMs, binaries, downloaded source trees, duplicate worktree copies and PR submission drafts are excluded. Paths to local evidence remain references to the original checkout, not downloadable wiki attachments.

For the live project website, downloads, supported boards and changelog, see [cerf.cx](https://cerf.cx/). General guides here are snapshots of its source documentation. [Import inventory](Import-inventory) records the copied files and source hashes.
