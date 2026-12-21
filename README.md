# spotphone
   _____             _   ____  _
  / ____|           | | |  _ \| |
 | (___  _ __   ___ | |_| |_) | |__   ___  _ __   ___
  \___ \| '_ \ / _ \| __|  __/| '_ \ / _ \| '_ \ / _ \
  ____) | |_) | (_) | |_| |   | | | | (_) | | | |  __/
 |_____/| .__/ \___/ \__|_|   |_| |_|\___/|_| |_|\___|
        | |
        |_|
title: SpotPhone
aliases:
  - SpotPhone
  - SpotPhone LSPatch
  - Spotify LSPatch
  - SpotXero Patch
tags:
  - android
  - spotify
  - lspatch
  - spotxero
package: com.spotify.music
versionName: 9.2.10.3040
versionCode: 149705504
lspatchVersionCode: 487
module: io.github.s1ddhants1.spotxero
moduleVersion: 2.2.1
tool: LSPatch
sizeMB: 159.6
date: 2026-12-21
---

# SpotPhone

A Spotify APK patched with LSPatch. The SpotXero module is embedded in the APK.
You can install it directly. You do not need the LSPatch Manager or root.

> [!info] What is this file
> This is a modified APK. It is not the official Spotify app.
> Use it for testing only.

## File details

| Item | Value |
| --- | --- |
| File name | `spotify-9-2-10-3040-487-lspatched.apk` |
| Size | 159.6 MB (167,310,452 bytes) |
| Package | `com.spotify.music` |
| Spotify version | 9.2.10.3040 |
| versionCode | 149705504 |
| LSPatch patch version | 487 |
| minSdk | 24 (Android 7.0) |
| targetSdk | 37 |
| Embedded module | `io.github.s1ddhants1.spotxero` v2.2.1 |
| SHA-256 | `f8d1ab774b98b3bd6f24e4bc7983dd84e9ff8fa749fd9fb32abce470a0e04b24` |

## Contents of the APK

- LSPatch mode: **local mode** (`useManager: false`). You do not need the manager app.
- `assets/lspatch/config.json` — LSPatch config
- `assets/lspatch/loader.dex` — LSPatch loader
- `assets/lspatch/origin.apk` — the original Spotify APK
- `assets/lspatch/modules/io.github.s1ddhants1.spotxero.apk` — the SpotXero module
- `assets/lspatch/so/<abi>/liblspatch.so` — native libraries for `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`

## How to install

1. Uninstall the official Spotify app first. It uses the same package name.
2. Copy `spotify-9-2-10-3040-487-lspatched.apk` to your phone.
3. Allow your file manager to install apps from unknown sources.
4. Tap the file to install it. Then open the app.
5. Open the SpotXero module settings inside the app.

> [!warning] Notes
> - The signature does not match the official app. Play Store cannot update it.
> - Do not install APKs from sources you do not trust.
> - Sharing this file breaks Spotify's copyright.

## How to build this file again

You need **Java 21 or newer**. lspatch.jar is compiled with class version 65.

```bash
java -jar lspatch.jar spotify-9-2-10-3040.apk \
  -m SpotXero-v2.2.1.apk \
  -o out/spotify-9-2-10-3040-487-lspatched.apk \
  -f
```

| Option | Meaning |
| --- | --- |
| `-m` | Embed the module in the APK |
| `-o` | Output file |
| `-f` | Overwrite the output file if it exists |

## References

- LSPatch — <https://github.com/LSPosed/LSPatch>
- SpotXero — module `io.github.s1ddhants1.spotxero` v2.2.1
