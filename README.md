# IMPERIUM

IMPERIUM is an Android media player for personal music and video collections. Browse music by album, artist, genre, or folder, build playlists, and control playback from the lock screen. You can also connect Google Drive to browse selected folders or open a live radio stream by URL.

**[Download the latest APK](https://github.com/du-52/IMPERIUM-releases/releases/latest)** · [All versions and release notes](https://github.com/du-52/IMPERIUM-releases/releases) · [Report an issue](https://github.com/du-52/IMPERIUM-releases/issues/new)

## Install on Android

**Requires Android 14 (API 34) or later.** This repository distributes Android installation packages and release notes.

1. Open the latest release and expand **Assets**. Download the file named `IMPERIUM_v<version>.apk`.
2. Open the APK on your device. If Android prompts you, allow the browser or file manager you used to install apps from this source, then confirm installation.
3. Launch IMPERIUM and grant access to the media you want to browse. To import music or refresh the library manually, open **My Music → Scan Library**.

For updates, use the in-app update checker or install a newer APK from this repository over your existing installation. Android asks you to confirm each installation.

## Media and playback

| Area | Capabilities |
| --- | --- |
| Music library | Search across songs, artists, albums, playlists, and folders. Mark favourites and revisit recently or frequently played tracks. |
| Playback | Reorder the queue, choose what plays next, switch between shuffle and repeat modes, or set a sleep timer. |
| Lyrics and audio | Follow timed lyrics, adjust lyric timing, and use equalizer effects supported by the device. |
| Video | Organize videos into playlists, adjust playback speed, and use gesture controls in full screen. |
| Google Drive | Sign in to browse music across multiple Drive folders while preserving their folder structure. |
| Radio | Open direct stream URLs, revisit recent stations, and save stations to playlists. |

Local playback works offline. Google Drive, live streams, and update checks require a network connection.

## Android architecture

- **Interface** — Kotlin and Jetpack Compose render the library and player. The UI sends playback commands through a Media3 `MediaController`.
- **Background playback** — A `MediaSessionService` owns the music player and exposes its session to Android. This lets music continue when the activity closes and keeps notification and lock-screen controls connected to the same queue.
- **Library and storage** — Android MediaStore provides the local media catalog. Room stores playlists, favourites, and listening history. DataStore persists user preferences.
- **Updates** — The app checks GitHub Releases for a newer semantic version and hands the downloaded APK to the Android package installer. The Android application ID is `com.aurelia.music`.

## Reporting a problem

Include the IMPERIUM version, Android version, device model, steps to reproduce, and what happened versus what you expected. For playback issues, mention the source and file format if known. Remove private links and account details before posting.
