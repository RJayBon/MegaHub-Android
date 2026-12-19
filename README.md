# MegaHub

MegaHub is an Android karaoke app for singers and karaoke hosts. Browse songs, play music videos and backing vocals, sing with lyrics, and get a live score. You can also control playback from your phone.

This repository is a backup of the source code and assets.

> **Transparency note:** This app was vibe coded. It was built by working with AI coding tools, guided by a human.

## Current features

### Library
- Scans songs from internal storage and the user folders
- Song list with search, artist view, favourites and new songs
- Song codes for quick entry
- Export the songbook to XLS

### Playback
- MIDI playback with SoundFont music, plus MP3 music and music videos
- One player screen for all three kinds
- On-screen lyrics with timing, lyric styles and a lyric colour picker
- Key change, tempo change and a channel mixer
- Guide vocal on or off, with count-in and interludes
- Backing vocals in the background of the stage
- Reserve queue: line up the next songs and start them when the current one ends

### Singing and scoring
- Microphone input with effects and an equalizer
- Volume levels for music, mic and backing vocals
- Live score at the end of a song

### Look and feel
- Background clips and photos on the stage
- Intro and marquee text
- Landscape layout built for tablets and TV screens

### Controls and settings
- TV remote support
- Grouped Settings screens for audio, lyrics and more
- App Lock to keep some settings safe
- Backup and restore
- Factory reset
- Help screen
- Storage location: keep content packs and user files on internal storage or on an SD card
- Wi-Fi and Bluetooth quick toggles

### Content
- Default content packs in OBB files (songs, music videos, music and SoundFonts)
- User files in the `.MegaHub` folder

### Not finished yet
- Phone remote app (songbook and remote control over Wi-Fi)
- Content download inside the app
- Recording (paused for now)
- Zip library support
- Full interface overhaul, screen by screen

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
