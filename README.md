# Haazri

Offline-first attendance management for classes. Data stays in your browser.

A single-file web app (HTML, CSS and JS in `index.html`) that installs as a PWA and works offline. No build step, no backend.

## Run locally

Service workers need `http://`, not `file://`:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000

## Deploy with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Your app will be live at `https://<your-username>.github.io/haazri/`

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | Install metadata (name, icons, colours) |
| `sw.js` | Service worker for offline use. Bump the `CACHE` name when you update files |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App icons |

Replace the generated icons with your own artwork any time, keeping the same file names and sizes.
