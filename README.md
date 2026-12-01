# C00KUP

**Record your beat session in FL Studio and get a vertical video ready for Reels and TikTok. Free and open source, by [808College](https://808college.art).**

C00KUP is a plugin you put on the Master of FL Studio. You hit Record, make your beat, hit Stop, and it hands you a 1080×1920 MP4: your camera on top, the FL Studio window below, the master audio in sync. No screen recorder, no editing app, no export dance.

![C00KUP plugin](docs/interface-plugin.png)

*Versão em português: [README.pt.md](README.pt.md)*

## Why

Independent producers have to post content to get heard, and most of us don't have the time or the budget to edit video after every session. C00KUP turns the session itself into the post.

## What it does

- **VST3 + AU plugin** (JUCE 8) for the FL Studio Master: LUFS loudness, L/R meters, video controls, live 9:16 preview, Record / Stop / Open folder / Clear folder.
- **C00KUP Engine** (Swift, runs in the background with no Dock icon): captures the FL Studio window with ScreenCaptureKit and your camera, swaps the background, applies optional retro effects, and exports the synced MP4.
- Records the master in WAV 48 kHz alongside the video.
- Final videos go to `~/Movies/C00KUP/`, raw takes to `~/Movies/C00KUP/Brutos/`.

## Requirements

- macOS (Apple Silicon or Intel)
- FL Studio with VST3 or AU support
- A camera (built-in or USB)

## Install

1. Download the latest `C00KUP-v….pkg` from the [Releases](../../releases) page and double-click it.
2. If macOS says it can't verify the developer: click **Done**, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to C00KUP.
3. Follow the installer.

**First run:** open FL Studio, rescan plugins (**Options → Manage plugins → Find more plugins**), and load **C00KUP (808College)** on the Master track. macOS will ask for **Screen Recording** permission for *C00KUP Engine* and for **Camera** access. Allow both, close the plugin window, wait 3 seconds and open it again.

Full install and uninstall notes: [`packaging/LEIA-ME.txt`](packaging/LEIA-ME.txt) (Portuguese).

## Build from source

Every push runs [`.github/workflows/build.yml`](.github/workflows/build.yml) on a GitHub-hosted Mac: it builds a Universal binary, signs it ad hoc, validates the Audio Unit with `auval`, runs the engine self-test and publishes the installer to Releases.

To build locally on a Mac with Xcode and CMake:

```bash
# Plugin (JUCE is fetched automatically)
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
cmake --build build --config Release

# Engine
cd engine && swift build -c release --arch arm64 --arch x86_64
```

## Project structure

```
plugin/          JUCE plugin (C++). plugin/Assets: embedded OFL fonts and SVGs
engine/          Swift engine (SwiftPM) and app icon
packaging/       Installer scripts and notes shipped in the zip
design-c00kup/   Design package (SPEC.md is the source of truth for the UI)
docs/            Decisions log (DECISOES.md) and screenshots
```

## Contributing

Bug reports, feature ideas and pull requests are welcome. Open an issue first for bigger changes so we can talk it through. If you make beats with it, tag [@808college](https://instagram.com/808college) on Instagram.

## License

C00KUP is released under the **GNU Affero General Public License v3.0**. See [LICENSE](LICENSE).

It uses the [JUCE](https://juce.com) framework under its AGPLv3 option, and the Schibsted Grotesk and Martian Mono fonts under the SIL Open Font License.

Made by Frederico Raminhos · [808College](https://808college.art)
