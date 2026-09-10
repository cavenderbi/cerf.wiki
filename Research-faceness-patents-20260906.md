> Historical research; findings and proposals may have been superseded. Imported 2026-09-10 from `tmp/faceness_patents_20260906.md`. Local paths refer to the original CERF checkout; binaries, logs and test programs are not included.

# Faceness patent search, 2026-09-06

Read-only bounded search for full Z430 faceness semantics. No code changes or restricted-path recommendation. No exact RESET/FETCH, bit ordering, cursor advancement, or flush specification was found in the inspected patents.

## Useful conceptual lead

[US20150187117A1, Optimized multi-pass rendering on tiled base architectures](https://patents.google.com/patent/US20150187117A1/en#p-0059), Qualcomm, priority 2013-12-27, paragraph **[0058]** (HTML element `p-0059`), describes a front/back faceness stream with one bit per triangle, and extension to per-bin visibility. The following paragraphs [0059]–[0060] discuss compressed visibility streams and their production during binning. This is useful evidence that a faceness stream is distinct from arbitrary bin-coordinate data, but it is later conceptual architecture, not a Z430 programming specification. It gives no bit polarity/order, degeneracy treatment, RESET/FETCH sequencing, or PA_SU_FACE_DATA mapping. Local HTML: `tmp/faceness_patent_20150187117.html`; exact paragraph number was verified from the original HTML, not inferred from Google's extracted line numbers.

## Earlier citations followed

- [US10089774B2, Tessellation in tile-based rendering](https://patents.google.com/patent/US10089774B2/en), Qualcomm, priority 2011-11-16. Abstract and Figures 4–5 describe separate input/output visibility streams for tessellated primitives. This is explicitly a tessellation architecture and therefore cannot establish Z430's non-tessellated faceness storage or commands. Its backward citations led to the 2007 Qualcomm item below.
- [WO2008101210A2, Efficient 2-D and 3-D graphics processing](https://patents.google.com/patent/WO2008101210A2/en), Qualcomm, priority 2007-02-16. Paragraph **[0045]**, within HTML element `p0037`, configures the depth engine for 2D by disabling backface culling/color/depth test and using stencil operations. The text does not describe a faceness stream or RESET/FETCH. Local HTML: `tmp/faceness_patent_WO2008101210.html`. Target-era date alone is not evidence of matching hardware behavior.
- [US20130135329A1, Switching between direct rendering and binning in graphics processing](https://patents.google.com/patent/US20130135329A1/en), Qualcomm. Inspected visibility-stream context and backward citations; no faceness term or register semantics found. This led to the depth-cache patent below.
- [US8089486B2, Tiled prefetched and cached depth buffer](https://patents.google.com/patent/US8089486B2/en), Qualcomm, priority 2005-03-21. Abstract and Figure 1 describe depth cache/prefetch and raster stages. No faceness stream was found. A depth-prefetch patent cannot document VGT faceness-fetch semantics merely because both use the word fetch.

## Search scope and limits

Searched combinations of faceness, faceness stream, RESET, FETCH, ATI, Qualcomm, binning, backface, and target-era dates; examined backward citations rather than assuming a later Adreno patent described Z430. Generic search also surfaced ATI R400 sequencer exhibits marked confidential/protective-order material. Those were not pursued or used as implementation evidence; their subject is a different pipeline and the snippets do not document the target command anyway. No implementation conclusions derive from those search snippets.

The patent lead improves the hypothesis from merely allocation-ratio evidence to an independently described **per-triangle** conceptual stream. It does not resolve whether Z430 reserves bits for vertex slots, packs only assembled primitives, or advances on degenerates and draw boundaries. Guest allocation size `bin_capacity >> 3` is compatible with more than one packing scheme and must remain separately labeled guest-derived evidence.

## Conclusion for full support

Patents found here do not close the full implementation gaps. A vendor command/PA/VGT programming specification or a physical-unit experiment observing both the face-data buffer and dependent draws is still needed for exact producer/consumer semantics. Required observations remain bit polarity/order, primitive/degenerate advancement, reset origin/timing, FETCH mode, face-write/kill behavior, and fence/flush visibility. No claim of nonexistence outside this bounded search is made.
