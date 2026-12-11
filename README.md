# magenta-updates

Magenta update server. This public repository contains ONLY release
artifacts — the built APK files and `version.json` (the update manifest
the app checks on launch). It does NOT contain the Magenta app source
code; that stays private.

## Layout

- `version.json` — latest release: `versionCode`, `versionName`, `apkUrl`,
  `apkMd5`, `apkSizeBytes`, `changelog`. The app fetches this file from
  `https://raw.githubusercontent.com/onlywos/magenta-updates/main/version.json`
  and compares `versionCode` with the installed one.
- GitHub Releases — one release per version (`v1.3.29`, ...), each with the
  APK as its asset. `apkUrl` points at the release download URL.

## Releasing a new version

1. Build the APK (signed, same certificate as always).
2. Create a GitHub Release for the new tag (`vX.Y.Z`) and attach the APK.
3. Update `version.json` in `main` with the new `versionCode`,
   `versionName`, `apkUrl`, `apkMd5`, `apkSizeBytes`, and `changelog`.
