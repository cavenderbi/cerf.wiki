> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/dither_probe_output_tests/findings.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Dither output failure

The physical log reaches case999 readback without GL error, then output_failed=1. The directory has999 complete16384-byte images (0000..0998) plus probe.txt. USB dir/x shows case0990..0998 mapped to CASE~991.RGB..CASE~999.RGB and30,788,206,592 bytes free. Alias evidence is saved in usb_shortnames.txt.

Conclusion: high-confidence exhaustion of this CE FAT long-name alias family. Exact failing API/error is unavailable because v2 did not log output error details. No claim of a measured ERROR_* value is made.

Official permitted API documentation: https://learn.microsoft.com/en-us/previous-versions/windows/embedded/aa517318(v=msdn.10), Remarks/Files recommends uppercase8-character names and3-character extensions. This page does not state a999 alias limit; that bound comes from returned artifacts, not a claimed quotation.

Fix commit8376bbdc0fec8f9ac608e5a1a04716b103fb170e uses CASE0000.RAW..CASE1613.RAW, unchanged RGBA8 payload. Detailed CreateFile/WriteFile/FlushFileBuffers/CloseHandle failures are recorded when log remains writable; last output operation/error appears in popup. Short successful writes use error0 and actual/required counts.

Run main_test.cmd and gpu_test.cmd in this directory with native C:/Windows/System32/cmd.exe. They passed output failure injection and all1614 unchanged measurement paths. Tests are uncommitted. ARM CE build succeeded; physical rerun pending.

Final executable SHA256 BE14D9D30DFFA189B30FFFD004DE825876D648B0D88F75CDCE66613FFD8461EE (24576bytes).
