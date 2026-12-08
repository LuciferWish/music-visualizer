# Waveform — Music Visualizer

A single-file, browser-based music visualizer. Drop in any audio file and watch
the spectrum, waveform, and a radial "circle" visual react in real time.

No build step, no install, no dependencies, no upload to a server — it all
runs in the tab with the Web Audio API.

## Run

Open `index.html` in any modern browser (Chrome / Edge / Firefox).

```
./index.html   (double-click it, or drag into a browser window)
```

Optionally serve the folder (not required):

```
python -m http.server 8734
# then open http://localhost:8734
```

## Use

1. **Choose audio** — pick an MP3 / WAV / OGG / FLAC / M4A file.
2. **Play / Stop** — or click the canvas to toggle.
3. **Switch visual** — Bars, Wave, Circle, or All (bars + wave together).

## Notes

- Audio is decoded locally in the browser; nothing is sent to a server.
- Works best when the tab is in focus (the browser throttles `requestAnimationFrame`
  in background tabs, so visuals pause when you switch away).
- You can add your own palettes by editing the gradient in `drawBars()`.
