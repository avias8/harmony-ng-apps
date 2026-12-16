# Harmony-NG native apps

Private staging for Setup and Companion extracted from [avias8/harmony-ng at 4.0.7 candidate b2e154a5d](https://github.com/avias8/harmony-ng/commit/b2e154a5d29851c2dcfea27792486ff3d176d88d). The iOS GPUI manifest and lockfile start from [fork PR #20](https://github.com/avias8/harmony-ng/pull/20). The lockfile pins GPUI to `88a071dbf3f873756ba2721d8dc150812f804d52`.

[Mac validation instructions](docs/MAC_HANDOFF.md) · [Upstream architecture discussion](https://github.com/iranl/harmony-ng/discussions/314) · [Apple identifiers discussion](https://github.com/iranl/harmony-ng/discussions/584)

| Client | Sources |
| --- | --- |
| Setup and Companion on Windows, macOS and Linux | [desktop](app/desktop) |
| GPUI on iPhone and iPad with embedded Watch app | [gpui-ios](app/gpui-ios), [watchos](app/watchos) |
| Native Apple clients | [macOS menu bar](app/macos-companion), [tvOS](app/tvos), [visionOS](app/visionos) |
| Android and Quest experiments | [gpui-android](app/gpui-android) |
| Shared Swift and Rust client code | [AppleHubKit](app/apple-shared), [DeviceLibrary](app/device-library), [input editor](app/input-editor) |

## Local verification

Use Python 3.11+ with the cryptography package for the signed-update fixture, and Rust 1.100.0 with the platform build tools. Each Rust project has its own workspace. Cargo fetches the pinned Git sources on the first build.

```sh
python3 tests/test_staging.py
cargo test --locked --manifest-path app/input-editor/Cargo.toml
cargo test --locked --manifest-path app/desktop/Cargo.toml --features companion --bins
cargo test --locked --manifest-path app/gpui-android/Cargo.toml
cargo test --locked --manifest-path app/gpui-android/Cargo.toml -p hng-handset
python3 app/desktop/scripts/test_package_setup.py
python3 app/desktop/scripts/test_windows_release.py
```

## Project boundary

- Cargo consumes the fork's existing device library, account, plugin and remote crates at a single immutable Git revision. No separate implementation of firmware operations was added. The WebUI, Tauri, firmware, command line and unrelated integrations remain in their existing repositories.
- [Core provenance](support/core/source.json) records the pinned source and Git blob IDs for small compile-time inputs, public verification keys and test fixtures. The PS3 remote's buttons and layout come from its plugin on the Hub. The core version is distinct from the desktop and Android runtime versions. Keep their independent checks in place.
- App launcher icons now live in `app/launcher`. The Watch icon is stored as an ordinary PNG so Windows clones do not require symlink privileges. The staging tests compare it with the iOS source icon.
- To change the shared revision, update all affected manifests and lockfiles together, review snapshot inputs and refresh their recorded blob IDs from the same source. Run the checks again from a fresh clone. Preserve upstream license notices and review artwork provenance before public redistribution.

## Before any official release

This private extraction retains fork release keys, sources, identifiers and the current AutoFill domain for compatibility. It has no official upstream release status. Agree on tagged core APIs and official release and plugin sources, review package identifiers, domain ownership and signing continuity, and verify the dropped-connection and device recovery flows with both client teams. Android runtime-403 still requires its own matching source version. Never bypass that guard. Existing packaging scripts are included for review. There is no automatic publishing workflow here.
