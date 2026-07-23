https://ibka512.github.io/archive-of-vanishing-sounds/

# Archive of Vanishing Sounds — Living Archive Edition

An interactive, local-first digital art archive by **ib_ka**. The project combines editorial design, generative music, browser-based field recording, a 2D archive room, a generative exhibition, daily editions and an author workspace.

## Privacy and sound

- Microphone access is requested only after the visitor presses the recording button.
- Recordings are stored locally in IndexedDB and are never uploaded by this site.
- Visitor entries, archive history and author settings remain in the current browser unless exported.
- The built-in audio engine produces music only. No ambient noise or interface sound effects are added.

## Run locally

Serve this directory over HTTP so the service worker and microphone APIs can work:

```sh
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Files

- `index.html` — Studio Edition base and complete page content
- `living.css` — Living Archive visual system
- `living.js` — recorder, history, room, exhibition, archive personality and PWA runtime
- `manifest.webmanifest`, `sw.js`, `icon.svg` — installable offline app assets
