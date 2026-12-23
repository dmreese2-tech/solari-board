# Solari Board Console

A self-contained, browser-based Solari-style split-flap departure board.
Manage flight data, watch it flip in with authentic mechanical clack audio
(sampled from a real split-flap recording), and export the animation as a
downloadable video clip.

**[Open it](https://apps.upstage.systems/solari-board/)** · part of the Upstage Systems apps at [apps.upstage.systems](https://apps.upstage.systems/)

## Features

- 4 to 16 rows with Flight / Destination / Gate / Depart columns, plus an optional Status column
  (ON TIME, BOARDING, DELAYED and so on, with optional status colors)
- Cues: save sets of flights and flip between them, with number-key hotkeys
- Live mode: a full-screen board for a projector or TV, driven by hotkeys from Companion or a Stream Deck
  (1 to 9 cues, N next, B back, P populate, U update, 0 blank, L live, Esc leave)
- Show files: save and open a show's flights, cues, colors, column names and video settings as `.solari.json`;
  the browser also keeps your latest work between visits
- Reorder rows with per-row move controls
- Two animation modes:
  - **Populate Board** — full cascading flip from blank to your data (the "establishing" clip)
  - **Apply Update** — only the fields that changed flip, everything else holds (the "board update" clip)
- Board text takes letters, digits and `. - : / ' &`; accents are dropped (SÃO PAULO shows as SAO PAULO)
- Real mechanical clack audio, sampled from an actual split-flap display recording, embedded directly in the page
- One-click recording: captures the board + audio to a downloadable `.webm` video in a 16:9 frame at
  720p, 1080p (default) or 4K, with the board name in the frame as an option
- Fully customizable appearance:
  - Background color
  - Default text color, with independent overrides per row and per column
  - Board name and its font size
  - Column label font size

## Usage

Just open `index.html` in a browser — no build step, no server, no dependencies.
The board, its code and the audio samples are all in `index.html`. The `assets/` folder holds the
Upstage Systems fonts, logo and stylesheet; keep it beside `index.html` when you copy the app.

1. Fill in the rows, or click **Load Sample Data**.
2. Click **Populate Board** to record the opening cascade.
3. Edit whatever fields changed, then click **Apply Update** to record the transition.
4. Download the resulting `.webm` clip(s) and chain them together in your video editor.

`.webm` is what browsers can record natively. If you need `.mp4` for your editing
pipeline: `ffmpeg -i clip.webm clip.mp4`

## Look

The console uses the Upstage Systems dark theme (Oswald, Inter and IBM Plex Mono, amber accent),
the same tokens as the other apps at apps.upstage.systems. The Appearance panel changes only the
board itself, so the console keeps its look whatever colors a show uses.

## Tech notes

Pure HTML/CSS/JS, no frameworks. Rendering is done on `<canvas>` frame-by-frame;
video export uses `canvas.captureStream()` + `MediaRecorder`, mixed with a
Web Audio graph (with a limiter to keep dense flap cascades from clipping).

## License

MIT — do whatever you'd like with it.
