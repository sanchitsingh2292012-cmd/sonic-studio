# SONIC Studio

A responsive, dark, browser-based music library for importing and previewing local audio files.

## Run

Open `index.html` in a modern browser, or publish the repository with GitHub Pages.

## Features

- Import audio files or a folder; drag and drop is supported.
- Search and sort the local session library.
- Preview tracks, seek and adjust volume.
- Edit track details in the current browser session.
- Convert browser-decodable audio to MP3 at 128, 192 or 320 kbps using a client-side encoder.
- Download original files or converted MP3 files.

Audio is processed in the browser. The MP3 encoder is downloaded from a CDN when conversion is first used. Browser format support varies. This lightweight version does not persist imported audio after the tab is closed and does not write edited metadata back into the original files.

## Publish with GitHub Pages

1. Open **Settings → Pages** for this repository.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` deploys the site from the `main` branch.

After the first successful deployment, the site URL is:

https://sanchitsingh2292012-cmd.github.io/sonic-studio/
