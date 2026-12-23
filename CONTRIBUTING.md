# Contributing to AssetFox

Thank you for helping. Small, focused pull requests are the easiest to review.
For a larger change, open an issue first so we can agree on the approach.

## Reporting a bug

Include the AssetFox version (shown in **About**), your macOS version, what you
did, and what happened. Remove client names, project names and file paths from
logs and screenshots before you post them.

## Working on the code

Open `AssetFox.xcodeproj` in Xcode 16 or later.

| Where | What |
|---|---|
| `AssetFox/Sources/Root` | Window and sidebar navigation |
| `AssetFox/Sources/QualityCheck` | Quality Check |
| `AssetFox/Sources/Ingest` | Ingest |
| `AssetFox/Sources/CollectMedia` | Collect Media: parsers, relinking, views |
| `AssetFox/Sources/MediaInfo` | Media Info and the MediaInfoLib bridge |
| `AssetFox/Sources/Services`, `Models`, `Views` | Duplicate Finder and shared views |
| `AssetFox/Sources/Runtime` | Finding `ffmpeg` and `ffprobe` |
| `AssetFox/Sources/Telemetry` | Anonymous usage counts |
| `cli/Sources` | `assetfox-cli`, which reuses the app's engines |

`Package.swift` builds only the command-line tool and the tests. If you add a
file at the top level of the repository, add it to `exclude` there too.

## Before you open a pull request

```bash
swift run assetfox-tests
swift build -c release --product assetfox-cli
```

Both work with Apple's Command Line Tools. The tests are an executable, not an
XCTest bundle, because Command Line Tools do not include XCTest. If you changed
the app itself, also build it with `bash build.sh` and walk through the relevant
part of [docs/SMOKE_TEST.md](docs/SMOKE_TEST.md).

Do not commit FFmpeg binaries, built apps, telemetry keys or real client media.

## More documentation

- [Command-line tool](docs/CLI.md)
- [FFmpeg tools](docs/FFmpeg-Tools.md)
- [MediaInfoLib](docs/MediaInfoLib-Embedding.md)
- [Telemetry in release builds](docs/telemetry-build.md)
- [Release checklist](docs/PUBLIC_RELEASE_CHECKLIST.md)

## License of contributions

Contributions are accepted under the [Apache License 2.0](LICENSE), as its
section 5 describes.
