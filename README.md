# SONIC Studio

**Sound, elevated.**

A premium, fully client-side music library manager inspired by Apple Music.  
Import audio, edit metadata, convert to high-quality MP3, and export organised files ready for a microSD card / portable player.

## Features

- **Import** — Drag & drop or multi-select. Supports MP3, WAV, FLAC, M4A, AAC, OGG (browser decoding limits apply).
- **Library** — Beautiful list + card views, search, sort, remove tracks, instant preview player.
- **Metadata Editor** — Edit title, artist, album, year, track number, genre and album artwork. Changes are embedded in exported MP3s.
- **Real MP3 Conversion** — Uses lamejs in the browser. Choose 128 / 192 / 320 kbps. Actual encoding with progress — no fake animations.
- **Export** — Individual MP3 downloads or ZIP with `Artist/Album/Track.mp3` folder structure + full ID3 tags.
- **No accounts, no servers, no paid APIs** — Everything runs locally in your browser.
- **Responsive** — Works on phones, tablets and desktops.

## How to run

### Option 1 — Simple (recommended for quick test)
1. Open the folder `SONIC-Studio` in any modern browser.
2. Double-click `index.html`  
   *(Note: some browsers restrict local file access for audio/modules. If something fails, use Option 2.)*

### Option 2 — Local server (best experience)
```bash
cd SONIC-Studio
# Any of these:
npx serve .
# or
python3 -m http.server 8080
# or
php -S localhost:8080
```
Then open http://localhost:8080 (or the port shown).

### Option 3 — Deploy
Upload the entire `SONIC-Studio` folder to any static host (Netlify, Vercel, GitHub Pages, Cloudflare Pages, etc.).

## Requirements

- Modern Chromium, Firefox or Safari (Chrome / Edge recommended for best audio format support).
- Internet connection only for loading CDN libraries on first open (lamejs, JSZip, FileSaver, jsmediatags, browser-id3-writer). After that everything stays offline.

## Technical notes

- Audio decoding uses the Web Audio API (`decodeAudioData`).
- MP3 encoding uses **lamejs**.
- ID3 tags written with **browser-id3-writer**.
- ZIP creation with **JSZip**.
- Metadata reading with **jsmediatags**.
- All processing is 100 % local — your music never leaves the device.

## Colour palette

- Deep charcoal / warm black backgrounds
- Ivory & stone-grey text
- Subtle beige accents
- No neon, no generic blue dashboard look

## File structure

```
SONIC-Studio/
├── index.html
├── css/
│   └── styles.css
├── js/
│   ├── utils.js
│   ├── audio-engine.js
│   └── app.js
└── README.md
```

Enjoy your elevated sound.
