# RAW & interop

## RAW previews

Cullimingo is **not** a RAW developer — it never demosaics for you. To stay
fast, it extracts the **embedded JPEG preview** that cameras write into every
RAW file, using **LibRaw** through C/C++ FFI (no Rust). That preview is what you
see in the grid and loupe, and what a RAW **export** writes out.

Thumbnails are decoded and resized off the UI isolate through **libvips**, into
a two-tier disk cache keyed by path, file size and modification time. The UI
isolate never blocks on decode.

Both libraries are loaded at runtime (`libraw`, `libvips`), preferring copies
bundled inside the packaged app over Homebrew/system paths.

## XMP round-trip

Cullimingo reads and writes **XMP sidecars** so your marks travel to and from
Capture One and Lightroom:

| Mark | Round-trips via XMP? |
| --- | --- |
| Star rating (1–5) | ✅ yes — standard `xmp:Rating` |
| Colour label | ✅ yes — standard colour label |
| Keywords | ✅ yes |
| Pick / reject flag | ⚠️ **not** a portable XMP field |

Pick/reject has no interoperable XMP representation (Lightroom's flags don't
survive the trip), so Cullimingo stores it under a **private `cullimingo:`
namespace** in the sidecar. Your picks are preserved, but other apps won't show
them.

Embedded XMP inside the file is read too. A **re-sync** adopts edits made
elsewhere and **flags conflicts** where your marks and the sidecar disagree,
rather than silently overwriting either side.

### Your other apps' data is safe

Writing a mark **merges** into the sidecar instead of replacing it: only
Cullimingo's own fields change, so Lightroom develop settings, crops, GPS and
hierarchical keywords living in the same `.xmp` pass through untouched (and the
write is atomic — temp file + rename). Reading is just as forgiving: ratings
and labels written by exiftool or digiKam are picked up whether they're stored
as XMP attributes or elements, and even when split across several
`rdf:Description` blocks. A rotation made in Lightroom (`tiff:Orientation`) is
adopted on the next sync rather than being overwritten.

### JPEGs and Lightroom Classic

Lightroom Classic reads `.xmp` sidecars only for RAW files; for a JPEG it
reads just the metadata inside the file. Since 1.16.0, **Settings → JPEG
metadata → Also write ratings, labels and keywords into JPEG files** makes
Cullimingo update the XMP inside each JPEG you mark as well (the sidecar is
still written). Only rating, colour label, pick/reject and keywords change:
the image data is never re-compressed, and copyright, creator, location and
every other field already in the file stay as they were. It's off by default,
because otherwise Cullimingo never modifies your originals. In Lightroom,
*Metadata → Read Metadata from Files* picks the marks up for photos that were
already imported.

For JPEGs you rated **before** turning the setting on, use **More → Write
marks into JPEG files…** (since 1.16.1): it copies the marks of every marked
JPEG in the folder into the file in one go, after asking. JPEGs without any
mark are left alone, and running it twice changes nothing the second time.

## darktable

**Share your marks.** Turn on **Settings → darktable → Write sidecars the way
darktable reads them** (since 1.17.0, off by default). Marks then go to
`IMG_0001.CR2.xmp`, the name darktable looks for, instead of `IMG_0001.xmp`. A
reject is saved as rating −1 and colour labels as darktable labels, so darktable
shows your stars, rejects and colours when it imports the folder. Picks stay
private to Cullimingo.

To load changed marks into an *existing* darktable library, enable
[checking for updated XMP files on startup](https://docs.darktable.org/usermanual/5.8/en/overview/sidecar-files/sidecar/)
in darktable and accept the updates.

**See darktable's edits** (since 1.19.0). Open the folder, or refresh it with
`Ctrl+R` / `⌘R` after working in darktable:

- `dt ✓`: the original's XMP reports a darktable edit.
- `dt ?`: the history is inconclusive.
- `+N`: the photo has N darktable duplicates. Click it in the grid, loupe or
  inspector to rate, flag or label each one. This saves directly to the numbered
  XMP files.

Previews don't render darktable edits, and grid shortcuts and filters still
apply to the original. Remove individual duplicates in darktable.

**Clean up leftovers** (since 1.21.0). If you deleted an original, **More → Find
orphaned XMP files…** checks the open folder for files like `IMG.CR2.xmp` and
`IMG_01.CR2.xmp` without a photo. It follows the subfolder setting and works
even when no photos remain. You can copy each path or reveal the XMP in your
file manager. The photo may still be in the Trash or in `_Rejected`. The check
leaves all files untouched and skips ambiguous names like `IMG.xmp`.

## Hand-off

- Drag originals straight to Finder.
- Send to / pull client ratings back from a
  [ContactSheet](https://github.com/nielsfranke/contactsheet) gallery.

> Export look ≠ Capture One / Lightroom look — Cullimingo writes the embedded
> preview, not a developed render, so don't expect a colour match with your
> RAW developer.
