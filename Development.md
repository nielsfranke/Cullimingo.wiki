# Development

Cullimingo is one Flutter codebase targeting **macOS** and **Linux** (Windows
later). Heavy work — decode, encode, hash, large file I/O, XMP — runs on a
background isolate pool; the UI isolate only ever receives results.

## Toolchain

- **Flutter** 3.44.x (stable, Impeller) · **Dart** 3.12+
- State: **Riverpod 3** with codegen (`@riverpod`)
- Read model: **drift** (typed SQLite); the filesystem + XMP sidecars are the
  durable truth
- RAW: **LibRaw** via C/C++ FFI (no Rust) · thumbnails: **libvips**

## Native dependencies

Both platforms need LibRaw and libvips for RAW/thumbnail decode:

```bash
# macOS
brew install libraw vips        # plus Xcode + CocoaPods

# Debian/Ubuntu
sudo apt install clang cmake ninja-build pkg-config libgtk-3-dev \
     liblzma-dev libstdc++-12-dev libraw-dev libvips-dev
```

## Run

```bash
flutter pub get
dart run build_runner watch --delete-conflicting-outputs   # keep running
flutter run -d macos      # or: flutter run -d linux
```

Keep `build_runner watch` running: after editing any `@riverpod`, `freezed`,
drift table or JSON model it regenerates the `*.g.dart` / `*.freezed.dart`
files. **Never hand-edit generated files.**

## Before every commit

Enforced by the lefthook git hooks:

```bash
dart format lib test && flutter analyze && flutter test
```

## Build

```bash
flutter build macos      # or: flutter build linux
```

## Where things live

Feature-first + layered: `core/`, `features/<name>/{data,domain,presentation}`,
`shared/`. See
[ARCHITECTURE.md](https://forgejo.nielsbox.cc/niels/Cullimingo/src/branch/main/ARCHITECTURE.md)
for the full map and
[BUILD_PLAN.md](https://forgejo.nielsbox.cc/niels/Cullimingo/src/branch/main/BUILD_PLAN.md)
for the phased plan and stack rationale.
