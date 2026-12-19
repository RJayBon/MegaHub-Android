# MegaHub

MegaHub is an Android karaoke app for singers and karaoke hosts. Browse songs, play music videos and backing vocals, sing with lyrics, and get a live score. You can also control playback from your phone.

This repository is a backup of the source code and assets.

## Features

- Songbook with search and filters for songs, music videos and backing vocals
- Karaoke playback with MIDI soundfont music and on-screen lyrics
- Live score for the singer
- Reserve queue for the next songs to play
- Settings for audio, lyrics and storage
- Storage location setting: keep files on internal storage or on an SD card
- Default content packs in OBB files, plus user folders in `.MegaHub` for your own files
- Phone remote app to browse the songbook and control playback over Wi-Fi

## How files are stored

| Type | Location |
|---|---|
| Default content (packs) | OBB folder `Android/obb/com.rjayon.megahub/` |
| User files | `.MegaHub` folder on the device (or SD card, if you change it in Settings) |

User folders: `BGVs`, `Songs`, `Musics`, `MVs`, `SoundFonts`, `Fonts`

## Built with

- Kotlin
- Android SDK
- Native C++ MIDI synth with SoundFont support

## Status

The app is in active development. This repo is used to back up the project.

## Note

MegaHub is a personal project. All rights reserved.
