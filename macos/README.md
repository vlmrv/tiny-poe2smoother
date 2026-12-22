# Apple Silicon build

This unofficial port targets the native standalone client installed from the official DMG. The app detects game data under `~/Library/Application Support/Path of Exile 2`. Steam and Wine discovery are experimental.

## Build and verify

Install Apple Command Line Tools and rustup. From the repository root run

    rustup toolchain install 1.99.1
    ./macos/build_app.sh
    open "build/Tiny PoE2 Smoother.app"

The build runs the test suite and verifies an ad-hoc signature. The app is not notarized. With the game closed, run `target/release/macos-check` to parse the installed index read-only.

## Validation and maintenance

582 tests passed locally, including synthetic Apply/Restore round trips. One standalone macOS user confirmed application startup, successful Apply and Restore on a real game installation, and improved FPS. No controlled performance benchmark has been performed.

Keep the ARM64 C++ codec at -O0. Apple Clang 21 at -O2 produced divergent index bytes. At -O0 the decoder matched x86_64 across 3,683 chunks from the index and six bundles. After compiler or codec updates, compare both builds with `./macos/compare_codecs.sh --all-bundles` on Apple Silicon with Rosetta.

CI is configured to test synthetic data only. See the [macOS ARM64 workflow](https://github.com/vlmrv/tiny-poe2smoother/actions/workflows/macos.yml) for current build status. Successful branch builds retain the app, corresponding source and SHA-256 checksums for 14 days. Review upstream changes before merging them into macos-arm64.

The backup stores rollback metadata, not a full archive. Game updates can invalidate it. Modifying game data without prior written permission risks account closure under [GGG terms, section 7](https://www.pathofexile.com/legal/terms-of-use-and-privacy-policy).
