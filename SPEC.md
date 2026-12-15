# SPEC: Guitar Scale Visualizer, v2

Status: **DRAFT, waiting for user approval.** Nothing gets built until the Open Questions are answered.
Scope: the single file `index.html`, with no build step, no frameworks, and no network access at runtime (it must work from `file://`). See `CLAUDE.md`.

---

## 1. Where we start

- `index.html` is malformed: a whole `<!DOCTYPE html>` document sits inside another `<body>`, and the outer `<head>` has no viewport meta.
- The board is a fixed 60px CSS grid with 12 frets plus the open string, and has no responsive layout.
- There are 11 scales. Notes are spelled with sharps only, so Eb standard shows as `D#`, and F major shows `A#` where it should show `Bb`.
- Each string has a `<select>` for its tuning. There are no tuning presets.
- The inlays are buggy. The 12th-fret double dot never renders, because `rowIndex === 4` sits inside an `if (rowIndex === 2 || rowIndex === 3)` block, and the dots are placed with magic pixel offsets.
- There is no persistence, no theme, and no labelling of the controls for accessibility.

## 2. Goals

1. The app works fully on phones in both orientations, and every label reads upright.
2. A preset dropdown offers 30 tunings, and each string can still be tuned by hand.
3. Text is readable and controls are easy to hit at every supported viewport (360×640 up to 1440×900).
4. Light and dark themes.
5. The fretboard looks like a real one (wood, metal frets, strings of different gauges, a nut, inlays), and the notes stay perfectly legible on it.
6. A few cheap features that set the app apart (§9), plus a name.
7. Clean, valid HTML. State persists between visits.

## 3. Non-goals (for this build)

- Native apps, a PWA install, or a service worker. A PWA needs separate files, which conflicts with the single-file rule.
- Accounts, a backend, or analytics.
- Instruments other than 6-string guitar (7-string, bass, ukulele go to the backlog).
- Chord libraries, tab editing, recording, metronome.
- Locking the physical screen orientation. Browsers can't do this reliably (iOS Safari doesn't support `screen.orientation.lock`), so we change the layout instead.

## 4. Decisions

