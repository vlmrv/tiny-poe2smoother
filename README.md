# tiny-poe2smoother

A desktop tool for Path of Exile 2 that reduces visual clutter and sound effects, and may improve performance. It modifies local game data and provides **Restore** to undo supported changes.

## Download

### macOS — Apple Silicon (beta)

**[Download Tiny PoE2 Smoother for macOS (ARM64)](https://github.com/vlmrv/tiny-poe2smoother/releases/download/macos-0.12.0-beta.1/tiny-poe2smoother-macos-arm64.zip)**

[Release notes, source code and checksums](https://github.com/vlmrv/tiny-poe2smoother/releases/tag/macos-0.12.0-beta.1) · Based on v0.12.0

This independent macOS preview is maintained in the [vlmrv fork](https://github.com/vlmrv/tiny-poe2smoother/tree/macos-arm64). Native Apple Silicon build; no Rosetta, Rust or terminal required to run the prebuilt app.

> [!WARNING]
> This is an unofficial tool. [Path of Exile Terms of Use, section 7.2](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy) restricts modifications to the game client or its data without prior written approval from Grinding Gear Games, outside permitted normal gameplay. Unauthorized use may put your account at risk. Use only with the publisher's authorization.

### Install on macOS

1. Download and unzip the macOS archive.
2. Move **Tiny PoE2 Smoother.app** into **Applications**.
3. Open the app. If macOS blocks it because the developer cannot be verified, follow the first-launch instructions below.

**First launch:** the beta is ad-hoc signed, not Developer ID-signed or notarized by Apple. Only proceed if you trust the download and have verified its integrity.

1. Dismiss the initial warning.
2. Open **System Settings → Privacy & Security**, scroll to Security, and click **Open Anyway** next to the app, if available.
3. Review the prompt and confirm that you want to open the application. Authenticate if requested.

See [Apple's instructions](https://support.apple.com/en-us/102445). Do not disable Gatekeeper or override malware or damaged-app warnings. Checksums and an ad-hoc signature do not verify publisher identity or guarantee safety.

<details>
<summary>Verify the download (recommended)</summary>

Download the app ZIP, `source.zip` and `SHA256SUMS` from the same [release](https://github.com/vlmrv/tiny-poe2smoother/releases/tag/macos-0.12.0-beta.1). In the directory containing all three files, run:

```sh
shasum -a 256 -c SHA256SUMS
```

Both ZIP archives should report `OK`. If they do not, do not open the app. After extracting, you can also check the signature:

```sh
codesign --verify --strict --verbose=2 "Tiny PoE2 Smoother.app"
```

</details>

### Windows and Linux

Get the original project's [Windows and Linux releases](https://github.com/kengzzzz/tiny-poe2smoother/releases). See the [changelog](CHANGELOG.md).

- **Windows:** run `poe2smoother-windows-x86_64.exe`. If SmartScreen warns about an unknown app, only proceed if you trust and have verified the download.
- **Linux:** extract `poe2smoother-linux-x86_64.tar.gz` and run `./poe2smoother`. If needed, restore its executable permission with `chmod +x poe2smoother`.

On Arch Linux, the upstream prebuilt [AUR package](https://aur.archlinux.org/packages/tiny-poe2smoother-bin) is also available:

```sh
paru -S tiny-poe2smoother-bin
```

## Compatibility

| Platform / client | Status |
| --- | --- |
| macOS Apple Silicon (ARM64) | Native app tested |
| Official standalone macOS client (DMG) | 0.12.0 tested on Apple Silicon with PoE 2 version 1.0.1 |
| macOS 13+ (Ventura or later) | Deployment target; not every version has been tested |
| Intel Mac | Not validated or distributed as a prebuilt macOS app |
| macOS Steam, Wine, CrossOver, Whisky | Experimental discovery; not validated end to end |
| Windows and Linux | Supported by upstream; regression checks for this port are pending |

FPS gains vary with hardware, settings and game updates; no controlled benchmark was performed.

## Use it

1. Close Path of Exile 2, its launcher and repair tools completely.
2. Let the app detect the game folder, or use **Change** / **Browse…**. On native macOS the default data directory is `~/Library/Application Support/Path of Exile 2`. Select the directory containing `Content.ggpk` or `Bundles2/_.index.bin`.
3. Choose a preset (Clarity, Balanced or Performance), or customize settings.
4. Click **Apply**, confirm and wait for the operation to finish before reopening the game.
5. To undo the patch, close the game and launcher again, then click **Restore** and confirm.

![tiny-poe2smoother interface (upstream demo)](assets/readme-demo.gif)

*Interface preview from the original project.*

## What it changes

- **See clearly:** reduce fog, weather, screen filters and corpses, and brighten dark areas.
- **Fewer effects:** reduce skill, monster and cosmetic effects.
- **More FPS:** reduce shadows, particles and lighting extras.
- **Map and camera:** adjust zoom, visibility, minimap colors and markers.
- **Items and UI:** customize mod text, health bars and loading screens.
- **Sound:** mute selected effect sounds.

The search box finds settings by name; hovering a setting explains it. Some settings affect gameplay visibility.

## Privacy, backups and troubleshooting

- No telemetry, analytics or auto-updater.
- Rollback data is saved before game data is modified. It is not a full copy of the game.
- Apply and Restore check for running game and repair processes. On macOS, the app refuses to modify data if it cannot find its own process in the system process table.
- Restore before installing an update where possible; updates may invalidate stored rollback data.

<details>
<summary>If something goes wrong</summary>

1. Close the game and launcher and try **Restore**.
2. If Restore fails, verify the files in Steam, or use the official standalone client's PackCheck tool. On macOS, look for it in the game's app bundle under `Contents/MacOS` (if available); on Windows use `PackCheck.exe` in the game folder. Let the official launcher finish the repair, then close it.
3. For macOS issues, report your OS version, Mac chip, client type, app version and exact error to the fork maintainer. Avoid including private information. For upstream issues, use the [original project's issue tracker](https://github.com/kengzzzz/tiny-poe2smoother/issues/new/choose).

The backup is saved under the platform's local application data directory:

- macOS: `~/Library/Application Support/tiny-poe2smoother/poe2.bak`
- Windows/Linux: `tiny-poe2smoother/poe2.bak` under local app data.

Keep it intact.

</details>

## Development and testing

<details>
<summary>Build macOS from source</summary>

Requires Apple Silicon, Xcode Command Line Tools (Clang and Python 3), Git and [rustup](https://rustup.rs/). The pinned Rust toolchain and initial dependencies require internet access.

```sh
xcode-select --install
git clone --branch macos-arm64 https://github.com/vlmrv/tiny-poe2smoother.git
cd tiny-poe2smoother
rustup toolchain install 1.99.1 --profile minimal --component clippy,rustfmt
./macos/build_app.sh
open "build/Tiny PoE2 Smoother.app"
```

The script runs locked tests, builds the executable, packages the .app and verifies its ad-hoc signature. It does not modify game files. See the [macOS developer notes](macos/README.md) for codec validation, the read-only game check and maintenance.

</details>

<details>
<summary>Build Windows or Linux from source</summary>

```sh
cargo build --release
```

Use `cargo run --release` to launch the app. The Rust version is pinned in [rust-toolchain.toml](rust-toolchain.toml). Linux requires the GTK3, XCB and Wayland development libraries. The upstream [Dockerfile](Dockerfile) supports Windows and Linux builds.

</details>

<details>
<summary>macOS validation and CI status</summary>

- December 27, 2026: 626 local tests passed (457 library and 169 GUI), including synthetic Apply/Restore round trips.
- The native client GGPK index parsed successfully (5,045,455 paths); cross-architecture codec checks matched across 3,695 sampled chunks during port validation.
- On an isolated copy of a standalone installation, 0.12.0 restored the 0.11.0 patch, applied 41,258 resource changes with the tested settings, and restored the clean state.
- The standalone application and ad-hoc signature were verified; real-client validation is summarized in Compatibility.
- The [macOS workflow](https://github.com/vlmrv/tiny-poe2smoother/actions/workflows/macos.yml) is configured to test and package ARM64 builds. The published beta was built locally, not by CI. CI has not yet been confirmed successful.
- The [original release workflow](.github/workflows/release.yml) for Windows/Linux remains unchanged.

See the [macOS developer notes](macos/README.md) for exact validation scope and known limitations.

</details>

## Credits and licenses

Original project by [kengzzzz](https://github.com/kengzzzz), under the [MIT license](LICENSE). This macOS port is an independent contribution.

The GUI embeds [Inter](https://github.com/rsms/inter) and a [Noto Emoji](https://github.com/googlefonts/noto-emoji) icon under the [SIL Open Font License 1.1](assets/fonts/OFL.txt).

The executable statically links [Powzix's ooz](https://github.com/powzix/ooz), licensed under [GPL-3.0-or-later](vendor/ooz/COPYING); see the [codec attribution](vendor/ooz/ATTRIBUTION). The ARM64 port vendors [sse2neon](vendor/sse2neon/ATTRIBUTION) v1.8.0 under its [MIT license](vendor/sse2neon/LICENSE).

The combined executable is distributed under GPL-3.0-or-later, with original MIT and other third-party notices preserved. Corresponding project source and build scripts are provided with the macOS release.
