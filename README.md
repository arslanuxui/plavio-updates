# Plavio updates

The published files of the Plavio app for Android TV and phones (Android 9 or newer).

- **Install:** download the newest `Plavio-<version>.apk` from the [`apk`](apk) folder.
- **In-app updates:** Plavio reads [`update.json`](update.json) from this repository's main branch
  (`https://raw.githubusercontent.com/arslanuxui/plavio-updates/main/update.json`) and offers new versions
  itself. This repository has to stay public for that to work.

Versions up to 1.16.2 read `update.json` from the latest release here instead; the release v1.16.3 moves them
over to this file. New versions are published by committing the APK and `update.json`, not as releases.
