# Marper and Peekaboo's Super Soccer

Arcade 2v2 soccer with Marper, Peekaboo, Foley and Idge. Everything (code, art, fonts) is inside `index.html`, and `music-one-ball.mp3`, `music-one-team.mp3` sit beside it.

## Put it online with GitHub Pages

1. Sign in at github.com and create a new **Public** repository (for example `marper-peekaboo-super-soccer`).
2. **Add file → Upload files**, drop in every file from this folder (no folders), then **Commit changes**.
3. **Settings → Pages**: Source **Deploy from a branch**, branch **main**, folder **/ (root)**, **Save**.
4. After a minute or two the game is at `https://YOUR-USERNAME.github.io/marper-peekaboo-super-soccer/`.

## Install it on a phone

- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.
- **Android (Chrome):** open the link, tap **⋮ → Add to Home screen** (or **Install app**).

It opens full-screen from its own icon and keeps working offline after the first visit.

## Updating

Upload the new `index.html` over the old one (same name). The update appears the next time the game is opened with an internet connection. If a home-screen icon looks out of date, delete the shortcut and add it again.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game |
| `music-one-ball.mp3` | Music |
| `music-one-team.mp3` | Music |
| `manifest.json` | Name, icon and colours used when installed to a home screen |
| `sw.js` | Offline support |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon-32.png` | App icons |
| `FONTS-LICENSE.txt` | License for the built-in fonts |
