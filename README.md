# Tayyaba & Akil — Nikah Invitation

## Files
- `index.html` — the wedding invitation website
- `music.mp3` — **add your own MP3 file here** (same folder as `index.html`)
- `.nojekyll` — GitHub Pages helper

## Important: music filename and autoplay
Rename your soundtrack exactly to `music.mp3` and upload it beside `index.html` in the repository root. The soundtrack starts when a guest clicks **Open Your Invitation**. Browsers generally block automatic sound before a visitor interacts with a page, so starting on that first click is the reliable way to have music begin as the invitation opens. There is no play/pause button.

If your MP3 has a different filename, either rename it to `music.mp3` or change the `src="music.mp3"` value in the audio element in `index.html` to match the exact filename (including uppercase/lowercase).

## Publish with GitHub Pages
Upload `index.html`, `.nojekyll`, and `music.mp3` into the **repository root** (not inside an extra nested folder). In Settings → Pages, select Deploy from a branch, branch `main`, folder `/ (root)`.
