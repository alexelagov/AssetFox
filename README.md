# AssetFox

A free macOS app that checks, copies and inspects media files for people who
deliver video: editors, assistant editors, post producers.

It answers the questions that come up right before a delivery:

- Is there a black or frozen frame in one of these exports?
- Do the 16:9, 9:16 and 1:1 versions cut in the same places?
- Did every file copy across intact?
- What exactly is this file: codec, frame rate, bit depth, audio layout?

Everything runs on your Mac. Your media is never uploaded.

> **Status: alpha (0.4.3).** It is used on real post-production work, but expect
> rough edges, and please [report them](https://github.com/alexelagov/AssetFox/issues).

## What it does

| Tool | What you use it for |
|---|---|
| **Quality Check** | Play several exports in sync, step frame by frame, find black and frozen frames, and compare cuts against a reference. Export the findings as text. |
| **Ingest** | Copy from several sources to one destination, with a check before the copy, optional SHA-256 verification after it, and a TXT, CSV or JSON report. |
| **Duplicate Finder** | Find identical files, review them, then move the extras to quarantine or the Trash. |
| **Collect Media** | Gather the media a Premiere project (`.prproj`) or FCP XML uses, relink moved sources, and list what is missing. |
| **Media Info** | Read the technical details of video, audio, image, RAW, MOV and MXF files, and compare files side by side. |
| **`assetfox-cli`** | The same inspection and quality checks on the command line, with JSON output for scripts. |

## Install

You need macOS 15 or later.

**1. Get FFmpeg.** Quality Check uses `ffmpeg` and `ffprobe`. With
[Homebrew](https://brew.sh):

```bash
brew install ffmpeg
```

Without FFmpeg the app still opens, and Quality Check tells you it is missing.

**2. Build the app.** You need Xcode 16 or later.

```bash
git clone https://github.com/alexelagov/AssetFox.git
cd AssetFox
bash build.sh
```

This puts `AssetFox.app` and `AssetFox-macos.zip` on your Desktop.

The app is not notarized by Apple. If macOS blocks the first launch, open
System Settings > Privacy & Security and choose **Open Anyway**.

## Command line

The command-line tool needs only Apple's Command Line Tools, not full Xcode.

```bash
swift build -c release --product assetfox-cli

# Is everything it needs installed?
.build/release/assetfox-cli doctor --pretty

# What is this file?
.build/release/assetfox-cli inspect --pretty master.mov

# Check two exports against a reference
.build/release/assetfox-cli qc --reference master_16x9.mov --pretty social_9x16.mp4 social_1x1.mp4
```

Every command prints one JSON object. The full format is in [docs/CLI.md](docs/CLI.md).

## Privacy

A build you make from this repository sends nothing: it has no analytics
address or key in it.

Release builds made by the maintainer can send anonymous usage counts, such as
"a quality check finished" and how many findings it had. They never include
file names, paths, project names, media or anything you type. You can turn this
off in **About > Share anonymous usage analytics**. The complete list of events
is in [`TelemetryService.swift`](AssetFox/Sources/Telemetry/TelemetryService.swift).

## Contributing

Bug reports, ideas and pull requests are welcome. Start with
[CONTRIBUTING.md](CONTRIBUTING.md), which also has the code map. For security
problems, follow [SECURITY.md](SECURITY.md) and do not open a public issue.

## License

AssetFox is open source under the [Apache License 2.0](LICENSE). You can use,
change and share it, including commercially. The license does not cover the
AssetFox name or icon.

It includes MediaInfoLib by MediaArea.net SARL, under the BSD 2-Clause License.
See [NOTICE](NOTICE) and [OpenSourceLicenses.txt](AssetFox/OpenSourceLicenses.txt).
