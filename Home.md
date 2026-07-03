# Cullimingo — user guide

**Cullimingo** is a fast, open-source, cross-platform **photo-culling** app in
the spirit of Photo Mechanic. The job is simple and the whole app is built
around doing it quickly: **ingest → cull → filter → export → hand off.**

A flamingo is nature's culler — a *filter feeder* that pumps in huge volumes,
ejects the water and mud, and keeps only what's worth keeping. That's the job:
get through thousands of frames and keep the keepers, fast.

> Cullimingo is **not** a RAW developer, not a forever catalog, and there is
> **no AI culling** in v1.

## The cull, step by step

1. **Open a folder** of RAWs and/or JPEGs (`⌘/Ctrl-O`, or the *Open folder*
   button). Each folder opens as its own tab. Thumbnails decode in the
   background — the grid never blocks while it fills in.
2. **Rate, flag and colour** with the keyboard as you arrow through the grid:
   `1`–`5` for stars, `0` to clear, `P` / `X` for pick / reject, `6`–`9` for
   colour labels.
   Marks persist instantly. See [Keyboard](Keyboard) for the full map.
3. **Look closer** — `Enter` / `F` opens the full-screen **loupe** (zoom, pan,
   neighbour prefetch); `C` opens a **compare** view for 2-up / n-up decisions;
   `B` groups a burst.
4. **Filter down** — the quick-filter bar filters live by rating, flag, colour,
   keyworded or selected, each with a running count. Save named **selections**,
   or `⌘F` to find by a pasted filename list (e.g. a Picdrop/CSV pick list).
5. **Export** — a non-modal background export (resize / quality / sharpen /
   rename template / size cap) runs on an isolate pool so you can **keep culling
   while it runs**. RAW exports use the embedded preview.
6. **Hand off** — drag the originals straight to Finder, or send to / pull
   client ratings back from a
   [ContactSheet](https://forgejo.nielsbox.cc/niels/ContactSheet) gallery.

## What's in the box

- Virtualized, Aftershoot-style dark grid with multi-select, batch marking, a
  right-click palette and multi-folder tabs.
- Full-screen loupe and a 2-up / n-up compare view, both keyboard-cullable.
- Real filtering + saved selections + find-by-filename.
- Verified (SHA-256) card **ingest** with a token-based rename template,
  dual-destination and auto card-detect.
- **XMP interop**: rating + colour + keywords round-trip with Capture One and
  Lightroom; re-sync adopts external edits and flags conflicts. See
  [RAW & interop](RAW-and-Interop).
- **Captioning for journalists**: a full IPTC Core editor (single photo or
  batch), saved templates with named snapshots, Photo-Mechanic-style
  `=code=` replacements and multi-field "hot codes", IPTC Subject
  Code / Media Topics, and offline GPS→city reverse geocoding. See
  [Captioning & delivery](Captioning-and-Delivery).
- **Wire delivery**: export straight to an FTP / FTPS / SFTP server, not just
  a local folder — saved servers, live connection test, retry-on-failure. See
  [Captioning & delivery](Captioning-and-Delivery).
- Metadata inspector, burst & duplicate grouping (perceptual-hash "find
  similar"), RAW+JPEG pairing, configurable shortcuts, performance presets, an
  in-app log viewer and reopen-last-folders.

## More

- 🖼️ [Screenshots](Screenshots) — grid, loupe, compare, inspector
- ⌨️ [Keyboard](Keyboard) — the full keyboard map
- 🎞️ [RAW & interop](RAW-and-Interop) — LibRaw, libvips and XMP
- ✍️ [Captioning & delivery](Captioning-and-Delivery) — IPTC templates, hot codes, wire transmission
- 🛠️ [Development](Development) — build and run from source
- 🏗️ [Architecture](https://forgejo.nielsbox.cc/niels/Cullimingo/src/branch/main/ARCHITECTURE.md)
  · 🗺️ [Build plan](https://forgejo.nielsbox.cc/niels/Cullimingo/src/branch/main/BUILD_PLAN.md)
