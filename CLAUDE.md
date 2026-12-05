# chapter-bar-web

Browser-based generator for an animated **chapter progress bar** (and a circle/Pomodoro
indicator) for videos — no DaVinci Resolve, no editing software, no server. Everything runs in
the visitor's own browser. Hebrew RTL UI.

- **Live:** https://omri-il.github.io/chapter-bar-web/ (GitHub Pages, `master` root)
  - **Branded link:** `omri-iram.co.il/bar` is not set up (404 on 2026-12-05); the github.io link stays the canonical URL. The deferred plan is in docs/HISTORY.md.
- **Tutorial:** usage video (YouTube `xoZAIzwicV4`) embedded in a collapsible `<details class="tutorial">` below the header.
- **Origin:** port of `davinci-automation/scripts/chapters/render_chapter_bar_flat.py`
  (same palette, layout fractions, dim/fill math) to Canvas2D.
- **Audience:** non-technical / CapCut creators (burn-in MP4) + pro editors (transparent overlay).

## Architecture
Static site — vanilla JS + Canvas2D, **no build step**. Libraries load from jsDelivr as ES modules.
Nothing is uploaded to any server; the user's video for burn-in stays local.

```
index.html            # Hebrew RTL UI (cards in .controls + sticky .preview-pane)
css/style.css
js/bar-engine.js      # pure drawing core — no DOM/Resolve deps
js/app.js             # form state, preview, upload/metadata, exports wiring
js/export-overlay.js  # transparent WebM via MediaRecorder
js/export-burnin.js   # MP4 burn-in via mp4box.js + WebCodecs + mp4-muxer
tests/                # Playwright scripts (see "Testing")
```

### Engine (`bar-engine.js`)
- `DEFAULT_STYLE` — all visual constants (mirrors the Python script). `*Frac` values are fractions
  of frame height/width so everything scales with resolution.
- `buildChapters(rows, mode, videoLengthSec, style)` — **start-time model**: each chapter has a
  `startSec` (read off the playhead); end = next chapter's start; last ends at video length. Rows
  sorted by start. `mode`: `'equal'` (default — equal segment widths) or `'length'` (proportional
  to duration). Returns `{name, sp, ep, durSec, startSec, endSec, rgb}`.
- `visualProgressFromTime(elapsedSec, chapters)` — maps real elapsed seconds to a 0..1 position on
  the bar, so the playhead stays time-accurate even in `equal` mode.
- `renderFrame(ctx, {progress, elapsedSec, chapters, width, height, layout, style, subtitles})` —
  clears, then **composes** the enabled layers (`if (style.showBar) renderBar`; `if (style.showCircle)
  renderCircle` — both can draw at once), then `renderSubtitles`. `renderBar` = horizontal bar;
  `renderCircle` = ring with countdown (+ chapter name unless `circleShowName` is off). **RTL bar**
  mirrors geometry via a canvas transform; labels are drawn un-mirrored so text isn't reversed.
- `formatClock(sec)` — short Hebrew ETA string.

## Features (current)
Full feature reference (inputs, marker import, timer layers, scrubber zoom, layout UX, progressive disclosure, validation, resets): docs/features.md. Before you touch a control, read it.
- **Bar look (`#barLook`, `style.look`):** **`academy` (default)** = the business's dark bar
  (Omri 2026-11-15; values = claude-config `design/business-brand.json` → `chapter_bar`, the same as
  davinci-automation `--palette academy`): navy cells at 0.93, played chapters `#1A365D` with `#9FB2D4`
  text, the chapter that plays = ONE ochre `#FFC250` tag with navy text, later chapters white, Rubik
  500/700, **no playhead**. Drawn by `renderBarAcademy`; the font select's default (Arial) means Rubik
  in this look. The timer ring is ochre on a navy track. **`colors`** = the classic look (a colour per
  chapter + playhead, `renderBarColors`), for GEG and anyone who wants it. Playhead tests pick `colors`.
- **Page look:** the business design language (navy `#002045`, white cards, ochre only on the burn-in
  button, Rubik titles + Assistant text). The preview canvas stays dark (it stands in for a video).

## Exports
- **Overlay (`.webm`, transparent):** `MediaRecorder` VP9/VP8 with alpha (WebCodecs can't encode
  alpha in Chromium). Records in real time. For Premiere/FCP/Resolve/OBS.
- **Burn-in (`.mp4`):** `mp4box.js` demux → `VideoDecoder` → composite bar/subtitles →
  `VideoEncoder` (H.264) → `mp4-muxer`; audio decoded to PCM and re-encoded to AAC. Requires
  **WebCodecs (desktop Chrome/Edge)** — UI feature-detects and guides otherwise.
- Both show live **percentage + ETA** ("מייצר פס ההתקדמות… NN% · נותרו כ-X").

## Conventions
- **Cache-busting (important):** when you change any JS or CSS, bump the `?v=N` on the entry
  `<script src="js/app.js?v=N">`, the `css/style.css?v=N` link, AND every `./*.js?v=N` import in
  app.js / export-overlay.js / export-burnin.js to the same N. Quick:
  `sed -i 's/?v=[0-9]\+/?v=N/g' index.html js/app.js js/export-overlay.js js/export-burnin.js`.
  Without this, GitHub Pages + browser caching serves a mismatched old/new set and the UI breaks.
  Tell the user to hard-refresh (Ctrl+Shift+R) after each deploy.
- If the visual constants in `render_chapter_bar_flat.py` change, update `DEFAULT_STYLE` to match.

## Run locally
```bash
python -m http.server 8123   # then open http://localhost:8123
```

## Testing (Playwright, headless chromium)
`npm install -D playwright && npx playwright install chromium`, start the server on 8123, then e.g.:
```bash
node tests/test_preview.mjs      # loads page, preview renders, no JS errors
node tests/test_overlay.mjs      # transparent WebM export
node tests/test_burnin.mjs       # MP4 burn-in (generate C:/tmp/sample.mp4 first)
```
Notes: tests that interact with controls first **reveal** them — expand collapsed cards AND open the
advanced `<details>`:
`document.querySelectorAll('.card.collapsed').forEach(c=>c.classList.remove('collapsed')); document.querySelectorAll('details').forEach(d=>d.open=true);`
(controls inside a closed `<details>` aren't clickable). The bar/timer are toggled via the
`#showBar`/`#showCircle` checkboxes (not a `data-layout` toggle), and `<h2>` headings are replaced by
`.card-title` after the collapsible transform — select that, not `h2`. Native HTML5 drag-and-drop
can't be triggered by Playwright's synthetic mouse — verify reorder by dispatching `DragEvent`s
(see `tests/test_dnd_events.mjs`).

## Known limitations / deferred
- **Google Drive links not supported** (CORS blocks cross-origin fetch; the URL-load field was
  removed). Reliable path: download the file from Drive and upload it.
- **Split video into per-chapter clips** — planned follow-up (per-segment encode + audio + zip).
- Burn-in and drag-to-reorder need a desktop browser; mobile support is limited.

## Deploy
Push to `master`; GitHub Pages serves the repo root. Allow ~1–2 min, then hard-refresh.

## QR on the front page
`qr.svg` is for someone watching on a projector or YouTube. It holds the fixed address `https://omri-il.github.io/chapter-bar-web/` only, made once with `segno` (error M, border 2). Nothing is generated at run time and no outside service is called.
