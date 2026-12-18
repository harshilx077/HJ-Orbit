# HJ Orbit 1.0.0 for LG webOS

An independent GPL-3.0 fork of [WebOS-ATL v0.2.237](https://github.com/sarahahzub/WebOS-ATL/tree/v0.2.237), modified 18 December 2026. This is a test build. The original project, ATL, ART, GTK and their contributors retain credit and their individual licenses. See LICENSE, upstream and the licenses directory in the IPK.

## Install

1. Keep the original ATL installed. Allow at least 400 MB free on internal TV storage for the manager, plus room for Android apps. Keep LG Developer Mode active.
2. In webOS Dev Manager on Windows, select the TV and install com.harshil.orbit_1.0.0_arm.ipk. Open HJ Orbit. An empty My apps list is normal. Old ATL apps and their saved data stay separate.
3. Scan the new QR on a trusted home network and use the PIN currently on the screen. The page uses local unencrypted HTTP. Keep Orbit open while installing. The default port is 8892. If it is taken, use the address shown on screen. A restart requires a new PIN.
4. Select a trusted APK or bundle you are allowed to use. After installation, open the new app from Orbit. LG Home may list both copies. Orbit's copy uses a small Orbit badge.
5. To use the Windows alternative, extract HJ-Orbit-Windows-1.0.0.zip fully. Double-click Build IPK.cmd and select a file, or drop one file on it. The resulting app IPK appears beside its original APK. Install the new IPK with webOS Dev Manager and open Orbit. Desktop packages require the Orbit manager on TV. They are for internal storage and do not include the optional USB jail files.

## Playback

The Green key toggles the Android overlay on supported hardware video with a shared memory window. Green again restores it. Controls, prompts and subtitles can disappear with the banner. The toggle clears the whole app layer inside the active video rectangle. It does not inspect or modify the video. It cannot remove embedded text or a different window above the app. It has no effect during software decoding.

If Green does nothing, close the app and select its name on the phone page. Choose Clean video and relaunch. It enables hardware decoding, smaller CPU buffers and CPU drawing, and hides app overlays automatically when the video region appears. If content goes blank, use Default. Live sports keeps automatic drawing, hardware video and smaller buffers. Compatibility forces CPU drawing but keeps overlays. GL-only apps may need Default. Changes apply on next launch. Startup Optimize remains available. Some apps and devices do not support these modes.

## Scope

The project retains a 32-bit Android runtime. Use armeabi-v7a, compatible universal APKs or Java-only apps. Google Play services, attestation, DRM, unsupported codecs, missing APIs and GL driver issues are not fixed by packaging. No CricFy APK or streams are included. Uninstalling Orbit can remove the Android apps added to Orbit and their data. The manager, service, app prefix, USB directory, runtime link, session cookie, DB8 marker and cleanup helper have separate names from ATL. Do not uninstall ATL to make space if you want to keep its apps.

## Source and rebuild

The upstream directory contains the original tagged project, including runtime build recipes and pins. The generated directory contains changed scripts for inspection. The canonical changes are in prepare.py, bundle.py, stream.py, phone.*, connect.py, watch.sh, restart.sh, nrui.c, shim and runtime.py. The manager uses the original signed LG configuration, native helpers and upstream ARM packages, with a new GTK UI, Wayland proxy, server, cleanup helper and relocated Android boot image. Existing ELF paths in the runtime are relocated using equal-length substitutions. boot.sh rebuilds the image with the packaged dex2oat under QEMU. The original runtime provenance is in licenses/SOURCES. Pre-rendered icons are included, so no browser is required to rebuild them.

Extract into an empty folder. Run **bash fork/build.sh** from its parent directory on Debian 13 amd64 with curl, Python 3, GNU binutils, zip, xz, dpkg, tar, coreutils, gcc and standard compiler runtime libraries including libisl, libmpc, libmpfr and zstd. Use a disposable environment with a private /tmp and at least 4 GB of disk. The script downloads Debian trixie tools locally. It uses the official IPK and Windows Python embed archive verified by SHA-256. For reuse if the upstream release disappears, keep the released Orbit IPK next to the fork directory. build.sh detects that file and can reuse its already relocated runtime. Keep win.zip and Debian packages as well for long-term reproducibility. The script assumes a clean directory and network access to Debian repositories. Each build has fresh timestamps.

## Test notes

The desktop GTK and phone previews in this archive show sample data. Pair with your TV's live screen. The ARM emulator loaded the GUI dependencies, compiled ART boot files, verified the API jar, ran the phone server with simulated TV services and tested mask bounds, key toggling and remote routing. Local tests checked restart, PIN, port conflict, changing address, phone layouts and presets. A third-party Android sample was packaged and its contents checked. The Windows dialog, LG installation, system services, hardware playback and real device compatibility require on-device tests.

Run bash fork/test_shim.sh after building. test_build.py expects a local Java-only demo.apk in the working directory, such as Appium API Demos debug v6.0.18. The memory comparison used tracemalloc around the wrapper writer with a 32 MiB incompressible payload. Each output was extracted and compared byte for byte. Peak tracked allocations were 67,608,684 bytes for the original writer and 717,309 bytes for Orbit. These are host measurements of the writer only. The browser harness expects the unpacked sample app in harness/ next to harness/com.harshil.orbit/{bin,run}, with manager scripts in bin and a local Chromium headless shell. It simulates TV networking and LG services. The regression folder contains upstream tests adjusted for Orbit's IDs.
