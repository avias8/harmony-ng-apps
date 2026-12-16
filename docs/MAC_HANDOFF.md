# Mac agent handoff

Validate the first private native-app checkout on Apple Silicon, starting with the iPhone and iPad GPUI app and its embedded Watch companion. The goal is a reproducible **unsigned** archive with no firmware checkout next to it. Review [the dependency record](../support/core/source.json) before making changes. Keep the original Harmony-NG checkout and any ongoing build untouched.

## Scope

Use a new directory. Fetch the exact staging commit in Avi's message and verify it before running anything. Use a local fix branch for changes. Never print signing credentials, private device data or saved Hub addresses. No developer signing, provisioning changes, TestFlight uploads, submissions, account changes or real Hub operations in this pass. Do not run the archive helper without `--no-codesign`. Its default is a signed export.

## Run

Use Apple Silicon, Xcode with iOS and watchOS SDKs, XcodeGen, Swift 6, Python 3.11+ on PATH and Rust 1.100.0. The iOS toolchain file names both Apple targets. Check disk space before starting.

```sh
git clone --branch staging/native-apps --single-branch https://github.com/avias8/harmony-ng-apps.git harmony-ng-apps-mac
cd harmony-ng-apps-mac
git rev-parse HEAD
git status --short
```

After matching the supplied SHA, run the following from the root.

```sh
set -o pipefail
bash scripts/check-mac.sh 2>&1 | tee "../native-mac-$(git rev-parse --short HEAD).log"
```

The script runs the staging checks, Watch metadata tests including Apple's plutil, AppleHubKit and DeviceLibrary tests, GPUI tests and simulator compilation, the Swift/Rust input editor fixture, desktop tests and an unsigned archive. Build 19 is a local metadata fixture from the project file. Do not infer the next store build number from it.

If a check fails, capture the first failing command and diagnostic. Isolate the cause and run the independent checks that are still possible. Keep fixes small and provide a diff or commit references. Never substitute a sibling firmware checkout, disable verification or change the release identifiers to get a pass.

## Evidence to return

- Report commit, tools and SDK versions, test counts and skips per suite, and any changes needed on a clean checkout.
- Report the unsigned archive path and checks for the iOS parent, single embedded Watch app, privacy manifests, icons, licenses and matching dSYMs. Use the existing identifiers `com.avias8.harmonyng` and `com.avias8.harmonyng.watchkitapp`.
- If an isolated simulator is available, report iPhone and iPad layout, launch and reconnect results using synthetic data only. Identify anything requiring simulator signing or a real device for a later approved pass. Keep simulator results distinct from archive validation.
- If existing App Store Connect access is available, read only the current app record and latest build number for this bundle ID. Report any pending agreements or review blockers without accepting, editing or uploading anything. If unavailable, say so. No credentials should be shared.
- Summarize any unresolved signing, entitlement, AutoFill domain or platform issues. A later distribution pass needs Avi's explicit approval and an assigned build number.
