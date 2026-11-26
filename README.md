# ORVYN Android update channel

This public repository is the release channel consumed by the ORVYN Android application's in-app updater.

Each published release must contain exactly these two assets:

- `orvyn-android.apk` — APK signed with the same Android signing certificate as the installed application.
- `orvyn-android-update.json` — manifest containing:
  - `schemaVersion` (currently `1`)
  - `packageName` (`com.orvyn.android`)
  - `tagName` (must match the GitHub release tag)
  - `versionCode` (strictly increasing integer)
  - `versionName`
  - `apkAsset` (`orvyn-android.apk`)
  - `apkUrl` (the exact asset URL for this release)
  - `sha256` (lowercase SHA-256 digest of the APK)

The Android app checks the latest published, non-draft release through GitHub's public Releases API. It only offers versions with a higher `versionCode`, verifies the APK digest and package metadata, then delegates installation to Android. Android still requires user confirmation; no silent installation is attempted.

Do not upload keystores, passwords, signing keys, GitHub tokens, or other secrets to this repository.
