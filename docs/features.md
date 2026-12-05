# Features reference (moved from CLAUDE.md 2026-12-05)

## Moved from CLAUDE.md (2026-12-05)

- **Inputs:** total video length first; chapters = name + **start timestamp** (ms precision OK);
  resolution (incl. vertical presets). Width mode **equal (default)** / by-length and FPS live under
  "advanced" (see Progressive disclosure).
- **Chapters auto-sort** by start time (`sortChapterRows()`); a blank new row stays last until filled.
- **Import markers** (`#importToggle` panel in the Chapters card): paste a list (name + timecode per
  line) or upload a **DaVinci EDL** (Timeline → Export → Timeline Markers to EDL). `parseMarkers`
  routes to `parseEDL` (pairs `|M:name` with the event's record-in TC) or `parseLineList` (finds the
  timecode token per line, rest = name). `tcToSec` handles `HH:MM:SS:FF` frames (uses the FPS select),
  `HH:MM:SS(.mmm)`, `MM:SS`. **`#importOffset`** (default on) subtracts the earliest marker so the
  first chapter = `0:00` (Resolve timelines start at `01:00:00:00`). `applyImport` replaces the rows
  (reuses `addChapterRow`/`sortChapterRows`) and warns if the last chapter exceeds the total length.

- **Two indicator layers, independently toggleable (can show both at once):** horizontal **bar**
  (`showBar`, default on) + **circle timer** (`showCircle`, default off). `renderFrame` composes them
  (`if (showBar) renderBar; if (showCircle) renderCircle`). The circle has a **`circleShowName`** flag:
  on = full Pomodoro (chapter name + countdown); off = a small **side timer** (countdown only, centered
  in the ring) for the bar+timer combo — names already live in the bottom bar. Enabling the circle the
  first time auto-defaults it to small/corner/no-name (`circleSizeFrac 0.16`, `circlePos br`).
  **`circlePos` is a 3×3 grid** — row (`t`/`m`/`b`) + col (`l`/`c`/`r`), e.g. `tl`,`tc`,`tr`,`ml`,`mc`,
  `mr`,`bl`,`bc`,`br` (9 positions); old `center` maps to `mc`. Legacy
  `style.layout` ('bar'|'circle') is still honored as a fallback when the flags are absent.
- **Timer styling (dedicated circle controls):** ring color (`circleUseChapterColor` on = follow the
  active chapter; off = custom `circleRingRGB`), ring thickness (`circleThicknessFrac`), text size
  (`circleTextScale`, multiplier on name+timer), text color (`circleTextRGBA`), background color +
  opacity (`circleBgRGBA`), and its own font (`circleFontFamily`, `''` = follow the main `fontFamily`).
- **Direction:** **LTR (default)** / RTL toggle — flips chapter order + playhead; the scrubber's
  direction follows it.
- **Bar geometry:** height, vertical position (up to the very top, `barYCenterFrac` max 1.0),
  crop from **top/bottom** (`cropTopFrac`/`cropBottomFrac` clip the bar), corner radius.
- **Uniform label size:** all chapter names render at one size — `renderBar` finds the largest size
  (≤ the slider) that fits every label, no per-chapter shrinking.
- **Playhead marker:** shape (bar/line/triangle/circle/none) + width + color.
- **Fonts:** system Arial + Google Hebrew fonts (Heebo, Open Sans, Noto Sans, Assistant, Rubik,
  Alef, Miriam Libre + display faces); loaded before render. Text color picker.
- **Subtitles:** upload `.srt` → RTL subtitles rendered in preview, overlay, and burn-in
  (size/position/color/bg controls; card appears when an SRT is loaded).
- **Optional video upload:** auto-detects duration / resolution / FPS (`HTMLVideoElement` metadata +
  `requestVideoFrameCallback` fps sample — no full-file read), shows the real footage **behind the
  bar** in the preview. **Scrub keeps playing** (seek doesn't pause), and **capture buttons**
  (➕ under the scrubber, ◎ per row) drop a chapter at the live playhead time.
- **Scrubber zoom + ruler (precision):** the scrub slider maps to a **window** of the timeline
  (`videoLength / zoom`), so on a long video you can pinpoint exact seconds. Zoom −/+ (1×→32×;
  the window auto-recenters on the playhead, and follows it during playback). A **ruler canvas**
  (`#ruler`) above the scrubber shows two zones: an **overview** (whole video with the current
  window highlighted + playhead dot — click anywhere to jump) and a **tick ruler** of the current
  window with time labels (click to jump within the window). **Nudge ◁ ▷** step one frame
  (`1/fps`). The time label switches to **ms precision** (`m:ss.mmm`) when zoomed. State:
  `zoom`/`winStart` + `scrubToProgress`/`progressToScrub`/`drawRuler` in `app.js`; `progress`
  (0..1 of the whole video) stays the source of truth, so **at zoom=1 behavior is byte-identical**
  to before (the whole existing test suite stays green). The ruler mirrors in RTL.
- **Layout UX:** cards are **collapsible** (Design + Export collapsed by default) and
  **drag-to-reorder** via the ⠿ grip (order persisted in `localStorage` `chapterbar.cardOrder.v1`).
  Preview is **sticky**.
- **Progressive disclosure (basic vs advanced):** to avoid overwhelming new users, each busy section
  keeps a few common controls visible and tucks the rest in a native `<details class="adv">`
  ("הגדרות מתקדמות"), closed by default — pure CSS, no JS. Basic = video length, resolution,
  chapters+import, bar/timer toggles, font + text color, bar height + position, timer size + position
  + show-name. Advanced = FPS, **width-mode** (moved out of the Chapters card), direction, crop, label
  size, corner radius, bar bg opacity, playhead, and all timer color/thickness/text-size/font controls.
- **Validation:** video length must exceed the last chapter's start; otherwise a warning shows and
  both export buttons are disabled.
- **Reset buttons:** "↺ איפוס העיצוב" restores all design controls to defaults; "↺ איפוס הפרקים"
  restores the default chapter rows (both confirm() first).
