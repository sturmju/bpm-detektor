# BPM Detektor

A lightweight, zero-dependency **live BPM (tempo) detector** running completely locally in your browser — using the Web Audio API (**spectral flux + autocorrelation**) over your device's microphone, plus a **Tap Tempo** fallback. Installable as an offline-capable PWA.

**Live Demo:**
- **BPM Detektor:** https://sturmju.github.io/bpm-detektor/
- **Making-of (German):** https://sturmju.github.io/bpm-detektor/entstehung.html

> **Language note:** The app UI and making-of notes are in **German**.

## Backstory

Built for band rehearsals and everyday music listening whenever you want to quickly check a song's tempo on your phone — without installing bloated ad-supported apps or sending microphone audio to any server. Everything runs 100% client-side in a single HTML file and works offline once installed to your home screen.

## Highlights

- **Real-time microphone BPM detection:** Computes spectral flux onsets and autocorrelation directly via the Web Audio API (`navigator.mediaDevices.getUserMedia`).
- **Tap Tempo fallback:** Tap along manually to measure tempo even in noisy or quiet environments.
- **Zero backend & privacy-first:** Audio never leaves your device; no analytics, no cookies, no external requests.
- **Installable Offline PWA:** Includes Web App Manifest, custom icons (192/512/maskable), and a network-first Service Worker.

## Running Locally

Microphone access (`getUserMedia`) and Service Workers require a secure context (`https://` or `http://localhost`):

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ in your browser.

## Author & License

- **Author:** Jürgen Sturm — https://jsturm.de/
- **License:** MIT — see [`LICENSE`](LICENSE).
