# LibriVox Retro Macintosh Player

This repo is a single-file browser prototype for a retro Macintosh-styled LibriVox audiobook player. The app is implemented entirely in [librivox_retro_mac_player.html](/home/manuel/code/wesen/2026-03-22--librivox-player/librivox_retro_mac_player.html).

## Open the prototype

Open the HTML file directly in a browser:

```bash
xdg-open /home/manuel/code/wesen/2026-03-22--librivox-player/librivox_retro_mac_player.html
```

Or just open:

- `/home/manuel/code/wesen/2026-03-22--librivox-player/librivox_retro_mac_player.html`

No build step or local server is required.

## What it includes

- retro Macintosh window chrome and styling
- a hardcoded sample LibriVox catalog
- browser audio playback via `new Audio()`
- chapter navigation, seek, speed, and volume controls
- corrected Archive.org URLs for the current sample books

## Project report

The longer project report lives in:

- [PROJ - LibriVox Player - Retro Macintosh Browser Audio Prototype.md](/home/manuel/code/wesen/2026-03-22--librivox-player/PROJ%20-%20LibriVox%20Player%20-%20Retro%20Macintosh%20Browser%20Audio%20Prototype.md)

That note describes the architecture, implementation details, and the recent source URL fixes.
