# FINANIME

FINANIME is an Android-ready anime discovery app and personal video player built with Vite + Capacitor.

## Features
- Browse and search anime metadata through the public Kitsu API.
- View titles, posters, synopsis and save a personal watchlist.
- Play local video files selected from the device.
- Play direct HTTP(S) video URLs when the source allows playback and Android WebView supports the media format.

## Streaming note
Kitsu provides catalog metadata, not episode streams. FINANIME does not bundle copyrighted anime or unauthorized streaming links. To watch an episode, choose a video file you own or have permission to use, or a direct video URL from a licensed provider. A regular webpage URL is not necessarily a playable video URL.

## Run locally
```bash
npm install
npm run dev
```

## Build APK
Open **Actions → Build Finanime APK** and run the workflow, or push a change to the app files on `main`. Download the `Finanime-debug-APK` artifact when the build succeeds.

Package: `com.finza.finanime`
