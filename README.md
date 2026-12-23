# tiny-poe2smoother for macOS

[![macOS ARM64](https://github.com/vlmrv/tiny-poe2smoother/actions/workflows/macos.yml/badge.svg?branch=macos-arm64)](https://github.com/vlmrv/tiny-poe2smoother/actions/workflows/macos.yml)

Unofficial native Apple Silicon (ARM64) port of [tiny-poe2smoother](https://github.com/kengzzzz/tiny-poe2smoother) for Path of Exile 2.

Reduce visual clutter, adjust effects and potentially improve FPS. The app modifies local game data and provides **Restore** to undo supported changes. No Windows compatibility layer is required for the native macOS game client.

![tiny-poe2smoother interface (upstream demo)](assets/readme-demo.gif)

*Interface preview from the original project.*

## Compatibility

| Platform / client | Status |
| --- | --- |
| Apple Silicon (ARM64) | Native build and launch verified |
| Native standalone macOS client (official DMG) | Tested with Apply and Restore; PoE 2 1.0.1 launch and Apply verified by the fork maintainer |
| macOS 13+ (Ventura or later) | Deployment target only; compatibility across all macOS versions is unverified |
| Intel Mac | Not validated |
| Steam, Wine, CrossOver and Whisky installations | Experimental discovery; not validated end to end |

This port is based on upstream v0.11.0 and is currently experimental. One Apple Silicon user confirmed that the application launches, Apply and Restore work on the real native game installation, and FPS improved. The fork maintainer also confirmed that the existing app launches and applies patches successfully after updating PoE 2 to version 1.0.1. Performance gains vary with hardware, settings and game updates.

> [!WARNING]
> This is an unofficial tool. Section 7.2 of the [Path of Exile Terms of Use](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy) restricts modifications to the game client or its data without prior written approval from Grinding Gear Games, outside permitted normal gameplay. Unauthorized use may put your account at risk. Use only with the publisher's authorization.

## Download and install

### Prebuilt application (macOS ARM64)

Download the latest macOS prerelease from [GitHub Releases](https://github.com/vlmrv/tiny-poe2smoother/releases).

1. Download `tiny-poe2smoother-macos-arm64.zip` from the release's Assets section. The release also includes matching source and SHA-256 checksums.
2. Optionally verify the downloaded application and source archives with `shasum -a 256 -c SHA256SUMS` from a directory containing all three files.
3. Unzip the application archive and move **Tiny PoE2 Smoother.app** to Applications.
4. Double-click the app in Finder. macOS may block the first launch because the app is ad-hoc signed and has not been notarized by Apple.

### First launch on macOS

The package has no Developer ID signature or Apple notarization. If Gatekeeper blocks the app as coming from an unidentified developer, only proceed if you trust the download and have verified its integrity. Follow [Apple's instructions](https://support.apple.com/en-us/102445):

1. Attempt to open Tiny PoE2 Smoother once, then dismiss the warning.
2. Open **System Settings → Privacy & Security** and scroll to the Security section.
3. Find the message about Tiny PoE2 Smoother and choose **Open Anyway**, if available.
4. Review the prompt, confirm you want to open the app, and authenticate if requested.

This creates an exception for this application. Keep Gatekeeper enabled. If macOS reports malware or a damaged app, do not override that warning. Download a fresh copy or build from source. A valid ad-hoc signature and matching checksums do not establish publisher identity or guarantee safety.

After the first launch, the app can be opened from Finder, Spotlight or the Dock without Rust, Cargo, Rosetta or a terminal.

### Automated builds

The [macOS ARM64 workflow](https://github.com/vlmrv/tiny-poe2smoother/actions/workflows/macos.yml) is configured to run tests, build and package the app, and upload artifacts with 14-day retention. Hosted macOS runner capacity prevented the first three runs from starting compilation. The prerelease is a locally built package, independently of CI. Check the workflow for current status.

## Usage

1. Close Path of Exile 2, its launcher and PackCheck completely.
2. Open **Tiny PoE2 Smoother.app**. For the native standalone client, the app looks in `~/Library/Application Support/Path of Exile 2`. If it cannot find the game, use **Browse…** (or **Change**, then **Browse…** for an existing selection). Select the game data directory containing `Content.ggpk` or `Bundles2/_.index.bin`.
3. Choose Clarity, Balanced or Performance, or customize the individual settings.
4. Click **Apply**, confirm the changes and wait for the operation to finish before reopening the game.
5. To revert the modifications, close the game and launcher again, open the smoother and click **Restore**, then confirm the operation.

## Features

- **See clearly** — reduce fog, weather and screen filters.
- **Fewer effects** — adjust skill, monster and cosmetic effects.
- **More FPS** — reduce shadows, particles and lighting effects.
- **Map and camera** — adjust map visibility and zoom.
- **Items and UI** — customize mod colors, health bars and loading screens.
- **Sound** — mute selected effect sounds.

The search box finds settings, and hovering over a setting displays its description. Some settings can affect gameplay visibility.

## Build from source

Requires an Apple Silicon Mac, Xcode Command Line Tools (including Clang and Python 3), Git, [rustup](https://rustup.rs/) and Rust 1.99.1. Internet access is required to fetch dependencies on the first build.

Install the command-line tools if they are missing:

```sh
xcode-select --install
```

Clone the macOS branch and build the app:

```sh
git clone --branch macos-arm64 https://github.com/vlmrv/tiny-poe2smoother.git
cd tiny-poe2smoother
rustup toolchain install 1.99.1 --profile minimal --component clippy,rustfmt
./macos/build_app.sh
open "build/Tiny PoE2 Smoother.app"
```

The script runs the locked Rust test suite, builds the native executable, packages the macOS application and verifies its ad-hoc signature. It does not patch game files.

The standalone app is saved at `build/Tiny PoE2 Smoother.app`. You can copy it to Applications and launch it without the build tools. If Rust cannot be found after installation, open a new terminal or run `rustup which --toolchain 1.99.1 rustc` to check that the pinned toolchain is installed.

To verify the local app signature:

```sh
codesign --verify --strict --verbose=2 "build/Tiny PoE2 Smoother.app"
```

For a read-only check of the installed game's bundle index, with the game and launcher closed:

```sh
./target/release/macos-check
```

See [macOS developer notes](macos/README.md) for codec compatibility, build details and maintenance.

## Backups and troubleshooting

The app has no telemetry or auto-updater. It saves rollback information before modifying data. Apply and Restore check for running game and repair processes. If the app cannot find its own process in the macOS process table, it refuses to modify game data.

The backup is normally located at:

```text
~/Library/Application Support/tiny-poe2smoother/poe2.bak
```

The backup contains rollback information and, depending on the installation layout, original file data. It does not contain a complete copy of the game. Keep it intact. Restore before installing game updates when possible; client updates can invalidate the saved data.

If the game fails to launch or a patch fails:

1. Close the game and launcher and try **Restore**.
2. If Restore cannot recover files in a native standalone install, use the official client's PackCheck utility in the game's app bundle under `Contents/MacOS`, if available. Let the official launcher complete the repair, then close it. For Steam loose-bundle installations, use Steam's file verification instead.
3. If the problem persists, include your macOS version, Mac chip, game client type and the exact error when reporting it to the fork maintainer. Avoid including private data.

## Testing and development

- On 2026-12-22, all 582 local tests passed (430 library and 152 GUI tests), including synthetic Apply/Restore round trips. The standalone release app was packaged and its signature verified.
- Read-only parsing of the native client's actual GGPK bundle index was verified (5,027,170 indexed paths at the time). Cross-architecture codec comparison matched across 3,683 sampled chunks.
- Apply and Restore were both confirmed by a user on a real standalone macOS installation. The fork maintainer subsequently confirmed launch and Apply after the PoE 2 1.0.1 update. Restore on 1.0.1 was not separately reported.
- [GitHub Actions](.github/workflows/macos.yml) is configured to test and package ARM64 builds. The badge above reflects the latest CI status. CI does not modify or test a live game installation.

## Upstream and credits

This is an independent fork. For Windows and Linux releases, visit the [original project](https://github.com/kengzzzz/tiny-poe2smoother/releases). See the upstream [changelog](CHANGELOG.md).

Original project by [kengzzzz](https://github.com/kengzzzz). The GUI uses [Inter](https://github.com/rsms/inter) and an icon from [Noto Emoji](https://github.com/googlefonts/noto-emoji) under the [SIL Open Font License 1.1](assets/fonts/OFL.txt). Oodle-compatible compression and decompression comes from [Powzix's ooz](https://github.com/powzix/ooz) (GPL-3); see [codec attribution](vendor/ooz/ATTRIBUTION).

The port also vendors [sse2neon](vendor/sse2neon/ATTRIBUTION) v1.8.0 to translate x86 SIMD intrinsics to ARM NEON, under its [MIT license](vendor/sse2neon/LICENSE). See the original project's [MIT license](LICENSE) and the applicable third-party licenses, including [the GPL-3.0-or-later ooz component](vendor/ooz/COPYING) statically linked into the executable. The combined binary is distributed under GPL-3.0-or-later, with original MIT and third-party license notices preserved. Corresponding project source and build scripts are provided with the release.
