# macOS developer notes

This unofficial port targets the native standalone client installed from the official DMG. The app searches `~/Library/Application Support/Path of Exile 2`. Steam and Wine discovery are experimental. Refer to the [project README](../README.md) for installation, compatibility, user instructions and account risks.

## Build and verify

Install Xcode Command Line Tools, Git and rustup. On Apple Silicon, run from the repository root:

```sh
rustup toolchain install 1.99.1 --profile minimal --component clippy,rustfmt
./macos/build_app.sh
codesign --verify --strict --verbose=2 "build/Tiny PoE2 Smoother.app"
lipo -verify_arch arm64 "build/Tiny PoE2 Smoother.app/Contents/MacOS/tiny-poe2smoother"
open "build/Tiny PoE2 Smoother.app"
```

The script runs locked tests, compiles a native release executable, creates a standalone .app bundle and verifies an ad-hoc signature. It targets macOS 13.0; compatibility with every macOS version at or above that target is unverified. It does not require a game installation or patch any game files. The app is neither Developer ID-signed nor Apple-notarized. Newly built app bundles include original and third-party notices in `Contents/Resources/Licenses`. A ZIP distributed publicly must also be accompanied by the complete corresponding source under the applicable license terms. The published beta is separate from subsequent branch changes; do not silently replace its tag or assets.

With the game, launcher and repair tool closed, check an installed game read-only:

```sh
./target/release/macos-check
# Optional explicit game data directory:
./target/release/macos-check "$HOME/Library/Application Support/Path of Exile 2"
```

## Validation

Local results from 2026-12-22:

- 430 library tests and 152 GUI tests passed, including synthetic Apply/Restore round trips.
- The native client's GGPK index parsed successfully with 5,027,170 indexed paths.
- The ARM64 release executable, app bundle and ad-hoc signature were verified. The packaged ZIP was also extracted and signature-checked.
- One Apple Silicon user confirmed app startup, successful Apply and Restore on a real standalone installation, and improved FPS. The fork maintainer subsequently confirmed that the same build launches and applies patches after the 1.0.1 game update. Restore on 1.0.1 was not separately reported. No controlled FPS benchmark was performed.
- Windows, Linux, Intel Mac GUI and Wine/Steam installations have not been validated for this port.

The local environment emitted nonfatal Rust debug-stripping warnings. The icon packaging step used its Python fallback when `iconutil` failed. The app was produced and signature verification succeeded.

## Codec maintenance

Keep the macOS ARM64 C++ codec at `-O0`, with vectorization and strict aliasing disabled and `OOZ_LTO=none`. Apple Clang 21 at `-O2` produced divergent index bytes; the corrected ARM64 decoder matched x86_64 across all 3,683 chunks of the selected index and six sample bundles.

After compiler or codec updates, on Apple Silicon with Rosetta, Xcode Command Line Tools and Python 3, close the game and launcher and run:

```sh
./macos/compare_codecs.sh --all-bundles
```

This compares all chunks in the index and the selected sample bundles. It reads the archive without modifying it and checks its size and modification time. Use `--game-dir` for a non-default data directory. Rosetta is required for this cross-architecture verification only.

## CI and maintenance

The [macOS ARM64 workflow](https://github.com/vlmrv/tiny-poe2smoother/actions/workflows/macos.yml) runs tests on synthetic data using a hosted `macos-26` ARM64 runner by default. To retry with a different image, open **Actions → macOS ARM64 → Run workflow**, select the `macos-arm64` branch, choose `macos-15`, and click **Run workflow**. Both images depend on GitHub’s available ARM64 capacity. It is configured to upload the app archive, matching source archive and SHA-256 checksums for 14 days on successful non-PR runs. The locally built macOS prerelease is available through [GitHub Releases](https://github.com/vlmrv/tiny-poe2smoother/releases); it is separate from CI artifacts. Check the workflow page for the latest status. Pushes and pull requests targeting `main` or `macos-arm64` run this check; PRs do not upload release artifacts.

Review upstream changes before merging them into `macos-arm64`. Before proposing upstream integration, manually run the existing [Release workflow](../.github/workflows/release.yml) on the feature branch (not a version tag) to build Windows and Linux and execute the Windows tests. This does not create a release from a branch. Linux tests should also be run in a Linux development environment with `cargo test --locked`. Review applicable third-party licensing requirements, including the combined executable's GPL-3.0-or-later obligations. No cross-platform regression results are claimed until these checks pass.

The backup contains rollback data rather than a complete game archive. Game updates can invalidate it. See the [main README](../README.md#privacy-backups-and-troubleshooting) for recovery guidance and the [GGG Terms of Use](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy) for restrictions on modifying game data.
