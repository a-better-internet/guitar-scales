# SPEC: Neckmap (guitar scale visualizer, v2)

Status: **Approved by the user and built (v2).** See §12 for build notes and deviations.
Scope: the single file `index.html`, with no build step, no frameworks, and no network access at runtime (it must work from `file://`). See `CLAUDE.md`.

---

## 1. Where we start

- `index.html` is malformed: a whole `<!DOCTYPE html>` document sits inside another `<body>`.
- The board is a fixed 60px CSS grid with 12 frets plus the open string, and has no responsive layout.
- There are 11 scales stored as semitone arrays. Notes are spelled with sharps only, so F major shows `A#`, not `Bb`.
- Each string has a `<select>` for its tuning. There are no presets.
- The inlays are buggy: the 12th-fret double dot never renders (`rowIndex === 4` is filtered out), and the dots use magic pixel offsets.
- There is no persistence, no theme, and no labels on the controls.

## 2. Goals

1. The app works fully on phones in both orientations, and every label reads upright.
2. A preset dropdown offers 30 tunings, and each string can still be set by hand.
3. Text is readable and controls are easy to hit, from 360×640 to 1440×900.
4. Light and dark themes.
5. The fretboard looks like a real one, and the notes stay legible on it.
6. Correct note spelling, label modes and a larger scale library.
7. Valid single-document HTML. Choices persist between visits.

## 3. Non-goals (this build)

