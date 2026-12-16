# SPEC: Neckmap (guitar scale visualizer, v4)

Status: **v4 built and reviewed; build notes in §14.** v4 adds a fold-in-place portrait settings card and a portrait board that fits the screen (D31–D37). v3 was approved and built (build notes in §12–13). v2 was approved and built before it. v3 adds the "Aurora" palette, a cool slate theme, marker animation, a sticky glass header, and glossy markers with a root glow (D21–D24, D28, D29). Dropdowns stay native everywhere (D11).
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
- Bottom-sheet pickers, share links, left-handed mode, tap-to-highlight, key stepper arrows, colour-by-interval and an ebony fingerboard (all backlog, §9).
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
| D11 | Use native `<select>` elements restyled with `appearance:none`, 44px minimum height, 16px text, and `<optgroup>` for the presets. | Native pickers work best on touch and are accessible for free. Reconfirmed by the user in v3: native dropdowns stay everywhere, including the per-string pegs. |
| D12 | **(proposed)** Compressed realistic fret spacing (§7). Equal spacing takes over when frets get too narrow. | It looks like a real neck without hurting readability. |
| D13 | Rosewood fingerboard in both themes, with pearl inlays. | The user's answer to Q7. |
| D14 | Three theme modes: System (the default), Light and Dark. The choice persists. Themes swap CSS variables only. | Requirement 4 and `CLAUDE.md`. |
| D15 | First visit: Standard tuning, key A, minor pentatonic, Notes labels, Auto spelling, System theme. | The user's answer to Q8. |
| D16 | The app is named **Neckmap**. The name appears in `<title>`, the header and the storage key. **No trademark or domain check has been done.** | The user's answer to Q9. |
| D17 | Save choices in `localStorage` under `neckmap.v1` (one JSON object) inside a try/catch. If storage fails, use the defaults silently. | `CLAUDE.md` persistence rule. |
| D18 | **(proposed)** One mutable state object, `app`. Constant data tables (`NOTES`, `SCALES`, `TUNINGS`) are module-level `const`s. This is allowed under `CLAUDE.md`'s "one state object" rule, because they are data, not state. | Clarifies the rule for the builder. |
| D19 | The root is a rounded square. Other notes are circles. | Colour-blind-safe shape difference (`CLAUDE.md`). |
| D20 | Fix the document: one `<!DOCTYPE html>`, one `<html lang="en">`/`<head>`/`<body>`, charset, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<meta name="color-scheme" content="light dark">`, and a `<label>` for every control. | The current structure is invalid. `viewport-fit` is needed for notched phones. |
| D21 | **"Aurora" marker palette.** Scale notes: mint `#6ee7b7` with text `#052e1f` (9.72:1). Root: violet `#7c3aed` with white text (5.70:1), and a 2px `#ede9fe` ring. These replace the old yellow and red everywhere: board markers, scale-strip chips, logo and theme accent. | The user's choice in v3. |
| D22 | **Accent colour.** Light: `#6d28d9` with white text (7.10:1). Dark: `#c4b5fd` with `#2e1065` text (8.25:1). | The user's choice in v3. |
| D23 | **Cool slate chrome.** Near-white cool greys in light, deep slate-navy in dark, with the exact tokens in §7. The rosewood board stays in both themes (D13). Ebony goes to the backlog. | The user's choice in v3. They did not pick ebony. |
| D24 | **Two SVG layers.** A static board layer, rebuilt only when the geometry changes, and a marker layer of 96 fixed slots (6 strings × 16 frets), keyed by string and fret and updated in place. Markers fade and scale in and out in 180ms. No animation under `prefers-reduced-motion`. | Lets markers animate. A key, scale, tuning, label or spelling change no longer rebuilds the whole SVG (the reviewer's proposal, §12). A rebuild clears the slots' last-drawn cache, so every slot is redrawn (§7). |
| D28 | **Sticky glass header** in the portrait and wide layouts: `position: sticky; top: 0`, a translucent surface with `backdrop-filter: blur(14px) saturate(140%)`, and a solid `--surface` fallback when `backdrop-filter` isn't supported. Short landscape keeps its 44px bar, styled the same, but **not** sticky: that layout fits on one screen. | The user's choice in v3. The controls and theme stay in reach while scrolling a long portrait board. |
| D29 | **Glossy markers and a root glow** (§7). The text keeps AA contrast, and the root stays visibly a rounded square. | The user's choice in v3. |
| D31 | **Portrait settings fold in place.** In the portrait layout, the controls card folds up to zero height under a Settings toggle. Opening it pushes the board down; it is not an overlay, so there is no scrim and nothing becomes inert. Short landscape keeps its summary-bar panel (D-B6), and the wide layout is unchanged. **Supersedes** §5's "controls stack above" for portrait. | The user's v4 choice ("fold in place"). It keeps the board one tap away without covering it. |
| D32 | **The toggle lives in the sticky header** in portrait, as a single row: logo, "Neckmap", then the toggle filling the rest. To make room, **the theme toggle moves into the folded card in portrait** (it stays in the header on wide layouts). **Supersedes** D28/§7 "Chrome" for the portrait header contents. | The toggle stays reachable however far the page is scrolled. A single header row keeps the vertical overhead at about 60px, which the fit math (D34) depends on. A separate card-header row would cost about 56px more and scroll away. The theme changes rarely, so it can sit one tap deeper. |
| D33 | **Collapsed by default on the first portrait visit, and the choice is remembered** in a new persisted field, `controlsOpen` (boolean, default `false`). It is read only in the portrait layout. `sanitize()` accepts only `true`/`false`; anything else becomes `false` (D17). | The user's v4 choice. |
| D34 | **Portrait shrink-to-fit.** With the controls collapsed, the whole board (peg row, open strings, nut, frets 1–15 and the end pad) fits within the visible height. Markers shrink as needed down to **24px**, marker text stays **≥ 12px bold**, and in portrait fit mode only the fret space minimum is relaxed from m + 6 to **m + 4px**. If even 24px won't fit, the minimum sizes are used and the page scrolls. The formula is in §7. **Supersedes** the 28px portrait floor and the m + 6 rule (AC32) in portrait. | The user's v4 choice ("shrink to fit"). |
| D35 | **Spacing: equal only when needed.** Decision order: (1) find the largest marker size that fits with **equal** spacing; (2) use the **blend** only if it also fits at that same marker size; (3) otherwise use equal spacing. A larger marker with equal spacing always beats the blend with a smaller marker. | The user's v4 choice. Readability comes before realism. |
| D36 | **Portrait geometry ignores whether the controls are open.** It is always computed as if they were collapsed, so opening or closing the card never rebuilds the board (D24). It only moves the board. | Avoids a rebuild and a jump on every toggle. With the controls expanded, the board may scroll, which the user accepted. |
| D37 | **Visible height and re-fit: stay steady (user's v4 answer, after the critic's review).**<ul><li>`Hv = min(innerHeight, visualViewport.height)`.</li><li>The portrait fit height is **latched**: it is recomputed on a width or orientation change, or when the visible height **shrinks** below the latched value. It never grows mid-session, so Safari's bars collapsing while scrolling never resizes the board.</li><li>Height changes are ignored while `visualViewport.scale ≠ 1` (pinch-zoom) or while a `<select>` has focus (native picker or keyboard).</li><li>Re-fits are debounced by 350ms, longer than Safari's bar animation, and rebuild only when the geometry key changes (D24).</li></ul> | The user chose "stay steady": notes must never move under the finger while scrolling. This also removes the critic's three iOS risks: the zoom feedback, a picker closing on rebuild, and a double rebuild while the bars animate. |

## 5. Requirement 1: orientation

**User's words:** "The fretboard always stays in landscape/horizontal view regardless of screen orientation BUT the letters and numbers flip so they can be read without reading them sideways."

**Interpretation (A), the literal reading.** The board stays landscape *relative to the device*. Hold the phone in portrait, and the board's long axis runs along the screen's height (nut at the top, frets going down). The letters and numbers "flip" so they read upright in portrait. In landscape, the board lays out horizontally. The user never tilts their head.

Rejected alternatives: (B) a horizontal board that scrolls sideways in portrait (about 5 frets visible at 360px); (C) a "please rotate" overlay (fails with rotation lock on); (D) CSS-rotating the board and counter-rotating the labels (breaks selects and hit-testing; D5 gives the same picture).

**Portrait layout (D2):**
- The six tuning selects form a row **above the nut**, one centred over each string, string 6 → string 1 from left to right. Per-string selects hide the chevron to fit about 48px of width.
- Fret numbers sit in a 30px gutter **left** of the board, written horizontally. Frets 3, 5, 7, 9, 12 and 15 are bold.
- **v4 (D31–D36):** the controls card sits between the header and the board and **folds in place** under the header's Settings toggle. It is collapsed by default. While it is collapsed, the board fits the visible height (shrink-to-fit, §7). Expanded, the page may scroll. The board is never wider than the viewport.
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

**Colour tokens (v3, D21–D23).** All colours are CSS custom properties. Ratios are WCAG contrast ratios, computed from the hex values.

| Token | Light | Dark | Contrast checks |
|---|---|---|---|
| `--bg` | `#f1f5f9` | `#0b1220` | text on it: 16.30 / 15.19 |
| `--bg-glow` | `#f8fafc` | `#111a2e` | decorative page gradient |
| `--surface` (cards, settings panel) | `#ffffff` | `#131c2e` | text 17.85 / 13.81; muted 7.58 / 6.64 |
| `--surface-2` (fields, rows) | `#e9eef5` | `#1b2538` | text 15.31 / 12.45; muted 6.50 / 5.99 |
| `--text` | `#0f172a` | `#e2e8f0` | see above |
| `--muted` | `#475569` | `#94a3b8` | on bg: 6.92 / 7.30 |
| `--border` (decorative dividers only) | `#cbd5e1` | `#2c3a52` | non-essential |
| `--control-border` | `#64748b` | `#7c8aa3` | on surface 4.76 / 4.88; on surface-2 4.08 / 4.40 (needs 3:1) |
| `--accent` / `--on-accent` | `#6d28d9` / `#ffffff` | `#c4b5fd` / `#2e1065` | 7.10 / 8.25; accent as text: 6.49 on bg (L), 9.22 on surface (D) |
| `--focus` (2px ring) | `#6d28d9` | `#c4b5fd` | 7.10 on surface / 9.22 on surface |
| `--peg-bg` / `--peg-text` | `#1e293b` / `#f1f5f9` | `#2a3650` / `#e2e8f0` | 13.35 / 9.78 |
| `--fretnum` / `--fretnum-strong` | `#475569` / `#0f172a` | `#94a3b8` / `#e2e8f0` | on surface 7.58 / 6.64 at minimum |
| `--header-glass` | `rgba(255,255,255,.80)` | `rgba(19,28,46,.80)` | worst case at 80% over any content: 11.8 (L, over rosewood) / 7.32 (D, over white) |
| `--scrim` | `rgba(15,23,42,.45)` | `rgba(2,6,23,.60)` | — |
| `--note-bg` / `--note-text` | `#6ee7b7` / `#052e1f` | same | 9.72 |
| `--root-bg` / `--root-text` | `#7c3aed` / `#ffffff` | same | 5.70 |
| `--root-ring` | `#ede9fe` | same | 13.49 against the rosewood (violet alone is 2.31, so the ring does the separating) |
| `--root-glow` | `#a78bfa` | same | decorative |
| `--chip-edge` (light only) | `#047857` | — | 5.48 on white. Mint alone is 1.52 on white, so light-mode note chips get a 1px edge |

The marker tokens are the same in both themes because the board is rosewood in both. The `--header-glass` alpha must never drop below .80.

**Markers:**
- Marker diameter is `clamp(28px, …, 36px)` (D-B2 applies). Labels are 13–16px bold. **Portrait fit mode (D34):** markers can go down to 24px, with labels at least 12px bold.
- Non-root markers are mint circles with a 1px `rgba(5,46,31,.35)` edge. Roots are violet rounded squares (`rx` = 22% of the size) with a 2px `--root-ring` stroke.
- **Gloss (D29):** gradients are defined once in the board layer's `<defs>` and shared by every marker.
  - Circles: a white highlight ellipse in the top 45% of the circle, at up to 40% opacity, plus a bottom shade of up to 12% black. Worst cases for the text are 11.43 and 7.46. A lighter mint only raises the contrast with dark text.
  - Roots: the highlight is confined to the top 30% of the square, at up to 25% white. **Over the text's bounding box the white overlay is at most 8%** (4.97:1, where 10% would give 4.77 and 15% would fail at 4.34). The bottom shade is up to 20% black (7.88).
- **Root glow (D29):** one static SVG filter (`feGaussianBlur`, `stdDeviation` ≤ 2, of the shape's alpha, flooded `--root-glow` at 60%, merged under the graphic), applied only to root squares.
  - The glow reaches at most 4px beyond the ring. That is less than the 6px minimum gap between markers, so it never touches a neighbour's text.
  - The ring is painted above the glow and stays crisp, so the corners still read as square. There is no glow on circles and no pulsing.
- Body text and every `<select>` are at least 16px on phones. Every control is at least 44×44px. Note markers are not interactive in this build.

**Board layers and animation (D24):**
- The `<svg>` holds `<defs>`, then `<g id="layer-board">` (wood, grain, inlays, nut, frets, strings, fret numbers), then `<g id="layer-markers">`.
- **Geometry key:** `layout | width | height | S | F | m | spacing kind`. `render()` → `ensureBoard(g)` rebuilds the whole SVG (board plus empty slots) **only when the key changes** (rotation, resize, or the ResizeObserver). Then `updateMarkers(notes)` runs. This is still the single `render()` path.
- **Marker slots:** 96 `<g class="slot" data-string="1–6" data-fret="0–15" transform="translate(x y)" aria-hidden="true">`. Each contains `<g class="mk">` holding the circle, the root square, their gloss overlays and the `<text>`.
  - `updateMarkers` sets `.on` / `.root`, the text and the font size, and touches only slots whose values changed.
  - `updateMarkers` compares against a per-slot cache of what was last drawn. **`ensureBoard` clears that cache whenever it rebuilds**, so after a geometry change every slot is redrawn from state, never skipped as "unchanged".
  - The board's ResizeObserver calls `render()` only when the board wrap's **width** changes (as v2 does). Height changes, such as the scale strip growing on a scale change, never trigger a rebuild.
  - A marker "shows" (in every AC) when its slot has `.on`.
- **Motion:** `.mk` animates `opacity` 0→1 and `transform: scale(.6)`→`scale(1)` (`transform-box: fill-box; transform-origin: center`) in **180ms**, easing out. Off slots end at opacity 0 and then `visibility: hidden`.
  - Root ↔ non-root changes crossfade the two shapes. A label change on a marker that stays visible swaps instantly.
  - A geometry rebuild shows markers in their final state, with no animation.
  - Theme changes only swap CSS variables. No layer is rebuilt.
  - Under `prefers-reduced-motion: reduce`, every one of these transitions is `0s`.

**Sticky glass header (D28):**
- Portrait and wide layouts: `position: sticky; top: 0; z-index: 5`, `padding-top: max(8px, env(safe-area-inset-top))`, a `--header-glass` background, `backdrop-filter: blur(14px) saturate(140%)` (plus `-webkit-`), and a hairline `--border` bottom edge.
- `@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px)))` → a solid `--surface` background.
- A ResizeObserver writes the header height to `--header-h`, and `html { scroll-padding-top: calc(var(--header-h) + 8px) }`, so focused or scrolled-to elements never sit under it.
- Short landscape keeps its existing 44px summary bar (the §5 budget is unchanged) with the same glass styling. **It is not sticky** (`position: static`): that layout fits on one screen, so there is nothing to scroll past.
- **Z-order:** header 5 (enough to sit above the board while sticky), panel scrim 10, settings panel 20. When the short-landscape panel is open, the header sits **below** the scrim and stays inert (D-B6).

**Theme:** `:root` holds the light tokens and `[data-theme="dark"]` overrides them. The 3-state segmented toggle (System / Light / Dark) persists, and System mode follows the OS live. Colour transitions are 150ms and are switched off under `prefers-reduced-motion`. The pre-paint theme script (D-B7) is unchanged.

**Portrait fold and fit (v4, D31–D37):**
- **Header row (portrait):** `[logo] Neckmap [Settings toggle →]`. The toggle is `<button type="button" id="settingsToggle" aria-expanded="false|true" aria-controls="controls">`, at least 44px tall, and fills the rest of the row (about 195px at 360 wide).
  - Its content is two lines plus a chevron. Line 1 is "Key · Scale" (16px, bold). Line 2 is the tuning name (14px).
  - Both lines use `--text`, not `--muted`. Muted text over the dark glass drops to 3.52:1 when white content scrolls behind it.
  - Each line truncates with an ellipsis. The full summary is in the accessible name ("Settings: A, Minor pentatonic, Standard tuning") and in `title`.
  - The chevron rotates 180° when the card is expanded (200ms, instant under reduced motion).
  - The toggle shows the summary whether the card is open or closed, so the row height never changes.
  - The toggle is `display: none` on the short and wide layouts.
- **The fold:** the card is wrapped in `.controls-fold { display: grid; grid-template-rows: 0fr; transition: grid-template-rows 200ms ease }`. Its inner element has `overflow: hidden; min-height: 0`, and `[aria-expanded="true"]` sets `1fr`.
  - While collapsed, the card is `inert`, and `visibility: hidden` takes effect after the transition, so its controls are out of the tab order and hidden from assistive tech.
  - Under `prefers-reduced-motion: reduce` the transition is `0s`.
  - Engines that can't animate `grid-template-rows` just snap open or closed.
- **Toggle behaviour:**
  - Opening the card while it is above the viewport (after scrolling down) scrolls it into view under the header, smoothly, or instantly under reduced motion. `scroll-padding-top` from D28 does the offset.
  - Collapsing while focus is inside the card moves focus to the toggle.
  - Every toggle saves `controlsOpen` (D33).
- **Theme toggle in portrait:** a "Theme" field, last in the card, with the same 3-state segmented control.
- **Fit formula (portrait):**
  - `Hv` comes from D37. `Hh` is the header's `offsetHeight` (about 61px including its border). 6px header margin, 4px board-card padding at the top and bottom, and a 4px safety margin.
  - `avail = Hv − Hh − 6 − 8 − 4 − 66`, where 66 = peg row 46 + open-column extra 8 + nut 8 + end pad 4.
  - Board length along the neck: `46 + (m + 8) + 8 + F + 4`, with `F` = the 15-fret length.
  - `mMax = min(32, S − 10)`.
  - `mEq = min(mMax, floor((avail − 60) / 16))`, from `m + 15·(m + 4) ≤ avail`.
  - **If `mEq ≥ 24`:** `m = mEq` and `F = min(avail − m, round((m + 10) / blendMin))`. The cap is v3's portrait length, so tall phones don't stretch. Use the **blend** if `F · blendMin ≥ m + 4`, otherwise **equal** (D35).
  - **Else (fallback):** `m = 24`, equal spacing, `F = 15 · 28 = 420`, and the page scrolls.
  - Marker text: `font = max(12, min(16, round(m · 0.44)))`. Labels of 3 or more characters use `max(12, font − 2)`.
  - Fit mode overhead: peg row 46px (pegs 44px), open column `m + 8`, nut 8, end pad 4, board card padding `4px 8px`, header margin-bottom 6px.
- **Feasibility (equal spacing, Hh ≈ 61):**

  | Visible area | avail | m | Fret space | Spacing | Result |
  |---|---|---|---|---|---|
  | 390×664 (Safari, bars expanded) | 519 | 28 | ≈ 32px | equal | fits |
  | 390×750 (bars minimised) | 605 | 32 | ≈ 38px | equal | fits |
  | 430×740 | 595 | 32 | ≈ 37px | equal | fits |
  | 375×548 (iPhone SE, bars expanded) | 403 | 21 → **24** | 28px | equal | **page scrolls** |

  **Root glow in fit mode (critic, v4):** when the gap between neighbouring markers is under 6px, the glow uses `stdDeviation` 1 and a filter region of 2px per side, so it never reaches a neighbour. AC41's 4px ceiling still holds.

  The blend fits at m = 32 only when `avail ≥ 32 + 36 / blendMin ≈ 688`, i.e. about 833px of visible height or more (no current phone with Safari bars showing).
- **Below the board:** the scale strip (D-B4) and the footer stay below the board and may sit below the fold. The header summary covers key, scale and tuning while they are out of view.

**Chrome:** on wide layouts, the sticky header holds the logo (rosewood tile with a mint dot and a violet square, D21), "Neckmap" and the theme toggle. In portrait it holds the logo, "Neckmap" and the Settings toggle, and the theme toggle moves into the card (D32). The spelling control stays in the controls card (D-B1). A system font stack, no web fonts.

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
4. v3 polish: the Aurora palette, slate chrome, animated markers, a sticky glass header, and glossy markers. (M)

**Backlog (ranked):**

| Rank | Feature | Effort |
|---|---|---|
| 1 | Tap to hear: Web Audio pluck at the correct octave, using the §6 octaves | M |
| 2 | **Tap a note to highlight:** every instance of that pitch class gets emphasis; tap again to clear. Cheap once D24's slots exist | S |
| 3 | Root drone (long-press the root) | S, after #1 |
| 4 | Share link: URL hash encodes key, scale, tuning and options | S |
| 5 | **Key stepper arrows:** ◀ ▶ beside Key, stepping by semitone and following the spelling rules | S |
| 6 | Left-handed mode (mirrored board) | S |
| 7 | **Colour-by-interval:** each interval gets its own colour from a colour-blind-safe set. The root keeps its square shape (D19) | S |
| 8 | Rotate-labels toggle for users with rotation lock on who hold the phone sideways | S |
| 9 | Position filter (CAGED or 3-notes-per-string boxes) | M |
| 10 | Chord-tone overlay (for example, V7 tones inside the scale) | M |
| 11 | Reverse scale finder (tap notes, list the scales that fit) | M |
| 12 | Saved custom tunings | S |
| 13 | Quiz / ear-training mode | M |
| 14 | Fret-range setting (12 / 15 / 24) | S |
| 15 | **Ebony fingerboard** (a wood option, or for the dark theme). Marker contrast must be re-checked against it | S |
| 16 | Other instruments (7-string, bass, ukulele) | M |
| 17 | Export the board as PNG/SVG | S |
| 18 | **Bottom-sheet pickers on phones** for Tuning, Key and Scale. Specified in the v3 draft, then dropped when the user kept native dropdowns. **Needs a CLAUDE.md rule change** (it currently requires real `<select>`s) | M |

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
11. Contrast is at least 4.5:1 in Light and Dark for every text pair in the §7 token table: marker labels (mint `#6ee7b7`/`#052e1f` and violet `#7c3aed`/white), fret numbers, control text, and accent buttons (axe-core plus a script over the computed colours). Control borders and the focus ring are at least 3:1 against their background. No `#f4b942`, `#b3261e` or other v2 cream or brown token remains in the CSS or in the logo.
12. In every label mode, the root marker is a rounded square with a 2px `#ede9fe` ring, and the other markers are circles.
13. axe-core reports no serious or critical violations. Every control has a `<label>` or `aria-label`.
14. Under `prefers-reduced-motion: reduce`, no transitions or animations run. The marker and theme transitions all compute to `0s`, and the final state is applied in the same frame as the change.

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
32. At 1440×900, fret spaces get visibly narrower toward fret 15. At every viewport, no fret space is narrower than marker diameter + 6px. **v4:** in portrait fit mode the minimum is m + 4px (D34), checked by AC70–71.
33. The fingerboard is rosewood in both themes. The grain is a static pattern (no `feTurbulence` in the DOM).

**Theme and persistence**
34. With no saved choice, the theme follows emulated `prefers-color-scheme`. The toggle overrides it and survives a reload.
35. After a reload, the key, scale, tuning (preset or per-string custom), label mode, spelling override and theme are restored. **v4:** the portrait `controlsOpen` setting is restored too (AC65).
36. With `localStorage` throwing on access: the app loads with the D15 defaults and logs no console errors.

**Process**
37. Before-and-after Playwright screenshots: desktop, phone portrait and phone landscape, each in Light and Dark (`CLAUDE.md`).

**Palette, gloss and glow (v3)**

38. In both themes: non-root marker shapes compute to fill `#6ee7b7` with text `#052e1f`. Root squares compute to `#7c3aed` with `#ffffff` text and a 2px `#ede9fe` stroke. Scale-strip chips and the logo use the same colours.
39. The computed `:root` token values in Light and Dark equal the §7 token table exactly, and a script recomputes every listed ratio at or above its listed value. `--header-glass` alpha ≥ .80.
40. **Gloss contrast, computed.** A script reads the gloss and shade gradients' stops from the DOM (offset, colour, opacity). It composites each stop that overlaps the text band (the middle 50% of the marker's height) over the marker fill, and computes the contrast with the marker's text colour. The worst case is at least 4.5:1 for both mint and violet. This implies a root white alpha of at most .08 over the text band (§7).
41. **Glow, objective.**
    - Only root squares carry the glow filter.
    - Each root's shape and its ring are `<rect>` elements (not circles) with `rx` ≤ 25% of their width.
    - The glow filter's `feGaussianBlur` has `stdDeviation` ≤ 2, and its filter region extends no more than 4px beyond the shape on each side (from `x`/`y`/`width`/`height` in user-space units).
    - The ring is painted after the glow.
    - No CSS animation or transition targets the glow.

**Layers and animation (v3)**

42. The `<svg>` contains exactly one `#layer-board` and one `#layer-markers`. `#layer-markers` contains exactly 96 `.slot` elements with unique (`data-string` 1–6, `data-fret` 0–15) pairs.
43. **No full rebuild.** Standard, A, Minor pentatonic at 390×844 and 1440×900. Hold references to the `<svg>`, `#layer-board` and all 96 slots, and attach a MutationObserver (subtree) to `#layer-board`. Then change, one at a time: key A → C, scale → Dorian, preset → Drop D, peg string 1 → D, labels → Intervals, spelling → ♭, theme → Dark. After each change, every reference is identical (`===`) and the observer has recorded zero mutations. This holds even when the scale strip changes height, because the ResizeObserver reacts only to width (§7).
44. **Geometry rebuild.** Standard, A, Minor pentatonic. Resize 390×844 → 844×390. `#layer-board` is replaced. The new `.slot.on` count equals the pre-resize count (every marker is drawn, none skipped by the cache), and string 6 fret 5 shows A as a root square. No transition is running.
45. **Motion on.** Standard, Minor pentatonic, key A → C. `.mk` has a computed `transition-duration` of 180ms (±20) for `opacity` and `transform`. A slot turning on ends at opacity 1 and scale 1. A slot turning off ends at opacity 0 with `visibility: hidden`.
46. **Motion off.** The same change under `prefers-reduced-motion: reduce`: the computed durations are `0s`, and the final opacities are read correctly synchronously after the change.

**Sticky header (v3)**

47. At 390×844 (with the card **expanded**, so the page scrolls) and 1440×900, after scrolling to the bottom of the page, the header is `position: sticky` and its bounding rect top is 0. It is fully visible.
48. In the same state (portrait card expanded), Tab through every focusable control. Each focused element's rect top is ≥ the header's rect bottom. `scroll-padding-top` ≥ the header's height.
49. The stylesheet contains the `@supports not (backdrop-filter …)` fallback that sets the header background to `--surface`. Where it is supported, the computed `backdrop-filter` includes `blur(`.
50. At 844×390 and 640×360, the bar is exactly 44px tall (excluding the safe-area inset), and AC9 still passes.

**Retired:** AC51–63 (bottom-sheet pickers) were dropped in v3 when the user kept native dropdowns. The numbers are not reused.

**Portrait fold and fit (v4)**

Unless a test says otherwise, it runs in the portrait layout with `localStorage` cleared and the D15 defaults. "m" is the root marker's rendered width.

64. **Toggle semantics.**
    - At 360×640 and 390×844, the header contains `button#settingsToggle` with `aria-controls="controls"`, and `aria-expanded` matches the card's state. It is at least 44×44px.
    - Focusing it and pressing Enter, then Space, each flip the state. The chevron's computed rotation is 180° when expanded and 0° when collapsed.
    - At 844×390 and 1440×900 the toggle is not displayed, and the short-landscape summary bar (AC50) is unchanged.
65. **Default and persistence.**
    - On a first visit, the card is collapsed (`aria-expanded="false"`, height 0, `inert`).
    - Expand it, then reload: it is expanded. Collapse it, then reload: it is collapsed.
    - A saved `controlsOpen: "yes"` loads as collapsed.
    - At 1440×900 the controls are visible whatever `controlsOpen` says.
66. **Summary.** Collapsed, defaults: the toggle reads "A · Minor pentatonic" and "Standard", and its accessible name contains all three values. After choosing Drop D and collapsing, it reads "Drop D". The row's height doesn't change between collapsed and expanded.
67. **Fold in place, not an overlay.**
    - Expanding moves the board card's top down by the card's height (±2px).
    - The card's computed `position` is `static`, no scrim is displayed, and the board and header have no `inert`.
    - Collapsing restores the board's original top.
    - Both directions keep the same `#layer-board` node (D36).
68. **Open while scrolled.** At 390×844, collapse the card, scroll down 300px, then activate the toggle. The card's top is ≥ the header's bottom and within the viewport.
69. **Focus.** Collapsing while a control inside the card has focus moves focus to the toggle. While collapsed, Tab never lands inside the card.
70. **Fit.** At 390×664, 390×750 and 430×740, collapsed:
    - The board's bottom (`#boardWrap`, i.e. the board without the scale strip below it) is ≤ `innerHeight`, the fret 15 slots are fully inside the viewport, and `scrollY` is 0.
    - m is 28 (±1) at 390×664, and 32 at 390×750 and 430×740.
    - Every marker label's computed font-size is ≥ 12px and bold.
    - Every fret space is ≥ m + 4px.
71. **Fallback.** At 375×548: m = 24, equal spacing, every fret space = 28px (±1). `scrollHeight > innerHeight`, so the page scrolls, and AC5 still holds (no horizontal overflow).
72. **Spacing order (D35).**
    - In every AC70 and AC71 viewport, m equals `mEq` from the §7 formula, and the blend is used only if it fits at that m. Equal spacing is used at all four sizes.
    - At 390×1200 the blend is used, with m = 32.
73. **Expanded.** At 360×640 and 390×664 with the card expanded:
    - No horizontal overflow, and AC6 holds.
    - Every control in the card, including the theme field, is at least 44px tall.
    - The board's geometry is unchanged, and the page scrolls to reveal the whole board.
74. **Fold motion.** Without reduced motion, `.controls-fold` has a computed `transition-duration` of 200ms (±20) on `grid-template-rows`. Under `prefers-reduced-motion: reduce` it is `0s`, and the final height is read synchronously after the toggle.
75. **Rebuild discipline.** At 390×750, hold a reference to `#layer-board`. These cause **no** rebuild:
    - toggling the card;
    - a key change;
    - a `visualViewport` resize event with the same height;
    - a `visualViewport` resize while `scale` is stubbed to 2.

    Resizing to 390×664 causes **exactly one** rebuild, after the debounce, and m becomes 28. Resizing back to 390×750 causes **no** rebuild, because the fit height is latched (D37). A height drop while a peg `<select>` has focus causes no rebuild.
76. **Theme in portrait.** The theme toggle is in the card at 390×844 and in the header at 1440×900. AC34 passes in portrait with the card expanded.

**Still valid in v4:** AC5 (no horizontal overflow; the 375×548 fallback scrolls vertically only), AC6 (pegs above the nut, string 6 → 1), and AC9, AC50 (short landscape unchanged). AC47–48 now run with the portrait card expanded.

## 11. Open Questions

None blocking. The v2 answers are recorded as D1–D20, the v3 choices as D21–D24, D28 and D29, and the v4 choices as D31, D33, D34 and D35. Native dropdowns stay (D11). D25–D27 and D30 are retired. Decisions marked **(proposed)** stand unless the user objects.

Resolved by the user for v4: the board **stays steady** and never grows when Safari's bars collapse (D37); the theme toggle goes **into the card** in portrait (D32); rotation rebuilds instantly, with no animation (D24).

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

**Still open / backlog:** WebKit (Safari) testing on a real iPhone, including safe-area insets on a notched phone; everything in §9's backlog. The reviewer's proposed split into a static board layer and a marker layer is now in scope as D24.

**WebKit verification plan:** after the v3 build, the user tests Neckmap on a real iPhone (Safari) and sends screenshots: portrait, landscape (notch and safe areas), Light and Dark, the native pickers, and marker animation with Reduce Motion on and off. Any defects go back to the builder, and the results are recorded here. Until then, WebKit is unverified, and AC2's WebKit part stays open.

## 13. Build notes (v3, after review)

Built by a single builder and checked by the `reviewer` subagent. Its findings were fixed as listed below. Playwright on Chromium covers all 34 v2 checks plus AC38–50, all passing. AC9 now also requires no horizontal scroll inside the board at 844×390 and 640×360. axe-core reports no violations at 1440×900, 390×844 and 844×390 in both themes. Comparison screenshots (v2 vs v3, Light and Dark, for phone landscape, phone portrait and desktop) are in `docs/screenshots/v3-compare-*.png`. **WebKit is still unverified**, pending the user's iPhone test (§12).

**Decisions made while building or reviewing:**
- **D-B11. Full-bleed header.** The header now sits outside `.app` and cancels the body padding, including safe-area insets, so the glass spans the whole viewport. An inner wrapper keeps the content at 1240px max. The reason: inside the max-width column, page content showed beside the bar at 1440px.
- **D-B12. `scrollbar-gutter: stable`** on `html`, except on short landscape, which never scrolls vertically and needs every pixel for D-B3. Without it, a classic desktop scrollbar appearing changed the board width and caused an unneeded rebuild (AC43).
- **D-B13. No `.instant` class.** Slots inserted by a rebuild get their final classes before their first style resolution, so they never animate. The glow filter applies via CSS only to `.slot.root .mk-root`, not to all 96 squares. The SVG's CSS `drop-shadow` is replaced by two static offset rects in the board layer, so the whole board isn't re-rasterised on every marker animation frame (an iOS performance concern).
- **D-B14. `transform-origin: 0 0`** instead of `transform-box: fill-box`. Slot contents are centred on the slot's local origin, which avoids Safari's bounding-box quirks. Verified: a marker mid-animation stays centred on its slot.
- **D-B15. Marker text colour** crossfades over 180ms with the shapes, so a root ↔ non-root change never shows white text on mint.
- **D-B16. Theme tokens only.** The glow flood, chip glow and marker shadow use tokens (`--root-glow`, `--marker-shadow`, `--board-shadow`). The logo's nut and strings moved from cream to slate tones. The tagline uses `--text` (at 85% opacity) so it holds contrast over the glass. The peg border is transparent, since the dark peg fill is itself the boundary.
- **D-B17.** On short landscape, `--header-h` is `0px`, because that bar isn't sticky and needs no scroll padding.

**Still open:** the real-iPhone (WebKit) check (§12). The reviewer's alternative, opacity-only fades with no scale, is held in reserve in case Safari shows jank.

## 14. Build notes (v4)

Built and reviewed. In Chromium, all v2 checks (34), v3 checks (AC38–50) and v4 checks (AC64–76, 14 of 14) pass. axe-core finds no violations at 1440×900, 390×844 (card collapsed and expanded) and 844×390, light and dark. Before-and-after screenshots: `docs/screenshots/v4-compare-*.png`.

Measured fit, card collapsed: 390×664 → m 28, equal spacing, board bottom 657px. 390×750 and 430×740 → m 32, equal. 390×844 → m 32, equal. 390×1200 → m 32, blend. 375×548 → m 24, equal, the page scrolls.

- **D-B18 (AC70 wording).** "Board card's bottom" now reads "board's bottom (`#boardWrap`)". The card also holds the scale strip, which sits below the board and was never meant to fit the first screen (D34 says "the whole board").
- **D-B19 (latch, after review).** The fit latch is keyed on width **and** orientation. It also re-measures when the visible height grows by more than 150px (`FIT_REGROW`), so a desktop window made taller regrows the board. Safari's bars (about 80–110px) stay below that threshold, so the board still stays steady on iPhone. This refines D37's "never grows".
- **D-B20 (latch, after review).** While pinch-zoomed, the latch measures `innerHeight`, not the zoomed `visualViewport.height`.
- **D-B21 (select focus, after review).** A shrink ignored while a `<select>` had focus is applied when focus leaves the select. iOS keeps focus on a select after its picker closes, so without this the board could overflow once Safari's bars return. AC75 now also checks this.
- **D-B22 (layout changes, after review).** A height-only resize that changes the layout (portrait ↔ wide ↔ short) renders at once. Only same-layout height changes wait for the 350ms debounce.
- **D-B23 (header height, after review).** If the header height changes in portrait (text zoom, a wrap), the board re-fits.
- **D-B24 (label floor).** Labels of 3+ characters use `max(12, font − 2)` in every layout. Landscape was 11px before.
- **Not changed (reviewer, low):**
  - The toggle's accessible name ("Settings: A, Minor pentatonic, Standard tuning") follows the spec wording rather than repeating the visible text exactly.
  - The fold's `overflow: hidden` can clip focus rings at the card's edge while it animates.
  - At 320px wide (below the test sizes), 44px string spacing can make the board about 6px wider than its container.
  - `aria-controls` points at `#controls` rather than the fold wrapper.
- **Open:** WebKit is unverified here. The user re-checks portrait on a real iPhone with Safari's bars both expanded and minimised.
