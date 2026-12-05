---
name: Repair Illustrator partial-read AI files
description: >-
  Use when an Adobe Illustrator .ai file opens with a partial-content dialog
  (“可能只是读取了这个文件的部分内容”), “too damaged to recover,” or logs Unable to read PGF.
  Diagnose PDF preview vs native PGF, and recover a usable file without
  overwriting the original.
---
# Repair Illustrator partial-read AI files

## What this is
A PDF-compatible `.ai` file is a PDF preview plus Illustrator’s private native data (PGF) hung off the page as `/PieceInfo /Illustrator`. Illustrator can render the preview but fail to re-read the PGF, showing:

- 「Illustrator 可能只是读取了这个文件的部分内容…」
- 「损坏得太严重，以致无法恢复」
- Logs: `Unable to read PGF`, `FileOpenError` `PGFs` / `PGFr`

This is often a reader/writer bug, not a wiped file. Illustrator 30.x (observed on 30.5.1) can write zstd-compressed PGF that it cannot read back, even immediately after a successful save.

## Hard rules
- Never overwrite the original or earlier versions. Work on copies only. Deliver under a new name beside the original (for example `原名-仅预览.ai`).
- Do not claim a file will open in Illustrator until the user has opened it.
- Tell the user plainly what will be lost before handing them a preview-only file.

## 1. Diagnose
1. Copy the `.ai` off to a work directory.
2. Confirm it is PDF-compatible: starts with `%PDF`, has a valid `xref` / `startxref` / `%%EOF`. If the PDF trailer is intact, the on-canvas preview can usually be recovered even when PGF is unreadable.
3. On the page object, look for `/PieceInfo<</Illustrator N 0 R>>` (spacing may vary; it is often jammed on as `/Type/Page/PieceInfo<<...>>`). Follow that to `/Private`, which holds `AIMetaData` plus `AIPrivateData1…N` in 64 KiB chunks.
4. Concatenate the private streams. Typical payloads:
   - `%AI24_ZStandard_Data` + zstd frame (`RoundtripStreamType` 2). The frame may have unknown content size (FHD `0x00`); use a streaming decompressor, not a decoder that requires a stated size.
   - `%AI12_CompressedData` + zlib (`RoundtripStreamType` 1). Compressed bytes usually follow the 20-byte tag immediately, with no newline.
   - Untagged plain PGF (`RoundtripStreamType` 0).
5. A complete PGF starts with `%!PS-Adobe-3.0` and ends with `%%Trailer` / `%%EOF`. Completeness does **not** mean Illustrator 30.x will re-ingest it.

## 2. Optional: try a native rewrap (often fails on 30.x)
If the PGF decompresses cleanly, you may rebuild the PDF wrapper around the same native program (zstd with or without content size, zlib, or uncompressed PGF still inside the PDF-compatible file). Keep `AIMetaData` unless you know it must change, chunk private data at 64 KiB, and fix the xref.

Do **not** save raw decompressed PGF as a classic `%!PS-Adobe-3.0` `.ai` and expect modern Illustrator to open it; that path has been rejected as “too damaged to recover.”

If one or two well-formed rewraps still show the same partial-read / PGF dialog, stop. The reader is rejecting the PGF itself; more compressor or newline tweaks rarely help.

## 3. Method that worked: strip `/PieceInfo`
This is the recovery to use when native rewrap fails, or when the user needs a file that opens now.

1. Start from a copy of the original PDF-compatible `.ai`.
2. In the page dictionary, remove the `/PieceInfo` entry (including the `/Illustrator N 0 R` child), leaving a valid page dict — for example `/Type/Page>>` instead of `/Type/Page/PieceInfo<</Illustrator 18 0 R>>`.
3. Rebuild `xref` offsets, `/Size` if needed, and `startxref`. Deleting those bytes shifts every later object; a stale xref will make the file unreadable.
4. You may leave the unused private objects in the file. Illustrator will not chase them without `/PieceInfo`.
5. Save as a new name, such as `原名-仅预览.ai`.
6. Optionally also write a clean preview PDF with `pdftocairo -pdf` (and SVG if asked).

Illustrator should then open the PDF artwork and skip the broken PGF.

## 4. What the user should be told
A `/PieceInfo`-stripped `.ai` or a preview PDF is **not** a full native repair. Lost or flattened: editable layers, live effects and appearance, native text engine stories, spot/custom colors as live swatches, symbols, brushes, and plugin state. They can work from the preview artwork, or try an older Illustrator if they still need the original native objects.

## 5. Hand-off
Put the new file next to the original (or attach it if a desktop copy is not approved). Leave the original untouched. Ask them to open the new file and say whether the dialog is gone.