- PWA, service worker, native apps, accounts, backend, analytics.
- Sound of any kind (it is in the backlog).
- Share links and left-handed mode (backlog).
- Instruments other than 6-string guitar.
- Locking the physical screen orientation (iOS Safari can't). We change the layout instead.

## 4. Decisions

**Terms.** String 1 is the high E (thinnest) string and string 6 is the low E (thickest), whatever the tuning. Fret 0 is the open string.

| # | Decision | Reason |
|---|----------|--------|
| D1 | The board is horizontal in landscape. In portrait it runs down the screen, with all text upright (§5). | The user's answer to Q1, reading A. |
| D2 | **Portrait layout** applies when `(orientation: portrait)` **and** the viewport width is under 700px. Every other viewport gets the horizontal board, including a 768×1024 tablet. | One rule that can be tested. Tablets have room for the horizontal board. |
| D3 | In portrait, the nut is at the top, frets run downward, string 6 (low) is on the left and string 1 on the right. | The user's answer to Q2. It matches chord diagrams. |
| D4 | **(proposed)** In landscape, the nut is on the left and string 1 is at the top (tab convention, as in today's app). | It is the portrait board turned 90° counter-clockwise, and it matches tablature. |
| D5 | **(proposed)** Draw the board as inline SVG, computing coordinates for each orientation. Never apply a CSS `rotate()` to the board. | Text is upright by construction. Selects, hit-testing and scrolling keep working. |
| D6 | 15 frets plus the open string. | The user's answer to Q3. See §8. |
| D7 | Spelling follows the key and scale, with an Auto / ♯ / ♭ override (§7). | The user's answer to Q4. |
| D8 | In this build: **label modes** (Notes / Intervals / Degrees) and the **expanded scale library** (§7). Everything else in §9 goes to the backlog. | The user's answer to Q5. |
| D9 | 30 tuning presets (§6). Choosing a preset sets all six string selects. Preset matching compares pitch classes only. If a hand edit produces an exact preset, that preset is selected. Anything else shows **"Custom"**. | Requirement 2 and the user's answer to Q6. "Custom" never shows when the strings match a preset. |
| D10 | The per-string selects use one fixed spelling: **C C# D Eb E F F# G Ab A Bb B** (flats, except F# and C#). Preset option text uses each tuning's conventional names (for example "Drop C# — C# G# C# F# A# D#"). | The selects stay predictable, and the preset names stay idiomatic. The two may differ. That is intended. |
| D11 | **(proposed)** Use native `<select>` elements restyled with `appearance:none`, 44px minimum height, 16px text, and `<optgroup>` for the presets. | Native pickers work best on touch and are accessible for free. |
| D12 | **(proposed)** Compressed realistic fret spacing (§7). Equal spacing takes over when frets get too narrow. | It looks like a real neck without hurting readability. |
| D13 | Rosewood fingerboard in both themes, with pearl inlays. | The user's answer to Q7. |
| D14 | Three theme modes: System (the default), Light and Dark. The choice persists. Themes swap CSS variables only. | Requirement 4 and `CLAUDE.md`. |
| D15 | First visit: Standard tuning, key A, minor pentatonic, Notes labels, Auto spelling, System theme. | The user's answer to Q8. |
| D16 | The app is named **Neckmap**. The name appears in `<title>`, the header and the storage key. **No trademark or domain check has been done.** | The user's answer to Q9. |
| D17 | Save choices in `localStorage` under `neckmap.v1` (one JSON object) inside a try/catch. If storage fails, use the defaults silently. | `CLAUDE.md` persistence rule. |
| D18 | **(proposed)** One mutable state object, `app`. Constant data tables (`NOTES`, `SCALES`, `TUNINGS`) are module-level `const`s. This is allowed under `CLAUDE.md`'s "one state object" rule, because they are data, not state. | Clarifies the rule for the builder. |
| D19 | The root is a rounded square. Other notes are circles. | Colour-blind-safe shape difference (`CLAUDE.md`). |
| D20 | Fix the document: one `<!DOCTYPE html>`, one `<html lang="en">`/`<head>`/`<body>`, charset, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<meta name="color-scheme" content="light dark">`, and a `<label>` for every control. | The current structure is invalid. `viewport-fit` is needed for notched phones. |

## 5. Requirement 1: orientation

**User's words:** "The fretboard always stays in landscape/horizontal view regardless of screen orientation BUT the letters and numbers flip so they can be read without reading them sideways."

**Interpretation (A), the literal reading.** The board stays landscape *relative to the device*. Hold the phone in portrait, and the board's long axis runs along the screen's height (nut at the top, frets going down). The letters and numbers "flip" so they read upright in portrait. In landscape, the board lays out horizontally. The user never tilts their head.

Rejected alternatives: (B) a horizontal board that scrolls sideways in portrait (about 5 frets visible at 360px); (C) a "please rotate" overlay (fails with rotation lock on); (D) CSS-rotating the board and counter-rotating the labels (breaks selects and hit-testing; D5 gives the same picture).

**Portrait layout (D2):**
- The six tuning selects form a row **above the nut**, one centred over each string, string 6 → string 1 from left to right. Per-string selects hide the chevron to fit about 48px of width.
- Fret numbers sit in a 30px gutter **left** of the board, written horizontally. Frets 3, 5, 7, 9, 12 and 15 are bold.
- The preset, key, scale, label mode and settings controls stack above. The page scrolls vertically. The board is never wider than the viewport.
- String spacing is (viewport width − gutter − padding − side safe-area insets) ÷ 6, about 50px at 360px wide.

**Horizontal layout (everything else):**
- The tuning selects form a column **left of the nut**, string 1 at the top. Fret numbers sit in a row **below** the board.
- Padding includes `env(safe-area-inset-left/right/bottom)` so the notch and home bar never cover the board.
- **Short landscape (height under 500px), e.g. 844×390 and 640×360.** The controls collapse into one 44px summary bar ("A · Minor pentatonic · Standard ▾") that opens a panel. The vertical budget at 360px is: 44px bar + 6 strings × 44px + 20px fret-number row + 16px padding = 344px. String spacing is `min(44px, available ÷ 6)`, with a 36px minimum. If even 36px doesn't fit, the page scrolls vertically. It never overflows or clips.
- Width at 640×360 is 640 − 52px tuning column − 40px open-string column − 16px padding = 532px over 15 frets, 34px per fret as built (8px side padding). That uses equal spacing and 28px markers (§7).

## 6. The 30 tunings (low → high, string 6 → string 1)

The menu groups these with `<optgroup>`. Option text gives the name and notes. Octaves are kept in the data table for future audio. This build doesn't use them, and matching ignores them (D9). A string set by hand gets an implied octave: the pitch class placed within **−7 to +4 semitones** of that string's standard pitch (E2 A2 D3 G3 B3 E4). That window has exactly one match per pitch class, so there are no ties. Preset strings keep the octave from the table.

**Standard & down-tuned (6)**
1. Standard: E2 A2 D3 G3 B3 E4
2. Eb Standard: Eb2 Ab2 Db3 Gb3 Bb3 Eb4
3. D Standard: D2 G2 C3 F3 A3 D4
4. C# Standard: C#2 F#2 B2 E3 G#3 C#4
5. C Standard: C2 F2 Bb2 Eb3 G3 C4
6. B Standard: B1 E2 A2 D3 F#3 B3

**Drop (6)**
7. Drop D: D2 A2 D3 G3 B3 E4
8. Double Drop D: D2 A2 D3 G3 B3 D4
9. Drop C#: C#2 G#2 C#3 F#3 A#3 D#4
10. Drop C: C2 G2 C3 F3 A3 D4
11. Drop B: B1 F#2 B2 E3 G#3 C#4
12. Drop A: A1 E2 A2 D3 F#3 B3

**Open major (7)**
13. Open E: E2 B2 E3 G#3 B3 E4
14. Open D: D2 A2 D3 F#3 A3 D4
15. Open G: D2 G2 D3 G3 B3 D4
16. Open A: E2 A2 E3 A3 C#4 E4
17. Open C: C2 G2 C3 G3 C4 E4
18. Open F: C2 F2 C3 F3 A3 C4
19. Open B: B1 F#2 B2 F#3 B3 D#4

**Open minor (4)**
20. Open E minor: E2 B2 E3 G3 B3 E4
21. Open D minor: D2 A2 D3 F3 A3 D4
22. Open G minor: D2 G2 D3 G3 Bb3 D4
23. Open A minor: E2 A2 E3 A3 C4 E4

**Modal / suspended (4)**
24. DADGAD (Dsus4): D2 A2 D3 G3 A3 D4
25. DADEAD (Dsus2): D2 A2 D3 E3 A3 D4
26. Open G sus4 (DGDGCD): D2 G2 D3 G3 C4 D4
27. Orkney (CGDGCD): C2 G2 D3 G3 C4 D4

**Other (3)**
28. Open C6 (CACGCE): C2 A2 C3 G3 C4 E4
29. All Fourths: E2 A2 D3 G3 C4 F4
30. New Standard Tuning: C2 G2 D3 A3 E4 G4

A disabled **Custom** option is shown and selected only while the strings match no preset.

## 7. Music logic and visual design

**Key list (17 roots), in the order shown:** C, C#, Db, D, D#, Eb, E, F, F#, Gb, G, G#, Ab, A, A#, Bb, B. Each black key is offered under both names, so C# minor and Db major both spell correctly.

**Scales as interval formulas.** One data table. Pitch and letter both come from the formula. 19 scales:

| Group | Scale | Formula |
|---|---|---|
| Pentatonic & Blues | Major pentatonic | 1 2 3 5 6 |
| | Minor pentatonic | 1 ♭3 4 5 ♭7 |
| | Blues | 1 ♭3 4 ♭5 5 ♭7 |
| | Major blues | 1 2 ♭3 3 5 6 |
| Diatonic modes | Major (Ionian) | 1 2 3 4 5 6 7 |
| | Dorian | 1 2 ♭3 4 5 6 ♭7 |
| | Phrygian | 1 ♭2 ♭3 4 5 ♭6 ♭7 |
| | Lydian | 1 2 3 ♯4 5 6 7 |
| | Mixolydian | 1 2 3 4 5 6 ♭7 |
| | Natural minor (Aeolian) | 1 2 ♭3 4 5 ♭6 ♭7 |
| | Locrian | 1 ♭2 ♭3 4 ♭5 ♭6 ♭7 |
| Minor variants | Harmonic minor | 1 2 ♭3 4 5 ♭6 7 |
| | Melodic minor (ascending) | 1 2 ♭3 4 5 6 7 |
| | Phrygian dominant | 1 ♭2 3 4 5 ♭6 ♭7 |
| | Hungarian minor | 1 2 ♭3 ♯4 5 ♭6 7 |
| | Harmonic major | 1 2 3 4 5 ♭6 7 |
| Symmetric | Whole tone | 1 2 3 ♯4 ♯5 ♭7 |
| | Diminished (W-H) | 1 2 ♭3 4 ♭5 ♯5 6 7 |
| | Diminished (H-W) | 1 ♭2 ♯2 3 ♯4 5 6 ♭7 |

**Spelling rule (Auto):**
1. Each interval's **number** picks the letter: count up from the root's letter (degree *n* gives root letter + *n*−1). Its **semitone value** comes from the major-scale offset (1=0, 2=2, 3=4, 4=5, 5=7, 6=9, 7=11) plus the accidental.
2. The accidental is whatever takes that letter's natural pitch to the target pitch.
3. **Double accidentals are never shown.** If one is needed, show the simplest enharmonic instead (a natural if possible, otherwise a single accidental of the same direction). Example: D# major gives D# E# **G** G# A# B# **D** (F𝄪 → G, C𝄪 → D).
4. Scales with repeated or skipped letters (blues, major blues, whole tone, both diminished scales) follow rule 1 as written. A letter may repeat (A blues: ♭5 = Eb and 5 = E), and the 8-note diminished scales repeat one letter by design.
5. Examples: D harmonic minor gives D E F G A **Bb** **C#**. C diminished (W-H) gives C D Eb F Gb G# A B.

**Override:** ♯ forces every note to its sharp name and ♭ to its flat name (pitch-class spelling, ignoring letters). Auto is the default.

**Label modes:** **Notes** (spelled names), **Intervals** (the formula token, such as 1, ♭3, ♯4), and **Degrees** (the note's position within the scale, 1…n). Root markers are squares in every mode.

**Fretboard (SVG):**
- **Wood:** rosewood in both themes (D13): a dark reddish-brown gradient plus a **static grain pattern**, an SVG `<pattern>` with a handful of fixed curved strokes, defined once. No `feTurbulence` and no redraw on render. Only the page around the board changes with the theme.
- **Nut:** a bone-coloured bar at least 3× the width of a fret wire.
- **Frets:** about 3px nickel wires with a light-to-dark gradient.
- **Strings:** strings 4–6 are wound (a fine diagonal pattern) and strings 1–3 plain. Thickness is fixed by string number: 1.2, 1.5, 2.0 (plain) and 2.5, 3.0, 3.5px (wound). They are drawn behind the markers.
- **Inlays:** pearl dots centred in their fret space (the midpoint between the two wires). Single dots at frets 3, 5, 7, 9 and 15. A double dot at 12, between strings 2–3 and 4–5. Positions come from geometry only.
- **Open-string column:** before the nut, with the background slightly lightened, so open notes read as "open".
- **Spacing:** `pos(n) = 0.5·n/15 + 0.5·(1 − 2^(−n/12)) / (1 − 2^(−15/12))`. This makes fret 15 about 67% the width of fret 1 (true spacing gives 45%). **If the narrowest fret space would be under marker diameter + 6px, the board switches to equal spacing.** In practice, most landscape phones get equal spacing. If even equal spacing can't meet the minimum, the board's container scrolls horizontally (never the page).

**Markers and readability:**
- Marker diameter is `clamp(28px, …, 36px)`: 28px on short landscape phones, 32px in portrait phones, 36px on desktop. Labels are 13–16px bold.
- Each marker has a 1px outline so it stands out against the dark wood. All text, including marker labels, meets WCAG AA (4.5:1) in both themes.
- Body text and every `<select>` are at least 16px on phones (no iOS zoom on focus). Every control is at least 44×44px. Note markers are not interactive in this build.
- Spacing uses `clamp()`/`min()` so layouts don't jump between breakpoints.

**Theme:** colours are CSS variables on `:root`, and `[data-theme="dark"]` overrides them. The 3-state segmented toggle (System / Light / Dark) persists. System mode follows the OS live. Colour transitions are 150ms and are switched off under `prefers-reduced-motion`.

**Chrome:** a compact header with "Neckmap", the theme toggle and a settings button (spelling override). A system font stack, no web fonts.

## 8. Fret count: 15

- 12 frets cut off pentatonic boxes that start at frets 10–12.
- 15 frets show the octave repeat plus 3 more, enough to finish any 5-position system that starts at fret 12 or below.
- 22 or 24 frets would be about 30px each on landscape phones, and the portrait board would be very long.
- Backlog: a fret-range setting.

## 9. Differentiators

**In this build:**
1. An upright portrait board that works with any tuning (the core differentiator).
2. Label modes: Notes / Intervals / Degrees. (S)
3. Expanded, correctly spelled scale library (19 scales). (S)

**Backlog (ranked):**

| Rank | Feature | Effort |
|---|---|---|
| 1 | Tap to hear: Web Audio pluck at the correct octave, using the §6 octaves | M |
| 2 | Root drone (long-press the root) | S, after #1 |
| 3 | Share link: URL hash encodes key, scale, tuning and options | S |
| 4 | Left-handed mode (mirrored board) | S |
| 5 | Rotate-labels toggle for users with rotation lock on who hold the phone sideways | S |
| 6 | Position filter (CAGED or 3-notes-per-string boxes) | M |
| 7 | Chord-tone overlay (for example, V7 tones inside the scale) | M |
| 8 | Reverse scale finder (tap notes, list the scales that fit) | M |
| 9 | Saved custom tunings | S |
| 10 | Quiz / ear-training mode | M |
| 11 | Fret-range setting (12 / 15 / 24) | S |
| 12 | Other instruments (7-string, bass, ukulele) | M |
| 13 | Export the board as PNG/SVG | S |

## 10. Acceptance criteria

Unless a test says otherwise, it starts from the D15 defaults (Standard, A, Minor pentatonic, Notes, Auto, System) with `localStorage` cleared. "String n fret f" uses the terms in §4.

**Structure and quality**
1. Offline structure check: the source contains `<!DOCTYPE` exactly once. `document.querySelectorAll('html').length`, `'head'` and `'body'` are each 1. The viewport meta includes `viewport-fit=cover`. `<title>` is "Neckmap".
2. No console errors or warnings on load or during any interaction in this checklist (Playwright, Chromium and WebKit).
3. Loads and works from `file://` with the network turned off.
4. The script has one mutable `app` object. Data tables are top-level `const`s. All rendering goes through one `render()`.

**Layout and orientation**
5. At 360×640, 390×844, 844×390, 640×360, 768×1024 and 1440×900: `document.documentElement.scrollWidth <= innerWidth`, and all 16 fret positions (0–15) of all 6 strings are on screen or inside the board's own scroll container.
6. At 360×640 and 390×844: the nut is at the top, string 6 is leftmost, and the tuning selects sit above the nut in string 6 → string 1 order.
7. At 844×390, 640×360, 768×1024 and 1440×900: the nut is on the left, string 1 is at the top, and the fret numbers sit below the board.
8. At every size, no text element has a rotation in its computed transform chain.
9. At 844×390 and 640×360 with the controls collapsed: the summary bar plus the whole board are visible with no vertical scroll. At 844×390 only, nothing is hidden under a simulated 47px side safe-area inset (640×360 phones have no notch; applying the inset there would force the narrow-fret horizontal-scroll fallback).

**Readability and accessibility**
10. Every select, button and toggle is at least 44×44 CSS px. Every `<select>` has a computed font-size of at least 16px.
11. Contrast is at least 4.5:1 in Light and Dark for marker labels (root and non-root), fret numbers, and control text (axe-core or script).
12. In every label mode, the root marker is a rounded square and the other markers are circles.
13. axe-core reports no serious or critical violations. Every control has a `<label>` or `aria-label`.
14. Under `prefers-reduced-motion: reduce`, no transitions or animations run.

**Tunings**
15. Choose Drop D: the string selects read D A D G B E (string 6 → 1). String 6 fret 5 shows G.
16. Choose Open G, key G, scale Major: every string shows a marker at fret 0.
17. Choose DADGAD, then set string 1 to E: the preset reads "Custom". Set it back to D: the preset reads "DADGAD".
18. Start on Standard and set string 6 to D: the preset reads "Drop D".
19. Choose Eb Standard: the selects read Eb Ab C# F# Bb Eb (D10). The preset option text reads "Eb Standard — Eb Ab Db Gb Bb Eb". With the default scale, string 6 fret 1 shows E.
20. A console unit check confirms all 30 presets' pitch classes match §6, and that groups and counts are 6/6/7/4/4/3.

**Spelling and labels**
21. Standard, A, Minor pentatonic: string 6 shows exactly G(3), A(5), C(8), D(10), E(0, 12), G(15). A is a square at string 6 fret 5.
22. Standard, D, Harmonic minor: the board contains Bb and C# and contains no A# or Db. String 5 fret 1 = Bb, string 5 fret 4 = C#.
23. Standard, A, Blues: string 5 fret 6 = Eb. No D# appears.
24. Standard, F, Major: Bb appears and no A# does. With the ♯ override: A# appears and no Bb does.
25. Standard, E, Major: F#, G#, C# and D# appear. No flats appear.
26. Double-accidental fallback. Standard, D#, Major: the board shows D# E# G G# A# B# D. No 𝄪 or 𝄫 appears anywhere.
27. Standard, C, Diminished (W-H): the board shows exactly C D Eb F Gb G# A B.
28. Formula check: for root C, all 19 scales in §7 produce the pitch classes that their formulas imply (console unit check).
29. Standard, A, Minor pentatonic, Intervals mode: string 6 fret 5 = "1", fret 8 = "♭3", fret 3 = "♭7". Degrees mode: fret 8 = "2" and fret 3 = "5".

**Visual**
30. A double-dot inlay at fret 12, and single dots at frets 3, 5, 7, 9 and 15, each centred in its fret space.
31. Strings 4–6 are visibly thicker and patterned. Thickness decreases from string 6 to string 1.
32. At 1440×900, fret spaces get visibly narrower toward fret 15. At every viewport, no fret space is narrower than marker diameter + 6px.
33. The fingerboard is rosewood in both themes. The grain is a static pattern (no `feTurbulence` in the DOM).

**Theme and persistence**
34. With no saved choice, the theme follows emulated `prefers-color-scheme`. The toggle overrides it and survives a reload.
35. After a reload, the key, scale, tuning (preset or per-string custom), label mode, spelling override and theme are restored.
36. With `localStorage` throwing on access: the app loads with the D15 defaults and logs no console errors.

**Process**
37. Before-and-after Playwright screenshots: desktop, phone portrait and phone landscape, each in Light and Dark (`CLAUDE.md`).

## 11. Open Questions

None blocking. The user has answered Q1–Q9 (recorded as D1–D3, D6–D9, D13, D15 and D16). Decisions marked **(proposed)** stand unless the user objects when approving.

## 12. Build notes (v2, after review)

Built by a single builder, then checked by the `reviewer` subagent. Its findings were fixed as listed below. All 34 automatable acceptance criteria pass in a Playwright script (Chromium), and axe-core reports no violations at 1440×900, 390×844 and 844×390 in both themes. **WebKit was not tested**: only Chromium is installed in the build environment.

**Deviations from the text above (decided while building):**
- **D-B1. Spelling override location.** The Auto / ♯ / ♭ control sits in the controls card (in the short-landscape panel on landscape phones), not behind a separate header settings button. One fewer tap, and the header stays a single row on phones.
- **D-B2. Short-landscape marker size.** Markers are up to 32px on short landscape phones when the frets allow it (844×390 gives 32px). The 28px floor applies on narrower screens such as 640×360. The reason is readability: 28px looked small with 42px frets.
- **D-B3. Short landscape uses 8px side padding** (or the safe-area inset, if larger) so 640×360 fits 15 frets at 34px without horizontal scroll.
- **D-B4. Scale strip.** Below the board on tall layouts, a legend lists the scale's notes with their intervals. It is hidden on short landscape.
- **D-B5. Keyboard order of the string selects.** It follows the visual order: string 6 to 1 in portrait, string 1 to 6 in landscape.
- **D-B6. The settings panel is a modal dialog on short landscape** (`role="dialog"`, `aria-modal`, the rest of the page is made `inert`, and Escape, the scrim and ✕ all close it). Focus returns to the summary button.
- **D-B7. Theme before first paint.** A tiny `<head>` script sets `data-theme` from storage or `prefers-color-scheme`, so dark-mode users see no light flash.
- **D-B8. Implied octave for hand-set strings (§6) is deferred** to the audio backlog item. State stores pitch classes only, and presets keep their octaves in the data table.
- **D-B9. `ResizeObserver` on the board container** re-lays out the board when scrollbars appear or disappear.
- **D-B10. A `selfTest()` runs at load** and `console.assert`s the tuning table (AC20) and every scale formula (AC28). It logs only on failure.

**Still open / backlog:** WebKit (Safari) testing on a real iPhone, including safe-area insets on a notched phone; everything in §9's backlog; the reviewer's alternative (split the SVG into a static layer and a marker layer that is patched in place) is worth doing when tap-to-hear lands.
