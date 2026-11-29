# CITi Audio Player

Browser audio player built with plain JavaScript, HTML and CSS. It plays a fixed playlist with cover art, a clickable progress bar and track controls.

## Features
- Play and pause, previous and next track
- Skip forward or back 10 seconds
- Clickable progress bar with elapsed and total time
- Cover, title and artist shown for the current track
- Plays the next track automatically when one ends

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript (no framework, no build step)

## Getting Started

### Prerequisites
- A modern web browser
- Your own MP3 files: the audio tracks are not included in this repository

### Installation
```bash
git clone git@github.com:IgrPhillipe/citi-audio-player.git
cd citi-audio-player
```

The original MP3 files were removed for copyright reasons; only the cover images remain in `audio/`. The playlist in `scripts/data.js` expects these files in the `audio/` folder at the repository root:

```text
audio/American-Girl.mp3   American Girl (Ta-Ku, Wafia)
audio/Faceless.mp3        Faceless (Beshken, Gus Dapperton)
audio/Good-News.mp3       Good News (Mac Miller)
audio/GPS.mp3             GPS (Galimatias, Bas)
audio/Moon.mp3            Moon (Kid Francescoli)
```

Copy your own MP3 files there under those names. To use other tracks, edit the `title`, `artists`, `file` and `cover` entries in `scripts/data.js` and keep each file and cover in `audio/`.

### Running
Open `index.html` in a browser.

## Project Structure
```text
audio/     cover images (add your MP3 files here)
icons/     SVG icons for the player controls
scripts/   playlist data and player logic
styles/    player and progress bar styles
```

## Context
Built in late 2020 for the JavaScript challenge of the CITi selection process. No longer maintained. The [GitHub Pages deploy](https://igrphillipe.github.io/citi-audio-player/) no longer has the audio files, so it shows the player without sound.
