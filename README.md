# HJ Orbit

Run compatible Android apps on LG webOS TVs without rooting the TV. HJ Orbit is an independent GPL-3.0 fork of [WebOS-ATL v0.2.237](https://github.com/sarahahzub/WebOS-ATL/tree/v0.2.237). Orbit and ATL can coexist; they keep separate app lists and saved data.

## Download

Open [HJ Orbit v1.0.0](https://github.com/harshilx077/HJ-Orbit/releases/tag/v1.0.0) and look under **Assets**:

| File | What it’s for |
| --- | --- |
| `com.harshil.orbit_1.0.0_arm.ipk` | Installer for the TV |
| `HJ-Orbit-Windows-1.0.0.zip` | Optional Windows APK-to-IPK packager |
| `HJ-Orbit-Source-1.0.0.zip` | Full source bundle, build scripts, and tests |
| `SHA256SUMS.txt` | Checksums for verifying downloads |

Use the named source ZIP for the full build. GitHub’s automatic **Source code** archives only contain the files in this repository.

## Install on your LG TV

1. Enable [LG Developer Mode](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app). Keep it active and leave at least 400 MB of free internal storage, plus space for Android apps.
2. Connect the TV in **webOS Dev Manager**, install the Orbit IPK, and open **HJ Orbit** from the TV home screen. Keep the original ATL if you use it; there’s no need to uninstall it.
3. Keep the TV and phone on the same trusted network. Scan the QR shown on the TV, enter its current PIN, and upload a compatible APK you trust and are allowed to use. Keep Orbit open during the transfer. Do not expose the local upload page to the internet.
4. Launch the imported app from Orbit. The initial My Apps list is empty because Orbit does not copy apps from ATL.

**Windows alternative:** Extract the Windows ZIP and run **Build IPK.cmd**. Select your APK, then install the generated IPK through webOS Dev Manager. HJ Orbit must already be installed on the TV.

## Compatibility and known issues

- Use compatible 32-bit ARM (armeabi-v7a), universal, or Java-only APKs. Repackaging does not add support for ARM64-only apps, Google Play Services, DRM, or missing Android APIs.
- Some streams can stutter or briefly go black. Clean Video only hides some app-drawn overlays, may hide controls or subtitles, and cannot remove text baked into a stream. The CricFy banner fix has not been verified. No third-party video streams or app installers are included.
- For a bug report, include the TV model, webOS version, Orbit version, and error. Don’t post pairing PINs, account details, or private media.

## Build and license

See [BUILDING.md](BUILDING.md) for build and test instructions and [LICENSE](LICENSE) for GPL-3.0. The IPK carries third-party notices; individual components retain their licenses. Thanks to the WebOS-ATL and Android Translation Layer contributors.
