# opentools

Small tools that run entirely in your browser. No accounts, no uploads, no build step.

- **Remove background**: bundled AI model (ISNet, via imgly background-removal) plus erase, restore and magic wand brushes
- **YouTube download**: stream links from public Piped servers; mp3/wav/merged video made in-page with ffmpeg.wasm
- **Image convert**, **QR code**, **Palette**

Everything it needs is in `vendor/` (model, wasm, fonts), so it works from GitHub Pages with no CDN.
Enable Pages: Settings, Pages, Source "GitHub Actions". Serve locally with `python3 -m http.server`.