| # | Decision | Reason |
|---|----------|--------|
| D1 | The board stays horizontal in landscape. On portrait screens it is drawn vertically, along the screen's height, with all text upright. | This is the user's requirement 1. See §5. |
| D2 | **(proposed)** Draw the board as inline SVG, computing coordinates for each orientation. Don't apply a CSS `rotate()` to the board. | Text is upright by construction, so nothing needs counter-rotating. Hit areas, scrolling and native selects keep working, and one geometry function serves both orientations. A CSS rotate breaks layout flow, scroll direction and `<select>` popups. |
| D3 | **(proposed)** In portrait, the nut is at the top, frets run downward, low E is on the left and high E on the right. | This matches chord diagrams, which every guitarist already reads. It is also what you get by turning the landscape board 90° clockwise, so it is the same board. |
| D4 | **(proposed)** In landscape, the nut is on the left and high E is at the top (tab convention, as in today's app). | Keeps the current behaviour and matches tablature. |
| D5 | A preset `<select>` offers 30 tunings (§6). Picking one sets all six string selects. Changing a string by hand switches the preset to **"Custom"**, unless the result exactly matches a preset, in which case that preset is selected. | This is the user's requirement 2. The auto-match avoids a misleading "Custom" label. |
| D6 | **(proposed)** Use native `<select>` elements, restyled with `appearance:none`, a custom chevron, and a 44px minimum height. | Native pickers are the most usable controls on phones (the iOS wheel, the Android sheet), and they are accessible and need no code. Custom dropdowns cost a lot to build and are worse on touch. |
| D7 | **(proposed)** Show 15 frets plus the open string. | See §8. |
| D8 | **(proposed)** Use compressed realistic fret spacing: a 50/50 blend of equal and true 12-TET spacing, with no fret narrower than the note marker plus 8px. | It looks like a real neck, but frets 12–15 stay wide enough for the markers. See §7. |
| D9 | **(proposed)** Spell notes to suit the key (auto), with a ♯/♭ override. Tuning names use their conventional spelling (Eb standard, not D# standard). | Sharps-only spelling is musically wrong for flat keys and for half-step-down tunings. |
| D10 | Three theme modes: System (the default, following `prefers-color-scheme`), Light and Dark. The toggle persists. Themes swap CSS variables only. | Requirement 4 and `CLAUDE.md`. |
| D11 | **(proposed)** Store tunings as pitch plus octave (for example `E2`). | String gauge is drawn from pitch, and tap-to-hear needs the octave (§9). The cost is small. |
| D12 | Save all user choices in `localStorage` under one versioned key, with a try/catch guard. **(proposed)** Mirror them in the URL hash so links can be shared. | `CLAUDE.md` requires persistence, and the hash gives "share this view" almost for free. |
| D13 | The root note is a rounded square and other notes are circles. Optionally, the 3rd and 5th get a ring. | `CLAUDE.md` requires a colour-blind-safe difference in shape. |
| D14 | Fix the document structure: one `<!DOCTYPE>`, one `<head>` with charset, viewport and `color-scheme` meta, and a `<label>` for every control. | The current structure is invalid, and that is a known bug. |

## 5. Requirement 1: orientation, interpreted precisely

**User's words:** "The fretboard always stays in landscape/horizontal view regardless of screen orientation BUT the letters and numbers flip so they can be read without reading them sideways."

**Chosen interpretation (A).** The board keeps its *landscape relationship to the device*. When the phone is held in portrait, the board's long axis runs along the screen's height (nut at the top, frets going down). Note letters, fret numbers and tuning labels are drawn upright for the portrait reader. Turning the phone to landscape lays the board out horizontally. The user never has to tilt their head.

**Alternatives considered:**
- **(B) Always horizontal, scrolling sideways in portrait.** This is the literal "always horizontal" reading. On a 360px-wide screen only about 5 frets would show at a time, and it means sideways scrolling. Rejected because it is a poor fit for portrait.
- **(C) Ask the user to rotate the phone** (an overlay saying "please rotate"). This is hostile, and it fails when the device has rotation lock on. Rejected.
- **(D) A CSS `rotate(90deg)` on the board, with the labels counter-rotated.** It looks the same as A, but `<select>` popups, touch hit-testing, scroll direction and layout size all break. Rejected in favour of D2. Same picture, sturdier code.

**Portrait mode (applies when `orientation: portrait` and the viewport width is under 700px):**
- The six tuning selects form a row **above the nut**, one centred over each string, ordered low E to high E from left to right. Each is at least 44px tall, with 16px text.
- Fret numbers sit in a narrow gutter on the **left** of the board, beside each fret space, written horizontally. All fret numbers show, and 3, 5, 7, 9, 12 and 15 are bold.
- The preset, key, scale and settings controls stack above the tuning row. The page scrolls vertically, and the board is never wider than the viewport.
- The board width is the viewport minus padding and the gutter, roughly 48–56px per string on phones.

**Landscape mode (every other case):**
- The tuning selects form a column **left of the nut**, one per string, with high E at the top.
- Fret numbers sit in a row **below** the board.
- On short landscape phones (height under 500px), the controls collapse into a single summary bar ("A minor pentatonic · Drop D ▾") that opens a panel, so the full board fits on screen without scrolling.

**What a test checks in both modes:** every text glyph has a rotation of 0° on screen.

## 6. The 30 tunings (low → high, scientific pitch)

The menu uses `<optgroup>` for these groups. Each option's text shows the name and the notes, for example "Drop D — D A D G B E".

**Standard & down-tuned (5)**
1. Standard: E2 A2 D3 G3 B3 E4
2. Eb Standard (½ step down): Eb2 Ab2 Db3 Gb3 Bb3 Eb4
3. D Standard (whole step down): D2 G2 C3 F3 A3 D4
4. C Standard: C2 F2 Bb2 Eb3 G3 C4
5. B Standard: B1 E2 A2 D3 F#3 B3

**Drop (6)**
6. Drop D: D2 A2 D3 G3 B3 E4
7. Double Drop D: D2 A2 D3 G3 B3 D4
8. Drop C#: C#2 G#2 C#3 F#3 A#3 D#4
9. Drop C: C2 G2 C3 F3 A3 D4
10. Drop B: B1 F#2 B2 E3 G#3 C#4
11. Drop A: A1 E2 A2 D3 F#3 B3

**Open major (6)**
12. Open E: E2 B2 E3 G#3 B3 E4
13. Open D: D2 A2 D3 F#3 A3 D4
14. Open G: D2 G2 D3 G3 B3 D4
15. Open A: E2 A2 E3 A3 C#4 E4
16. Open C: C2 G2 C3 G3 C4 E4
17. Open F: C2 F2 C3 F3 A3 C4

**Open minor (4)**
18. Open E minor: E2 B2 E3 G3 B3 E4
19. Open D minor: D2 A2 D3 F3 A3 D4
20. Open G minor: D2 G2 D3 G3 Bb3 D4
21. Open A minor: E2 A2 E3 A3 C4 E4

**Modal / suspended (5)**
22. DADGAD (Dsus4): D2 A2 D3 G3 A3 D4
23. DADEAD (Dsus2): D2 A2 D3 E3 A3 D4
24. Open G sus4 (DGDGCD): D2 G2 D3 G3 C4 D4
25. Open C sus2 (CGCGCD): C2 G2 C3 G3 C4 D4
26. Orkney (CGDGCD): C2 G2 D3 G3 C4 D4

**Other / intervallic (4)**
27. Open C6 (CACGCE): C2 A2 C3 G3 C4 E4
28. All Fourths: E2 A2 D3 G3 C4 F4
29. New Standard Tuning (Fripp): C2 G2 D3 A3 E4 G4
30. Major Thirds: G#2 C3 E3 G#3 C4 E4

Plus a **Custom** entry, which is only shown while the current tuning matches no preset.

Each per-string select lists the 12 pitch classes. When a preset is picked, each string keeps the preset's octave. When the user picks a note by hand, the new pitch goes to the nearest octave to the old pitch, within a tritone of it.

## 7. Visual design

**Fretboard (SVG, built from layers):**
- **Wood:** an SVG gradient plus a subtle grain made with `feTurbulence` (no image files). Light theme: maple (warm pale wood, with dark inlays). Dark theme: rosewood or ebony (dark brown, with pearl inlays). **(proposed)**
- **Nut:** a thick bone or ivory bar, at least 3× the width of a fret wire.
- **Frets:** metal wires with a light-to-dark linear gradient for a nickel shine, about 3px wide.
- **Strings:** 3 plain (G, B, high E) and 3 wound (low E, A, D), where the wound ones carry a fine repeating diagonal pattern. Thickness depends on pitch: roughly 1.2px for E4 up to 3.5px for E2, with a minimum of 1px and a maximum of 4px. They are drawn behind the note markers.
- **Inlays:** single dots centred across the board at frets 3, 5, 7, 9 and 15. At fret 12 there is a double dot, placed between strings 2 and 3 and between strings 4 and 5. Each dot sits in the middle of its fret space (the midpoint of that fret's two wires). Positions come from geometry, never pixel offsets.
- **Fret spacing (D8):** `pos(n) = 0.5·(n/N) + 0.5·(1 − 2^(−n/12)) / (1 − 2^(−N/12))`, where N = 15. With this formula fret 15 comes out about 67% as wide as fret 1, against 45% for true spacing. At any viewport size, if the narrowest fret space would be under the marker diameter plus 8px, fall back to equal spacing.
- **Open-string column:** sits before the nut and is slightly separated, so open-string notes are clearly "open".

**Note markers:**
- The diameter is 32px on phones and 36px on desktop. Labels are 14–16px, bold, tabular figures, and must meet WCAG AA against the marker fill in both themes.
- The root is a rounded square in a strong accent colour. Other scale tones are circles. **(proposed)** An optional "colour by degree" mode uses a palette that is safe for colour-blind users.
- A 1px outline in the board-contrast colour makes markers stand out against the wood in both themes.

**Sizing and readability:**
- Body text is at least 16px on phones, and every `<select>` uses 16px (this stops iOS zooming in on focus).
- Touch targets are at least 44×44px: all selects, toggles and buttons. Note markers are at least 32px, but their tap area extends to the full cell, which is at least 44px.
- Fret numbers are at least 13px, secondary text at least 14px. Spacing uses `clamp()`, and the layout uses `min()`/`max()`, so no breakpoints jump.
- The whole board fits horizontally at 1440×900 and 768×1024, and is never cut off.

**Light/dark:**
- All colours are CSS custom properties on `:root`, and `[data-theme="dark"]` swaps them. `<meta name="color-scheme" content="light dark">` makes the native select popups follow the theme.
- The toggle is a 3-state segmented button (System / Light / Dark) and persists. Without a saved choice, the app follows the OS live.
- Transitions are 150ms colour fades, turned off under `prefers-reduced-motion`.

**Chrome:** a single compact header holding the app name, the theme toggle and the settings. Cards have soft shadows in light mode and raised surfaces in dark mode. There is one system font stack, with no web fonts (it must work offline).

## 8. Fret count

**Recommendation: 15 frets plus the open string. (proposed)**
- With 12 frets, pentatonic boxes that start at frets 10–12 get cut off, and patterns don't visibly repeat past the octave.
- 15 frets show the full octave repeat plus 3 frets, enough to finish any 5-position system that starts at fret 12 or below.
- 22 or 24 frets make every fret too narrow on landscape phones (about 30px each at 844px wide) and make the portrait board very long. They also add little learning value, because everything above fret 12 repeats.
- Backlog: a "fret range" setting (0–12, 0–15, 0–24) with horizontal scroll at large counts.

## 9. Item 6: Differentiators (ranked) and name

| Rank | Feature | Effort | Proposed scope |
|------|---------|--------|----------------|
| 1 | **Any-tuning upright portrait board.** Most scale apps are standard-tuning only and landscape-only. This is the core differentiator and is already in scope. | — | In |
| 2 | **Label mode:** note names / intervals (1, ♭3, 5…) / scale degrees. | S | In |
| 3 | **Tap to hear:** tapping a note plays it at the correct octave for the tuning (Web Audio, Karplus–Strong pluck, no audio files). Long-press the root for a drone. | M | In (proposed) |
| 4 | **Shareable link:** the URL hash encodes key, scale, tuning and options. | S | In |
| 5 | **Left-handed mode:** mirrors the board (low E on the right in portrait, nut on the right in landscape). | S | In |
| 6 | **Expanded scale library:** melodic minor, Phrygian dominant, whole tone, diminished (H-W and W-H), Hungarian minor, harmonic major, major blues. It is a data-table change only. | S | In (proposed) |
| 7 | **Position filter:** highlights one CAGED or 3-notes-per-string box and dims the rest. | M | Backlog |
| 8 | **Chord-tone overlay:** pick a diatonic chord (for example V7), and its tones are emphasised inside the scale. | M | Backlog |
| 9 | **Reverse scale finder:** tap notes on the board to list the scales that contain them. | M | Backlog |
| 10 | **Saved custom tunings:** user-named presets kept in `localStorage`. | S | Backlog |
| 11 | **Quiz / ear-training mode:** "find every C on string 3" or "name this interval". | M | Backlog |
| 12 | **Other instruments:** 7-string, 4/5-string bass, ukulele, baritone. | M | Backlog |
| 13 | **Export the board as PNG/SVG** for lesson sheets. | S | Backlog |

Name candidates are under Open Questions (Q6).

## 10. Acceptance criteria

**Structure and quality**
1. `index.html` contains exactly one `<!DOCTYPE html>`, one `<html>`, one `<head>` and one `<body>`, and passes the W3C validator with no errors.
2. No console errors or warnings on load or during any interaction, in Chromium and WebKit (Playwright).
3. It works opened from `file://` with the network turned off.
4. JS has one state object, data tables at the top, and a single `render()` path.

**Layout and orientation**
5. At 360×640, 390×844, 844×390, 768×1024 and 1440×900, nothing overflows horizontally (`scrollWidth <= innerWidth`). The board is complete and not clipped.
6. In portrait at 360×640 and 390×844: the nut is at the top, low E is the leftmost string, and the tuning selects sit above the nut in low-to-high order.
7. In landscape at 844×390 and 1440×900: the nut is on the left, high E is at the top, and fret numbers sit below the board.
8. In every viewport, every SVG/HTML text element has a computed on-screen rotation of 0° (no `rotate` in the transform chain).
9. At 844×390, the whole board (all strings and frets 0–15) is visible without scrolling once the controls are collapsed.

**Readability and accessibility**
10. Every select, button and toggle measures at least 44×44 CSS px. Every `<select>` has a computed font-size of at least 16px.
11. Text contrast is at least 4.5:1 in both themes, including marker labels on root and non-root fills and fret numbers against their background (checked with axe-core or a script).
12. The root marker differs in shape from the other markers (it is not a circle).
13. Every control has an associated `<label>` or `aria-label`, and axe-core reports no serious or critical violations.
14. Under `prefers-reduced-motion: reduce`, there are no transitions or animations.

**Music correctness (spot checks)**
15. Standard tuning, A minor pentatonic: the low E string shows A(5), C(8), D(10), E(12, 0) and G(3, 15), and nothing else. The root A shows as a square at the low E string's 5th fret.
16. Standard tuning, G major pentatonic: the board shows only G A B D E.
17. Picking Drop D sets the low string select to D. That string then shows D at fret 0 and G at fret 5. The other five strings are unchanged from Standard.
18. Picking Open G sets the selects to D G D G B D. With G major selected, every open string (fret 0) shows a note.
19. Picking DADGAD, then setting string 1 (high) to E, changes the preset to "Custom". Setting it back to D restores "DADGAD".
20. Eb Standard: the select labels read Eb Ab Db Gb Bb Eb, and the low string's fret 1 shows E.
21. With F major in auto spelling, the board shows Bb (not A#). With E major, it shows F#, C#, G# and D#.
22. Every one of the 30 presets matches the notes in §6 exactly (a unit check run in the console against the data table).

**Visual**
23. The 12th fret shows a double-dot inlay, and frets 3, 5, 7, 9 and 15 show single dots, each centred in its fret space.
24. The three wound strings are visibly thicker than the three plain strings, and their thickness decreases from low to high.
25. In landscape at 1440×900, fret spaces get visibly narrower toward the body, and none is narrower than the marker diameter plus 8px.

**Theme and persistence**
26. With no saved choice, the theme follows `prefers-color-scheme`. The toggle overrides it, and the override survives a reload.
27. After a reload, the key, scale, tuning (preset or custom per string), label mode, theme and left-handed setting are restored.
28. With `localStorage` unavailable (throwing), the app still loads and works, with no console errors.
29. Opening a shared URL hash restores that exact view, and takes precedence over the stored state.

**Process**
30. Before-and-after Playwright screenshots are captured for desktop, phone portrait and phone landscape, in both light and dark (per `CLAUDE.md`).

## 11. Open Questions (my recommended default in **bold**)

1. **Orientation reading.** Do you mean interpretation A (in portrait the board runs top to bottom, the nut is at the top, low E is on the left, and all text is upright)? Default: **A**. If you'd rather have it scroll sideways in portrait (B), say so.
2. **Board direction in portrait.** Nut at the top with low E on the left (chord-chart style), or nut at the bottom (as you'd see your own guitar looking down)? Default: **nut at the top, low E on the left**.
3. **Fret count.** 12, 15, 22 or 24? Default: **15**, with a fret-range setting in the backlog.
4. **Note spelling.** Auto per key (Bb in F major, F# in E major), with a ♯/♭ override? Default: **Auto plus override**.
5. **Features for this build.** Which ranked items from §9 do you want now? Default: **#2 label modes, #3 tap to hear, #4 share link, #5 left-handed, #6 expanded scales.** The rest go to the backlog.
6. **App name.** Candidates:
   - **Fretscape**: a fretboard as a landscape you explore. It's short and brandable.
   - **AnyTuning**: names the main differentiator (any tuning, any orientation).
   - **Neckmap**: plain, descriptive and easy to remember.
   - **Scale Atlas**: suggests full coverage, and has room for more instruments later.
   - **Open Strings**: a nod to open and alternate tunings, and it sounds warm.
   Recommendation: **Fretscape**. Check that the name and domain are free before committing.
7. **Fingerboard wood.** Maple in light mode and rosewood in dark mode, or one wood in both themes? Default: **maple light, rosewood dark**.
8. **Default view on first visit.** Default: **Standard tuning, A minor pentatonic** (the most common starting point). Today's default is G major pentatonic.
9. **The tuning list.** Any tuning you use that's missing from the 30 in §6 (for example Open B, C# standard, Nashville)? Default: **the list as written**.
