# tiny-poe2smoother for macOS

[![macOS ARM64](https://github.com/vlmrv/tiny-poe2smoother/actions/workflows/macos.yml/badge.svg?branch=macos-arm64)](https://github.com/vlmrv/tiny-poe2smoother/actions/workflows/macos.yml)

Native Apple Silicon port of [tiny-poe2smoother](https://github.com/kengzzzz/tiny-poe2smoother) for Path of Exile 2.

Reduce visual clutter, adjust effects and potentially improve FPS. The app modifies local game data and provides **Restore** to undo supported changes. No Windows compatibility layer is required for the native macOS game client.

![tiny-poe2smoother interface (upstream demo)](assets/readme-demo.gif)

## Compatibility

| Platform / client | Status |
| --- | --- |
| Apple Silicon (ARM64) | Tested |
| Native standalone macOS client (official DMG) | Tested with Apply and Restore |
| macOS 13 or later | Build deployment target; older supported OS versions have not all been tested |
| Intel Mac | Not validated |
| Steam, Wine, CrossOver and Whisky installations | Experimental discovery; not validated end to end |

This port is based on upstream v0.11.0 and is currently experimental. One Apple Silicon user confirmed that the application launches, Apply and Restore work on the real native game installation, and FPS improved. Performance gains vary with hardware, settings and game updates.

> [!WARNING]
> This is an unofficial tool. Modifying game data may violate the [Path of Exile terms of use](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy) and put your account at risk. A successful patch or restore does not imply approval from Grinding Gear Games. Use only if authorized by the game publisher.

## Download and install

- **Prebuilt app:** open [macOS ARM64 builds](https://github.com/vlmrv/tiny-poe2smoother/actions/workflows/macos.yml), select a successful run on the `macos-arm64` branch and download its artifact (GitHub sign-in may be required).
- Extract the artifact to find `macos-arm64.zip`, `source.zip` and `SHA256SUMS`. Verify the downloads from the extracted directory:

  ```sh
  shasum -a 256 -c SHA256SUMS
  ```

- Extract `macos-arm64.zip` and move **Tiny PoE2 Smoother.app** to Applications if desired.

Artifacts expire after 14 days. If no successful build is available, build from source using the instructions below. The app is ad-hoc signed and is not Apple-notarized; macOS may block downloaded builds. Building locally is an alternative.

## Usage

1. Close Path of Exile 2 and its launcher completely.
2. Open **Tiny PoE2 Smoother.app**. For the native standalone client, the app looks in `~/Library/Application Support/Path of Exile 2`. If it cannot find the game, select its data directory with **Change**.
3. Choose Clarity, Balanced or Performance, or customize the individual settings.
4. Click **Apply** and wait for the operation to finish before reopening the game.
5. To revert the modifications, close the game and launcher again, open the smoother and click **Restore**.

## Features

- **See clearly** — reduce fog, weather and screen filters.
- **Fewer effects** — adjust skill, monster and cosmetic effects.
- **More FPS** — reduce shadows, particles and lighting effects.
- **Map and camera** — adjust map visibility and zoom.
- **Items and UI** — customize mod colors, health bars and loading screens.
- **Sound** — mute selected effect sounds.

The search box finds settings, and hovering over a setting displays its description. Some settings can affect gameplay visibility.

## Build from source

Requires Apple Silicon, Xcode Command Line Tools and [rustup](https://rustup.rs/).

Install the command-line tools if they are missing:

```sh
xcode-select --install
```

Clone the macOS branch and build the app:

```sh
git clone --branch macos-arm64 https://github.com/vlmrv/tiny-poe2smoother.git
cd tiny-poe2smoother
rustup toolchain install 1.99.1
./macos/build_app.sh
open "build/Tiny PoE2 Smoother.app"
```

The build script runs the Rust test suite, builds the native executable, packages the macOS application and verifies its ad-hoc signature.

For a read-only check of the installed game's bundle index, with the game and launcher closed:

```sh
./target/release/macos-check
```

See [macOS developer notes](macos/README.md) for codec compatibility, build details and maintenance.

## Backups and troubleshooting

The app makes no telemetry or auto-update requests. It saves rollback information before modifying data. Apply and Restore check whether the game is running.

The backup is normally located at:

```text
~/Library/Application Support/tiny-poe2smoother/poe2.bak
```

This is rollback data, not a full copy of the game. Keep it intact. Restore before installing game updates when possible; client updates can invalidate the saved data.

If the game fails to launch or a patch fails:

1. Close the game and launcher and try **Restore**.
2. If Restore cannot recover the files, use the official native client's PackCheck utility if available, then let the official launcher complete the repair.
3. If the problem persists, include your macOS version, Mac chip, game client type and the exact error when reporting it to the fork maintainer. Avoid including private data.

## Testing and development

- 582 tests passed locally during the ARM64 port, including synthetic Apply/Restore round trips.
- Read-only parsing of the native client's actual bundle index was verified.
- Apply and Restore were both confirmed by a user on a real standalone macOS installation.
- [GitHub Actions](.github/workflows/macos.yml) is configured to test and package ARM64 builds. The badge above reflects the latest CI status. CI does not modify or test a live game installation.

## Upstream and credits

This is an independent fork. For Windows and Linux releases, visit the [original project](https://github.com/kengzzzz/tiny-poe2smoother/releases). See the upstream [changelog](CHANGELOG.md).

Original project by [kengzzzz](https://github.com/kengzzzz). The GUI uses [Inter](https://github.com/rsms/inter) and an icon from [Noto Emoji](https://github.com/googlefonts/noto-emoji) under the [SIL Open Font License 1.1](assets/fonts/OFL.txt). Oodle-compatible compression and decompression comes from [Powzix's ooz](https://github.com/powzix/ooz) (GPL-3); see [codec attribution](vendor/ooz/ATTRIBUTION).

See [LICENSE](LICENSE) and the applicable third-party licenses.
