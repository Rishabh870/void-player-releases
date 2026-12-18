# The Void: releases

Builds of The Void, a personal music player, for Android and Linux. The
Android app checks this repo for updates and downloads them from here. The
source code is not in this repo.

Every download is on the [latest release](https://github.com/Rishabh870/void-player-releases/releases/latest).

## Android

**First install:** open the latest release on your phone and download the APK.

- `arm64-v8a`: most phones from the last several years
- `armeabi-v7a`: older 32-bit phones

**After that:** update from inside the app, under Settings → App updates.

## Linux (x86_64)

1. Download `the-void-<version>-linux-x64.tar.gz` and unpack it.
2. Install libmpv, which plays the audio:
   - Fedora: `sudo dnf install mpv-libs`
   - Ubuntu / Debian: `sudo apt install libmpv2`
3. Run `./void_player` from the unpacked folder. `README.txt` inside shows
   how to add The Void to your app menu.

The Linux app doesn't update itself: download the newest version and replace
the folder.

---

The Void is a free, non-commercial personal project for private listening and
learning. It hosts no music and is not affiliated with JioSaavn or any label or
artist. Not for commercial use or redistribution.
