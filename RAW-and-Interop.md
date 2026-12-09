# RAW & interop

## RAW previews

Cullimingo is **not** a RAW developer — it never demosaics for you. To stay
fast, it extracts the **embedded JPEG preview** that cameras write into every
RAW file, using **LibRaw** through C/C++ FFI (no Rust). That preview is what you
see in the grid and loupe, and what a RAW **export** writes out.

Thumbnails are decoded and resized off the UI isolate through **libvips**, into
a two-tier disk cache keyed by content hash + mtime + orientation. The UI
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

## Hand-off

- Drag originals straight to Finder.
- Send to / pull client ratings back from a
  [ContactSheet](https://github.com/nielsfranke/contactsheet) gallery.

> Export look ≠ Capture One / Lightroom look — Cullimingo writes the embedded
> preview, not a developed render, so don't expect a colour match with your
> RAW developer.
