# MegaHub

MegaHub is an Android karaoke app for singers and karaoke hosts. Browse songs, play music videos and backing vocals, sing with lyrics, and get a live score. You can also control playback from your phone.

This repository is a backup of the source code and assets.

> **Transparency note:** This app was vibe coded. It was built by working with AI coding tools, guided by a human.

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

## How this app was made

MegaHub was vibe coded. Most of the code, fixes and checks were written with AI coding tools. A human chose what to build, tested the app on real devices and directed each change. I share this openly so anyone using or reading this project knows how it was made.

## Status

MegaHub is still in the build and test phase. It is not fully finished yet. I am getting closer to the point where I can deploy and maintain it.

This repo is used to back up the project while it is in development.

## Note

MegaHub is a personal project. All rights reserved.
