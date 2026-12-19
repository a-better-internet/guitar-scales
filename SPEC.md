# SPEC: Neckmap (guitar scale visualizer, v5)

Status: **v5.1 built: v5 minus the fret sweep, removed at the user's request (D58); build notes in §15.** v5 adds 11 alternate tunings (D38–D40, §6), a PDF export (D41–D48, §7a) and a fret-sweep play-along mode (D49–D57, §7b). Acceptance criteria AC77–AC111. The critic's review is applied (marked "critic, v5"). Build notes go in §15. v4 was built and reviewed; build notes in §14. v4 adds a fold-in-place portrait settings card and a portrait board that fits the screen (D31–D37). v3 was approved and built (build notes in §12–13). v2 was approved and built before it. v3 adds the "Aurora" palette, a cool slate theme, marker animation, a sticky glass header, and glossy markers with a root glow (D21–D24, D28, D29). Dropdowns stay native everywhere (D11).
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
2. A preset dropdown offers 30 tunings, and each string can still be set by hand. **v5:** 41 tunings (D38).
3. Text is readable and controls are easy to hit, from 360×640 to 1440×900.
4. Light and dark themes.
5. The fretboard looks like a real one, and the notes stay legible on it.
6. Correct note spelling, label modes and a larger scale library.
7. Valid single-document HTML. Choices persist between visits.
8. **v5:** a clean PDF of the current scale that saves to a phone or a desktop (§7a).
9. ~~**v5:** a play-along mode that reveals the board fret by fret, for exercises and memorisation (§7b).~~ **Retired in v5.1** (D58).

## 3. Non-goals (this build)

- PWA, service worker, native apps, accounts, backend, analytics.
- Sound of any kind (it is in the backlog). **v5:** the fret sweep's optional metronome click is the only sound. Tap-to-hear stays in the backlog. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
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
| D9 | 30 tuning presets (§6; **v5:** 41, D38). Choosing a preset sets all six string selects. Preset matching compares pitch classes only. If a hand edit produces an exact preset, that preset is selected. Anything else shows **"Custom"**. | Requirement 2 and the user's answer to Q6. "Custom" never shows when the strings match a preset. |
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
| D38 | **11 more tunings in a new last group, "More alternate".** Each is named by its notes, low to high, separated by spaces ("F# F# F# F# E B"), in the order the user gave them. FADGBE is written "F A D G B E" so all 11 read the same way. Spellings stay as the user wrote them (D#, F#, G#). The user's "DAEАAD" contained a Cyrillic "А"; it is normalised to Latin "D A E A A D". The user's **DADGAD is not added**: it already exists (id `dadgad`, "DADGAD (Dsus4)"). Total: **41 presets**. They match like any preset (D9): a hand edit that lands on one selects it, and "Custom" shows only when nothing matches. None of the 11 shares its pitch classes, string by string, with an existing preset or with another new one (checked; §6). | The user's v5 answer: "New group, note names". One group keeps the existing groups untouched and the new ones easy to find. |
| D39 | **Octaves for the new presets:** each string takes the octave of its note closest to that string's standard pitch (E2 A2 D3 G3 B3 E4); a tie (a tritone either way) goes to the lower octave. No new tuning hits a tie. The resulting note strings are listed in §6 for the builder to copy. Some results are re-entrant or unison (for example "F#2 F#2 F#3 F#3 E4 B3", where string 2 sits above string 1). That is expected: octaves are not used yet (D-B8) and matching ignores them. | A fixed rule gives every string a defined octave for the future audio item without guessing the user's intent. |
| D40 | **Option text never repeats itself.** An option reads `name — notes` as before, except when the name already equals the notes without octaves: then it reads just the name ("G A D G A E"). The rule is generic (`t.name === tuningLabel(t)`), not a per-group flag. The header summary, the short-landscape summary bar and the PDF use the name as is. The pegs keep the D10 spelling, so "G G D D D# D" shows pegs G G D D **Eb** D and "F# A E G# A E" shows F# A E **Ab** A E. | Avoids "F# F# F# F# E B — F# F# F# F# E B". D10 already accepts that pegs and preset names may differ. |
| D41 | **PDF export, built in the app.** A hand-written PDF 1.4 writer in `index.html`: no libraries, no network, works from `file://`. Vector only, the two base-14 fonts Helvetica and Helvetica-Bold (not embedded), uncompressed content streams. `buildPdf(state, { date, paper })` is a pure function: the same state, date and paper size always give the same bytes, whatever the viewport, theme or sweep state (§7a). | The user's v5 answer: "Direct download". It must work offline on iPhone and desktop. A pure builder can be tested byte for byte. |
| D42 | **How the file is saved (critic, v5).** The PDF is built **synchronously inside the click handler**, so the browser still sees a user gesture. **Only on iOS or iPadOS** (`/iP(hone|ad|od)/.test(navigator.userAgent)`, or `navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1` for iPadOS) **and** when `navigator.canShare?.({ files: [file] })` is true, call `navigator.share({ files: [file] })`, with **no** `title` or `text` (with them, some iOS versions share the text instead of the file). The share sheet offers "Save to Files". **Everywhere else** (desktop, Android) download through a temporary `<a download>` with an object URL, revoked after 60s. `AbortError` (the user closed the sheet) does nothing. **Last resort:** if `share` rejects with anything else, the user gesture is already spent, so a programmatic download may be blocked. Instead a status line under the button (`<p id="exportStatus" role="status">`) shows "PDF ready: **Download PDF**", a real `<a download>` link to the object URL, kept until the next export (the URL is revoked then, not after 60s). File name: `neckmap-<key>-<scale>-<tuning>.pdf` (§7a). | The user wants "Save to phone" on iPhone and a plain download elsewhere. Android's share sheet has no reliable "save" target, and desktop browsers with file sharing would show a sheet where the user expects a download. The 60s delay lets Safari start the download before the URL goes away. |
| D43 | **Paper palette, not the screen theme.** White page, slate text, Aurora markers (mint circles with the `#047857` edge, violet rounded-square roots). The fingerboard is a **light slate neutral** (`#f1f5f9`, slate fret wires and strings, a dark slate nut), not rosewood. The PDF ignores the app's theme. Exact colours in §7a. | A full rosewood board prints as two large dark blocks: heavy on ink and slow on home printers. On a light board the violet root still reaches 5.2:1 and the mint edge 5.0:1, and in greyscale roots print darker than notes while also keeping their square shape. The markers, logo and accent keep the app's look. |
| D44 | **(proposed)** **Page size from the locale:** US Letter landscape (792 × 612 pt) when `navigator.language` has region US, CA, MX or PH, or is a bare `en`; A4 landscape (841.89 × 595.28 pt) otherwise. The layout is drawn for the smaller of the two in each direction, so both look the same; A4 just has a little more width. | No extra control for something most people never change. The open question in §11 asks whether the user wants a picker. |
| D45 | **Two landscape pages.** Page 1: header, the **board as currently shown** (current key, scale, tuning, label mode and spelling), the scale notes with their intervals, the one-line "notes · formula" summary and the legend. Page 2: a compact header, a **second board** and **five position boxes**. The second board shows **Intervals**, or **Notes** when the app's label mode is already Intervals, so the PDF always holds both names and intervals. The position boxes use the app's current label mode. Layout in pt in §7a. | The user picked: scale notes + formula, an intervals board, and position boxes. All of it on one page would shrink the boards below comfortable reading size. |
| D46 | **Position boxes: five fret windows anchored on string 6** (§7a). P = min(5, number of scale tones). Anchor k (0…P−1) is the scale tone whose interval above the root is nearest to 12·k/P semitones (a tie goes to the lower tone). Its fret on string 6 is counted from the root's lowest fret there; the window is the anchor fret −1 to +3 (five frets), clamped at the nut, and moved down an octave if it would end past fret 15. **If that window's start (`lo`) equals an earlier window's start, the next-nearest unused tone is tried instead** (critic, v5). Every scale note inside the window is drawn, on every string. Numbering starts at the root ("Position 1"). | Deterministic for every scale and tuning, using the app's one note-math path. For pentatonic and blues scales in standard tuning it gives the five classic boxes; for 7-note scales it spreads the five windows evenly across the octave. |
| D47 | **♭ and ♯ are drawn as small vector glyphs** in the PDF, because WinAnsiEncoding has no ♭ or ♯. "·" (0xB7), "—" (0x97) and "–" (0x96) are in WinAnsi and stay text. Note names already use ASCII "#" and "b" ("C#", "Bb") as on screen. Any other character outside WinAnsi becomes "?", and a self-test proves no scale, key or tuning name produces one. | Base-14 fonts can't be extended without embedding a font, and embedding would break the "no external assets" rule or bloat the file. |
| D48 | **One "Export PDF" button, last in the controls card** (`button#exportPdf`, a download icon plus the text "Export PDF", at least 44px tall, full width of the card's grid). It is therefore in the card on wide screens, in the folded card in portrait, and in the panel on short landscape. Export never changes app state. | One DOM node, no layout-specific placement code, and the portrait fit (D34) and the short bar's budget (§5) are untouched. |
| D49 | **Retired in v5.1 (user: "trying to be too much all at once"); kept for the record.** **Fret sweep (play-along).** The board's notes are revealed one fret at a time at a tempo the user sets. Directions: **Up** (reveal frets 0 → 15), **Down** (15 → 0), **Up & down** (reveal 0 → 15, then hide again back down to 0). **Loop** is on by default; without it the sweep stops after its last step and everything shows again. Hidden notes are fully hidden (no ghost outline), and a light band marks the current fret. **Stop** shows everything again; **Pause** keeps the position. Exact sequences in §7b. | The user's v5 answer: "Fret sweep". Fully hidden notes make it a recall exercise; ghosts would give the answer away (ghosts are listed under Later). |
| D50 | **Retired in v5.1 (user: "trying to be too much all at once"); kept for the record.** **Where the controls live.** A 44×44 **Play/Pause** icon button sits in the header bar in every layout (wide: before the theme toggle; portrait: between the brand and the Settings toggle; short landscape: in the 44px bar before the theme toggle). Everything else (Stop, tempo, beats per fret, direction, loop, count-in, click) is a **"Fret sweep" fieldset in the controls card**, before Export PDF. **(proposed)** In portrait below 420px wide, the word "Neckmap" next to the logo is visually hidden (it stays in the `<h1>` for assistive tech) so the Settings toggle keeps about 245px at 360 wide. | A transport row below the board would push the portrait board out of its fit (D34: m 28 → 25 at 390×664) and has no room in short landscape. The header is sticky in portrait and wide, so Play stays in reach. Tempo and options change rarely mid-exercise. |
| D51 | **Retired in v5.1 (user: "trying to be too much all at once"); kept for the record.** **Timing: one scheduler.** A 25ms `setTimeout` loop looks 100ms ahead on a `performance.now()` time base; visual steps are applied when their time arrives. When the click is on, clicks are scheduled on the `AudioContext` clock (converted from the same time base each tick), so sound stays sample-accurate. **Count-in:** four clicks, when the **"Count-in" checkbox** (default on) and the click are both on and playback starts from Stopped (not on resume). **Visual steps** are applied by a `setTimeout` aimed at each step's due time; the lookahead loop schedules **clicks only** (critic, v5). A step's beat times are fixed when the step starts, so tempo and beats changes take effect at the next step boundary; a direction change restarts at that direction's first step. | Lookahead scheduling is the standard way to keep WebAudio clicks steady despite timer jitter. One time base keeps the band and the click together and lets tests use a fake clock. |
| D52 | **Retired in v5.1 (user: "trying to be too much all at once"); kept for the record.** **Veil, not rebuild.** Hidden-by-sweep markers keep `.on` and get a new class **`.veiled`**, which CSS hides with the same 180ms fade as an off marker (0s under reduced motion). The band is one `<rect id="sweep-band">` in a new `<g id="layer-sweep">` between `#layer-board` and `#layer-markers`, created with the board and repositioned per step (no transition). Every step goes through the one `render()` path; `updateMarkers` takes the reveal test as input. **(critic, v5)** `render(changed)` takes a flag: a sweep step calls `render('sweep')`, which skips `renderStrip`, `syncControls` and the summary texts; every other caller passes nothing and gets the full render. `syncControls` never writes the value of `document.activeElement`, so a field the user is typing in or a select with an open picker is never reset. **v5:** "a marker shows" (all ACs) now means `.on` and not `.veiled`. | Keeps D24's no-rebuild guarantee and the single render path. `.on` still says "this note is in the scale", which keeps tests and the SVG's state readable. |
| D53 | **Retired in v5.1 (user: "trying to be too much all at once"); kept for the record.** **Persisted sweep settings** in the existing `neckmap.v1` object: `sweepBpm` (integer 40–200, default 60), `sweepBeats` (1, 2 or 4; default 2), `sweepDir` (`up` / `down` / `updown`; default `up`), `sweepLoop` (default `true`), `sweepClick` (default `false`), `sweepCountIn` (default `true`; it only matters while the click is on). `sanitize()` drops anything else to the default. Play state and position are **not** saved; a reload always starts Stopped. | D17 persistence. A sweep that resumes on load would be a surprise. |
| D54 | **Retired in v5.1 (user: "trying to be too much all at once"); kept for the record.** **Accessibility.** Play/Pause is one button whose icon and accessible name switch between "Play fret sweep" and "Pause fret sweep" (no `aria-pressed`: a changing name plus `aria-pressed` would announce twice). **Space** toggles Play/Pause when focus is not on or in an `input` (including radios and checkboxes), `select`, `textarea`, `button` or `[contenteditable]` and the short-landscape panel is closed. On any of those, Space keeps its native meaning and does nothing to the sweep. A visually hidden `aria-live="polite"` region announces only state changes: "Fret sweep playing", "Paused at fret 7", "Fret sweep stopped, all notes shown", "Fret sweep finished". No per-fret announcements. | Per-fret announcements at 200 BPM would flood a screen reader. Space is the common media-transport key. |
| D55 | **Retired in v5.1 (user: "trying to be too much all at once"); kept for the record.** **Audio on iPhone.** The `AudioContext` is created and resumed only inside a click handler (Play, or turning Click on while playing), never on load. **(proposed)** `navigator.audioSession` is left alone, so the click follows the iPhone's silent switch and mixes with other audio (a backing track keeps playing). The Click checkbox has the hint "Silent mode on iPhone mutes the click." The sweep **pauses** when the page becomes hidden (`visibilitychange`). | iOS only starts audio from a gesture. Opting into the `playback` session would sound through the silent switch but pause other apps' audio, which a player using a backing track would not want; §11 asks the user. Background timers are throttled, so a hidden sweep would drift. |
| D56 | **Retired in v5.1 (user: "trying to be too much all at once"); kept for the record.** **Sweep and the rest of the app.** Changing key, scale, tuning, labels, spelling or theme while playing keeps playing at the same step; the veil applies to the new notes. A rotation or resize rebuilds the board (D24) and redraws veil and band from state. Export during a sweep prints every note (no veil) and doesn't stop the sweep. | The user wants to switch scales mid-exercise without restarting. The PDF is a reference sheet, not a snapshot of a quiz. |
| D57 | **Later (not in v5), recorded for the user:** position steps (the sweep moves box by box instead of fret by fret, using D46's windows), follow the dot (one note lights up at a time in scale order, to play along with), a recall quiz (the app names a note, the user taps where it is), ghost outlines for veiled notes, and a blank practice page in the PDF (an empty board and empty position boxes to fill in). | The user asked for ideas; these build on v5's veil, positions and PDF code. |
| D58 | **v5.1: fret sweep removed (user's request: "trying to be too much all at once").** Removed from the UI and code: the header Play/Pause and Stop buttons, the Fret sweep fieldset, the WebAudio click, the hidden-note veil and fret band (`#layer-sweep`), the Space shortcut, the live region, the visibility pause and the six saved sweep settings (old saved values are ignored by `sanitize`). The narrow-portrait rule that hid the word "Neckmap" (D50, §11 Q1) is gone too, since it only made room for Play. The theme field in portrait sits right before Export PDF. `render()` is a single full path again (no sweep-only step). The tunings and PDF export (D38–D48) are unchanged. D57's ideas stay as possible later work. |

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

## 6. The tunings (low → high, string 6 → string 1)

30 presets through v4; **v5 adds 11** (group 7 below), for 41.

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

**More alternate (11) — v5, D38–D40.** In the user's order. The `id` is the notes in lower case, joined with "-", with "#" written "s". Octaves follow D39; the signed number is each string's distance in semitones from its standard pitch.

| # | Name (= option text) | `id` | `notes` for the data table | Distance from E2 A2 D3 G3 B3 E4 |
|---|---|---|---|---|
| 31 | F# F# F# F# E B | `fs-fs-fs-fs-e-b` | `F#2 F#2 F#3 F#3 E4 B3` | +2 −3 +4 −1 +5 −5 |
| 32 | G G D D D# D | `g-g-d-d-ds-d` | `G2 G2 D3 D3 D#4 D4` | +3 −2 0 −5 +4 −2 |
| 33 | G A B D E G | `g-a-b-d-e-g` | `G2 A2 B2 D3 E4 G4` | +3 0 −3 −5 +5 +3 |
| 34 | A F# E F# E B | `a-fs-e-fs-e-b` | `A2 F#2 E3 F#3 E4 B3` | +5 −3 +2 −1 +5 −5 |
| 35 | E G D G E D | `e-g-d-g-e-d` | `E2 G2 D3 G3 E4 D4` | 0 −2 0 0 +5 −2 |
| 36 | F A D G B E | `f-a-d-g-b-e` | `F2 A2 D3 G3 B3 E4` | +1 0 0 0 0 0 |
| 37 | D A E A A D | `d-a-e-a-a-d` | `D2 A2 E3 A3 A3 D4` | −2 0 +2 +2 −2 −2 |
| 38 | F# A E G A E | `fs-a-e-g-a-e` | `F#2 A2 E3 G3 A3 E4` | +2 0 +2 0 −2 0 |
| 39 | F# A E G# A E | `fs-a-e-gs-a-e` | `F#2 A2 E3 G#3 A3 E4` | +2 0 +2 +1 −2 0 |
| 40 | E A D G A D | `e-a-d-g-a-d` | `E2 A2 D3 G3 A3 D4` | 0 0 0 0 −2 −2 |
| 41 | G A D G A E | `g-a-d-g-a-e` | `G2 A2 D3 G3 A3 E4` | +3 0 0 0 −2 0 |

- **Not added:** DADGAD (the user's 7th item) is preset 24 already. Its pitch classes equal the user's entry exactly.
- **No collisions:** a script compared the 11 against all 30 existing presets and each other, by pitch class per string. None match, so `matchPreset` (first match wins) can never pick the wrong one.
- **Near neighbours (different, not collisions):** "E A D G A D" differs from DADGAD only on string 6; "F A D G B E" differs from Standard only on string 6; "F# A E G A E" and "F# A E G# A E" differ only on string 3.
- `selfTest()` (D-B10) now expects 41 presets, groups 6/6/7/4/4/3/11, and 41 distinct pitch-class sets.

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
- The `<svg>` holds `<defs>`, then `<g id="layer-board">` (wood, grain, inlays, nut, frets, strings, fret numbers), then `<g id="layer-markers">`. **v5:** a `<g id="layer-sweep">` holding only `#sweep-band` sits between them (D52). **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
- **Geometry key:** `layout | width | height | S | F | m | spacing kind`. `render()` → `ensureBoard(g)` rebuilds the whole SVG (board plus empty slots) **only when the key changes** (rotation, resize, or the ResizeObserver). Then `updateMarkers(notes)` runs. This is still the single `render()` path.
- **Marker slots:** 96 `<g class="slot" data-string="1–6" data-fret="0–15" transform="translate(x y)" aria-hidden="true">`. Each contains `<g class="mk">` holding the circle, the root square, their gloss overlays and the `<text>`.
  - `updateMarkers` sets `.on` / `.root`, the text and the font size, and touches only slots whose values changed.
  - `updateMarkers` compares against a per-slot cache of what was last drawn. **`ensureBoard` clears that cache whenever it rebuilds**, so after a geometry change every slot is redrawn from state, never skipped as "unchanged".
  - The board's ResizeObserver calls `render()` only when the board wrap's **width** changes (as v2 does). Height changes, such as the scale strip growing on a scale change, never trigger a rebuild.
  - A marker "shows" (in every AC) when its slot has `.on`. **v5:** `.on` and not `.veiled` (D52).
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

## 7a. PDF export (v5, D41–D48)

**Trigger.** `button#exportPdf` (D48). Its handler reads `app.state`, picks the paper size (D44), calls `buildPdf(app.state, { date: new Date(), paper })`, and saves the bytes (D42). It never calls `render()` or `saveState()` and changes no DOM outside the temporary `<a>`.

**File name.** `neckmap-${slug(keyName)}-${slug(scale.name)}-${slug(tuningName)}.pdf`, where `slug(s)` = replace each `#` with `-sharp`, lower-case, turn every run of other non-`[a-z0-9]` characters into one `-`, and trim `-` from both ends. The key is first written in words for flats: `Bb` → `B-flat`, so a key never loses its accidental. The tuning name is the preset name or "Custom". The **tuning name** is the preset's display name (or "Custom") through the same `slug`, with no other changes: "Eb Standard" → `eb-standard`, "DADGAD (Dsus4)" → `dadgad-dsus4`, "F# F# F# F# E B" → `f-sharp-f-sharp-f-sharp-f-sharp-e-b`. Only the key gets the flat-in-words rule, because "eb" is unambiguous inside a tuning name but a bare key "b" could be B or a flat. The whole name is capped at 120 characters before `.pdf`. Examples:
- A, Minor pentatonic, Standard → `neckmap-a-minor-pentatonic-standard.pdf`
- C#, Natural minor (Aeolian), Drop C# → `neckmap-c-sharp-natural-minor-aeolian-drop-c-sharp.pdf`
- Bb, Major (Ionian), F# A E G# A E → `neckmap-b-flat-major-ionian-f-sharp-a-e-g-sharp-a-e.pdf`

**Paper (D44).** Letter landscape `[0 0 792 612]` or A4 landscape `[0 0 841.89 595.28]`. Margins 36pt on every side. The content box is `W = pageW − 72` wide (720 / 769.89) and `Hc = pageH − 72` tall (540 / 523.28). All positions below are in pt, **top-down from the content box's top-left** (the writer converts: `x_pdf = 36 + x`, `y_pdf = pageH − 36 − y`). Every vertical position is chosen to fit `Hc = 523.28`; only the footer is anchored to the bottom.

**Palette (D43).** Only these colours appear in the content streams:

| Use | Colour | Check |
|---|---|---|
| Page | white (no fill drawn) | — |
| Main text | `#0f172a` | 17.85:1 on white |
| Secondary text, fret numbers | `#475569` | 7.58:1 on white |
| Footer text | `#64748b` | 4.76:1 on white |
| Accent captions | `#6d28d9` | 7.10:1 on white |
| Hairlines, inlays | `#cbd5e1` | decorative |
| Board face | `#f1f5f9` | — |
| Open-string column | `#ffffff` | — |
| Board outline, fret wires | `#94a3b8` | 2.56:1 on white; decorative, the markers carry the meaning |
| Strings | `#64748b` | — |
| Nut | `#334155` | — |
| String-name pills / their text | `#e9eef5` / `#0f172a` | 15.31:1 |
| Note marker / edge / text | `#6ee7b7` / `#047857` / `#052e1f` | text 9.72:1; edge 5.0:1 on the board face |
| Root marker / text | `#7c3aed` / `#ffffff` | text 5.70:1; shape 5.2:1 on the board face |
| Logo wood | `#4e2a1b` | decorative |

No gloss, glow or shadow: flat shapes print cleanly. Roots stay rounded squares (corner radius 22% of the size) and notes circles (D19). There is no root ring: on the light board the violet already stands out.

**Fonts and text.** `/F1` = Helvetica, `/F2` = Helvetica-Bold, both `/Type1` with `/Encoding /WinAnsiEncoding`, not embedded. Strings are WinAnsi-encoded, then written as PDF literal strings with `\`, `(` and `)` escaped and every byte ≥ 0x80 written as an octal escape (`·` → `\267`), so the file is 7-bit ASCII after its second line. Centring and right-alignment use two width tables (Helvetica and Helvetica-Bold; codes 32–126 plus 0x96 (–), 0x97 (—) and 0xB7 (·); units of 1/1000 em), as `const` arrays in the data tables. **The builder generates them with a script from `reportlab.pdfbase._fontdata`** (Adobe's Core14 AFM metrics, installed in the build environment), **not from memory**, and pastes the output. Minimum text size anywhere is 7pt.

**♭ and ♯ (D47).** `drawText` splits a string at ♭ and ♯. Each is drawn as a filled vector glyph in the text's colour, scaled to the font size, on the text baseline (units are em):
- ♭: advance 0.42em. A stem from y −0.02 to 0.74 at x 0.06–0.13, and a closed bowl from the stem at y 0.36 curving right to x 0.36 at y 0.22 and back to the stem at the baseline, with a hollow inside (outer and inner Bézier curves, filled with the even-odd rule).
- ♯: advance 0.50em. Two vertical bars 0.05em wide at x 0.15 and 0.31, from y −0.10 to 0.78, and two parallelogram bars 0.11em thick from x 0.04 to 0.44, rising 0.08em left to right, centred at y 0.25 and 0.50.
- At 7–15pt they must read as the glyphs; the builder may refine the curves, keeping the advances.
- Each glyph is wrapped in `/Span << /ActualText <FEFF266D> >> BDC … EMC` (♯: `<FEFF266F>`), so copying or extracting the text gives "♭3", not "3". Inside that span the existing `/NmFlat BMC … EMC` / `/NmSharp BMC … EMC` tags stay, for tests.

**Board block (both boards).** Horizontal, nut on the left, string 1 on top (like the wide layout). Local coordinates from the block's top-left:
- **(critic, v5: boards enlarged to fill the page.)** String-name column 28 wide. One pill per string: 24 × 18, corner radius 4, at x 0, centred on the string, with the peg spelling (`PC_PEG`, D10) in Helvetica-Bold 9, centred.
- Board face from x 28 to W, height `B = 6 × 32 = 192` (string spacing S = 32; string n's centre at y `(n − 0.5) × 32`, string 1 on top). Face `#f1f5f9`, outline 0.75pt `#94a3b8`.
- Open-string column: x 28–60 (O = 32), `#ffffff`. Nut: x 60–65, `#334155`.
- Frets: `F = W − 69` (651 Letter, 700.89 A4). Wire n at `x = 65 + pos(n) × F` with the **blend** spacing from §7 always (the page is wide enough: the narrowest space, fret 15, is 0.0549 × F ≈ 35.7pt ≥ m + 6 = 28). Wires 1.2pt `#94a3b8`. 4pt end pad after wire 15.
- Strings: full length from x 28 to W, `#64748b`, widths 0.5 / 0.65 / 0.8 / 1.0 / 1.2 / 1.4pt for strings 1–6.
- Inlays: `#cbd5e1` dots, radius 3.5, centred in their fret space: single at 3, 5, 7, 9, 15 (between strings 3 and 4), double at 12 (between strings 2–3 and 4–5).
- Markers: size m = 22, at the fret-space centre (fret 0: the open column's centre, x 44). Label Helvetica-Bold 11, or 9.5 for labels of 3+ characters (♭ and ♯ count as one). Baseline at the marker's centre + 0.35 × font size. Markers are drawn in slot order (string 6 to 1, then fret 0 to 15, as `updateMarkers` indexes them). Each is wrapped in `/NmNote BMC … EMC` or `/NmRoot BMC … EMC`, the whole board in `/NmBoard BMC … EMC`.
- Fret numbers 0–15 centred under each fret space, baseline at y 206 (B + 14): Helvetica 8.5 `#475569`, frets 3, 5, 7, 9, 12, 15 in Helvetica-Bold 8.5 `#0f172a`.
- Block height 212. The notes come from `spellScale` and the per-string pitch classes (the same note math as `updateMarkers`), so the board shows exactly the slots that are `.on` on screen, with the same labels, **ignoring any sweep veil** (D56). **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.

**Page 1** (y positions are baselines unless stated):
- Logo: the header SVG's shapes (wood tile, nut, wires, strings, mint dot, violet square) redrawn as vectors at 24 × 24, at (0, 0). Rounded corners use four Bézier arcs (κ = 0.5523).
- "Neckmap", Helvetica-Bold 18 `#0f172a`, x 32, y 18.
- Key · scale, Helvetica-Bold 15 `#0f172a`, x 0, y 46: "A · Minor pentatonic".
- Tuning, Helvetica 10.5 `#475569`, x 0, y 63: "Tuning: Standard — E A D G B E (string 6 to 1)". When the name equals the notes (D40): "Tuning: G A D G A E (string 6 to 1)". Custom: "Tuning: Custom — " plus the peg spelling.
- Right-aligned at x W, y 63, Helvetica 9 `#475569`: "Labels: Notes · Spelling: Auto" (or "Sharps" / "Flats").
- Hairline 0.75pt `#cbd5e1` at y 74, across W.
- Caption, Helvetica-Bold 8 `#6d28d9`, character spacing 0.8, y 94: the board's label mode in capitals ("NOTES", "INTERVALS" or "DEGREES").
- Board block, top at y 102 (fret numbers at y 308, block bottom 314).
- Caption "SCALE NOTES", y 350.
- Chips: one per scale tone, left to right, centres at x `14 + 44 × i`, marker centre y 378. Marker 28pt (root square or note circle, as on the board) with the note name in Helvetica-Bold 12. The interval below it, Helvetica 10.5 `#475569`, centred, y 408 (with vector ♭/♯). With eight tones (the most) the last chip's centre is at x 322 and its right edge at x 336.
- Legend, right-aligned to x W, centred on y 378: a 14pt root square, "Root" (Helvetica 10 `#0f172a`), 16pt gap, a 14pt note circle, "Scale note".
- Summary line, Helvetica 12 `#0f172a`, x 0, y 446: the note names, then " · ", then the formula, e.g. "A C D E G · 1 ♭3 4 5 ♭7".
- Space left above the footer: about 75pt on A4 and 92pt on Letter (the first v5 draft left about 135pt).
- Footer at y `Hc − 2`: left "Made with Neckmap · 18 Dec 2026" and right-aligned "Page 1 of 2", Helvetica 8 `#64748b`. The date is "D Mon YYYY" from a fixed English month table (not `toLocaleDateString`), so it is deterministic and WinAnsi-safe.

**Page 2:**
- Compact header: the logo at 16 × 16 at (0, 0); "Neckmap", Helvetica-Bold 12 `#0f172a`, x 22, y 12; then, 12pt after it, Helvetica 10.5 `#475569`: "A · Minor pentatonic · Standard".
- Hairline at y 24.
- Caption (the second board's mode, D45) at y 44; board block top at y 52 (fret numbers at y 258, block bottom 264).
- Caption "POSITIONS" at y 292.
- Position boxes: top at y 302; five boxes, 12pt apart, each `bw = (W − 48) / 5` wide (134.4 Letter, 144.38 A4). If there are fewer than five positions, the boxes keep that width and sit from the left.
- Footer as page 1, "Page 2 of 2".

**Position windows (D46).** `positionWindows(state)` is pure and returns `[{ n, anchorToken, lo, hi }]`:
1. `tones` = the scale's spelled tones; `semis(t)` = the tone's interval above the root in semitones (0–11). `P = min(5, tones.length)`.
2. `r` = the lowest fret 0–11 on string 6 whose pitch class is the root's.
3. For k = 0…P−1: rank the tones not yet used by distance of `semis` from `12k / P` (a tie goes to the smaller `semis`). For each in turn: anchor fret `a = r + semis`; if `a + 3 > 15`, `a −= 12`; window `lo = max(0, a − 1)`, `hi = a + 3`. Take the first tone whose `lo` differs from every earlier window's `lo`. Position n = k + 1.
4. **Why "differs", not "at least 2 frets apart" (critic, v5):** the stricter test fails to find five windows for 55 of the 228 combinations (12 root frets on string 6 × 19 scales), for example E major pentatonic. Requiring a distinct `lo` finds five for all 228 (checked by script). In 77 of them two windows start one fret apart, which is normal for 7-note scales.

Results in Standard tuning (checked by script):

| Scale | Windows, positions 1–5 |
|---|---|
| A minor pentatonic | 4–8, 7–11, 9–13, 11–15, 2–6 (the five classic boxes) |
| E minor pentatonic | 0–3, 2–6, 4–8, 6–10, 9–13 |
| A blues | same as A minor pentatonic, with ♭5 inside the boxes |
| A major (Ionian) | 4–8, 6–10, 9–13, 11–15, 1–5 |
| E Phrygian dominant | 0–3, 3–7, 4–8, 6–10, 9–13 (♭2's window would repeat 0–3, so the next-nearest tone, 3, is used) |

Anchor intervals for every scale: pentatonic, blues and major blues anchor on their pentatonic tones (major blues: 1 2 3 5 6). The 7-note modes anchor on 1, 2 or ♭2/♭3, 4 or ♯4, 5 and 6 or ♭7. Harmonic minor, Hungarian minor and harmonic major anchor their fifth window on 7 (one fret below the next octave's root): correct by the rule, and the windows still differ. In other tunings the windows follow the same rule on string 6 and show whatever the tuning puts there.

**Position box drawing** (local to the box's top-left):
- "Position 1", Helvetica-Bold 10 `#0f172a`, y 10; right-aligned "frets 4–8" (en dash), Helvetica 8.5 `#475569`, y 10.
- Diagram from y 18, 6 strings at 19pt spacing (114 tall), string 1 on top, same board colours, string widths × 0.8.
- If `lo = 0`: an open column 20 wide, a 3pt nut, then frets 1…hi. Otherwise a 0.9pt wire on the left edge and frets lo…hi. The cells share the remaining width equally.
- Small inlays (radius 3) where the window includes 3, 5, 7, 9, 12 or 15.
- Every scale note with lo ≤ fret ≤ hi, on every string, as a 17pt marker (root square, radius 3.7, or note circle), label in the app's current label mode, Helvetica-Bold 9 (8 for 3+ characters). Wrapped in `/NmNote` / `/NmRoot` marked content; each box in `/NmBox BMC … EMC`.
- Fret numbers under each cell at y 143, Helvetica 8 `#475569` (bold `#0f172a` for 3, 5, 7, 9, 12, 15). Box height 148 (bottom at page y 450), leaving about 71pt above the footer on A4 and 88pt on Letter.

**File structure.** `%PDF-1.4`, then a binary comment line: `%` followed by the four **bytes** `0xE2 0xE3 0xCF 0xD3` (one character each in the byte string, not UTF-8-encoded text). Objects: 1 Catalog, 2 Pages (`/Count 2`), 3 `/F1`, 4 `/F2`, 5 page 1, 6 its content stream, 7 page 2, 8 its content stream, 9 Info (`/Title` "Neckmap · A Minor pentatonic · Standard", **written as a UTF-16BE hex string with a byte-order mark**, `<FEFF…>`, so every character survives whatever its encoding; `/Creator` and `/Producer` "Neckmap", `/CreationDate` from the `date` argument in local time, `D:YYYYMMDDHHmmSS`). Each page has `/MediaBox`, `/Resources << /Font << /F1 3 0 R /F2 4 0 R >> >>` and `/Contents`. Streams are uncompressed with exact `/Length`. A classic `xref` table (one 20-byte entry per object, offsets in bytes), a `trailer` with `/Size 10 /Root 1 0 R /Info 9 0 R`, `startxref`, `%%EOF` and a final newline. Numbers are written with at most 2 decimals, trailing zeros and "-0" removed. The output is built as a string of byte-sized characters and turned into a `Uint8Array`. Expected size 40–100 KB; the limit is 150 KB.

## 7b. Fret sweep (v5, D49–D57) — retired in v5.1 (D58)

**Retired in v5.1 (user: "trying to be too much all at once"); kept for the record.**


**Runtime state** (not persisted, D53): `app.sweep = { status: 'stopped' | 'counting' | 'playing' | 'paused', step, nextAt, timer, ctx, live }`.

**Sequences** (fret of each step) and the reveal test:

| Direction | Steps | Revealed frets at the step's fret c |
|---|---|---|
| Up | 0, 1, …, 15 | f ≤ c |
| Down | 15, 14, …, 0 | f ≥ c |
| Up & down | 0, 1, …, 15, 14, …, 0 (31 steps); when looping, the seam's repeated 0 is skipped (period 30) | f ≤ c |

- While Stopped every fret is revealed and the band is hidden. In every other status (counting, playing, paused) the veil and band follow the current step.
- Step duration `d = sweepBeats × 60 / sweepBpm` seconds (defaults: 2 beats at 60 BPM = 2s per fret, 32s for one Up pass).
- Loop on: after the last step comes step 0. Loop off: when the last step's time is up, status becomes Stopped, all notes show, and the live region says "Fret sweep finished".

**Transport.**
- **Play** from Stopped: step 0. Click off → step 0 is applied at once (synchronously in the handler) and step 1 follows after d. Click on and Count-in on → `counting`: step 0's veil and band show at once, four count-in clicks sound at `t0 + i × 60/bpm` (i = 0…3, `t0` = now + 0.1s, the first accented), and step 0's own timing starts at `t0 + 4 × 60/bpm`. Click on and Count-in off → like click off, with step 0's first click at once.
- **Pause** (playing or counting) → `paused`, keeping step, veil and band. **Play** from paused resumes at the same step with a fresh full step duration and no count-in.
- **Stop** → Stopped from any status: all notes show, band hidden, step reset.
- When a step starts, its boundary and its beat times are fixed. Tempo or beats changes apply from the next step boundary; beats already fixed in the current step keep their times. A direction change while not stopped restarts at the new direction's step 0 (no count-in). Loop and click changes apply at once.

**Scheduler (D51, critic v5).** Two parts on one `performance.now()` time base:
- **Visual steps:** one `setTimeout` aimed at the next step's due time (`due − performance.now()`). When it fires it applies the step through `render('sweep')`, fixes the next step's boundary and beat times, and sets the next timeout. A late timer never skips a step: it applies the due step and aims the next one at its own planned time.
- **Clicks only:** a `setTimeout` tick every 25ms (running only while the click is on) schedules every beat due within the next 100ms. Clicks are scheduled with `osc.start(ctxTime)` where `ctxTime = t + (ctx.currentTime − performance.now() / 1000)`, re-measured every tick. One click per beat; the first beat of each step (and the first count-in beat) is accented. Click sound: an oscillator (accent 1600 Hz, other beats 1000 Hz) into a gain that rises to 0.4 in 2ms and decays exponentially to 0.001 by 45ms, stopped at 50ms.

**Render path (D52).**
- `render(changed)`: a sweep step calls `render('sweep')`, which runs layout, `ensureBoard`, `updateMarkers` and the band, and skips `renderStrip`, `syncControls` and the summary texts. Any other change calls `render()` (full). Still one function, one path. `syncControls` skips the element that is `document.activeElement` (critic, v5).
- `render()` gets the reveal test from `app.sweep` and passes it to `updateMarkers(g, notes, labels, reveal)`. A slot's cache key includes its veil state, so only slots that change are touched.
- `updateMarkers` keeps `.on` for scale notes and toggles `.veiled` on those the reveal test hides.
- CSS: `.slot.veiled .mk` takes the same off state as an off slot (opacity 0, scale .6, then `visibility: hidden`), with the same 180ms transition, `0s` under reduced motion.
- `#sweep-band`: one `<rect>` in `#layer-sweep`, created by `boardSvg` with the board. Per step, `render()` sets its `x`/`y`/`width`/`height` to the current fret's space (fret 0: the open column) across all six strings, inset 1px, `rx` 3. It is `display: none` while Stopped. It snaps with no transition. Fill `var(--sweep-band)`, 1px stroke `var(--sweep-edge)`.
- New tokens, the same in both themes because the board is rosewood in both: `--sweep-band: rgba(196,181,253,.24)` and `--sweep-edge: rgba(237,233,254,.70)`. The band sits under the markers, so marker contrast (AC11, AC40) is unchanged; it covers no text.
- `saveState()` skips the `localStorage` write when the JSON equals the last one written, so steps don't rewrite storage.

**Controls (D50, D54).**
- **Header:** `button#sweepPlay`, 44×44, a play triangle or pause bars (SVG). Accessible name "Play fret sweep" / "Pause fret sweep", plus `title`. While not stopped it uses `--accent` / `--on-accent` so its state is visible.
- **Card:** `<fieldset id="sweepField">` with legend "Fret sweep", in this DOM order:
  1. `button#sweepStop`: a square icon and "Stop". Disabled while Stopped.
  2. Tempo: a "−" button (`aria-label="Slower"`), `<input type="number" id="sweepBpm" min="40" max="200" step="1" inputmode="numeric">` with `<label for="sweepBpm">Tempo (BPM)</label>`, and a "+" button (`aria-label="Faster"`). The buttons change it by 5. A typed value commits on `change`, is rounded and clamped to 40–200, and anything non-numeric restores the previous value.
  3. `<select id="sweepBeats">` "Beats per fret": 1, 2, 4.
  4. `<select id="sweepDir">` "Direction": Up, Down, Up & down.
  5. `<label><input type="checkbox" id="sweepLoop"> Loop</label>`.
  6. `<label><input type="checkbox" id="sweepCountIn"> Count-in</label>` (default on; disabled while Click is off, with the label text "Count-in (needs Click)").
  7. `<label><input type="checkbox" id="sweepClick"> Click</label>`, with the hint "Silent mode on iPhone mutes the click." (14px, `--muted`), linked by `aria-describedby`. If `AudioContext` is missing, the checkbox is disabled and the hint reads "Click sound isn't available in this browser."
- Every control is at least 44px tall, text ≥ 16px, checkboxes use `accent-color: var(--accent)`. The fieldset spans the full card width in every layout and wraps its rows.
- **Portrait header (D50, proposed):** `[logo] [Neckmap] [Play] [Settings toggle]`. Below 420px wide the word "Neckmap" is visually hidden (`.vh`), so the toggle is about 245px wide at 360. The header stays one row, so the fit (D34) is unchanged.
- **Live region:** `<div id="sweepLive" class="vh" aria-live="polite">`, written only on: play ("Fret sweep playing"), pause ("Paused at fret N"), stop ("Fret sweep stopped, all notes shown") and the end of a non-looping pass ("Fret sweep finished").
- **Space:** see D54. It calls `preventDefault()` so the page doesn't scroll.
- **Page hidden:** `visibilitychange` to hidden pauses a running or counting sweep (D55).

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
5. **v5:** 11 more alternate tunings (41 in all). (S)
6. **v5:** a clean, offline PDF sheet with both boards, scale notes and formula, and five position boxes. (M)
7. **v5:** fret sweep play-along with an optional metronome click. (M)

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
| 13 | Quiz / ear-training mode. **v5:** see D57's "recall quiz" | M |
| 14 | Fret-range setting (12 / 15 / 24) | S |
| 15 | **Ebony fingerboard** (a wood option, or for the dark theme). Marker contrast must be re-checked against it | S |
| 16 | Other instruments (7-string, bass, ukulele) | M |
| 17 | Export the board as PNG/SVG. **v5:** PDF export is built (§7a); PNG/SVG stays in the backlog | S |
| 18 | **Bottom-sheet pickers on phones** for Tuning, Key and Scale. Specified in the v3 draft, then dropped when the user kept native dropdowns. **Needs a CLAUDE.md rule change** (it currently requires real `<select>`s) | M |
| 19 | **Later (v5, D57):** position steps for the sweep | S |
| 20 | **Later (v5, D57):** follow the dot (one note at a time, in scale order) | M |
| 21 | **Later (v5, D57):** recall quiz (tap where the named note is) | M |
| 22 | **Later (v5, D57):** ghost outlines for veiled notes (a sweep option) | S |
| 23 | **Later (v5, D57):** blank practice page in the PDF (empty board and position boxes) | S |

## 10. Acceptance criteria

Unless a test says otherwise, it starts from the D15 defaults (Standard, A, Minor pentatonic, Notes, Auto, System) with `localStorage` cleared. "String n fret f" uses the terms in §4.

**Structure and quality**
1. Offline structure check: the source contains `<!DOCTYPE` exactly once. `document.querySelectorAll('html').length`, `'head'` and `'body'` are each 1. The viewport meta includes `viewport-fit=cover`. `<title>` is "Neckmap".
2. No console errors or warnings on load or during any interaction in this checklist (Playwright, Chromium and WebKit). **v5:** including export, a cancelled share and a sweep with the click on. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
3. Loads and works from `file://` with the network turned off.
4. The script has one mutable `app` object. Data tables are top-level `const`s. All rendering goes through one `render()`.

**Layout and orientation**
5. At 360×640, 390×844, 844×390, 640×360, 768×1024 and 1440×900: `document.documentElement.scrollWidth <= innerWidth`, and all 16 fret positions (0–15) of all 6 strings are on screen or inside the board's own scroll container.
6. At 360×640 and 390×844: the nut is at the top, string 6 is leftmost, and the tuning selects sit above the nut in string 6 → string 1 order.
7. At 844×390, 640×360, 768×1024 and 1440×900: the nut is on the left, string 1 is at the top, and the fret numbers sit below the board.
8. At every size, no text element has a rotation in its computed transform chain.
9. At 844×390 and 640×360 with the controls collapsed: the summary bar plus the whole board are visible with no vertical scroll. At 844×390 only, nothing is hidden under a simulated 47px side safe-area inset (640×360 phones have no notch; applying the inset there would force the narrow-fret horizontal-scroll fallback).

**Readability and accessibility**
10. Every select, button and toggle is at least 44×44 CSS px (**v5:** including `#sweepPlay`, `#exportPdf`, the sweep fieldset's buttons and checkbox labels, and `#sweepBpm`). Every `<select>` has a computed font-size of at least 16px. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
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
20. A console unit check confirms all 30 presets' pitch classes match §6, and that groups and counts are 6/6/7/4/4/3. **v5:** 41 presets, groups 6/6/7/4/4/3/11 (AC77, AC80).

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
35. After a reload, the key, scale, tuning (preset or per-string custom), label mode, spelling override and theme are restored. **v4:** the portrait `controlsOpen` setting is restored too (AC65). **v5:** the five sweep settings are restored too; play state is not (AC105). **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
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

42. The `<svg>` contains exactly one `#layer-board` and one `#layer-markers`. **v5:** and exactly one `#layer-sweep` between them, holding only `#sweep-band` (D52). `#layer-markers` contains exactly 96 `.slot` elements with unique (`data-string` 1–6, `data-fret` 0–15) pairs. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
43. **No full rebuild.** Standard, A, Minor pentatonic at 390×844 and 1440×900. Hold references to the `<svg>`, `#layer-board` and all 96 slots, and attach a MutationObserver (subtree) to `#layer-board`. Then change, one at a time: key A → C, scale → Dorian, preset → Drop D, peg string 1 → D, labels → Intervals, spelling → ♭, theme → Dark. After each change, every reference is identical (`===`) and the observer has recorded zero mutations. This holds even when the scale strip changes height, because the ResizeObserver reacts only to width (§7). **v5:** the same holds for 20 sweep steps and for an export (AC95, AC102); the band's attribute changes are in `#layer-sweep`, not `#layer-board`.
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

64. **Toggle semantics.** (**v5:** the toggle is narrower because `#sweepPlay` shares the row; AC98 sets its minimum width.) **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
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

**More alternate tunings (v5)**

Unless a test says otherwise, v5 tests start from the D15 defaults with `localStorage` cleared, in Chromium.

77. **Menu.** `#presetSelect` has 41 preset options (plus "Custom" only while unmatched) in 7 optgroups, the last labelled "More alternate". Its 11 options, in order, read exactly: "F# F# F# F# E B", "G G D D D# D", "G A B D E G", "A F# E F# E B", "E G D G E D", "F A D G B E", "D A E A A D", "F# A E G A E", "F# A E G# A E", "E A D G A D", "G A D G A E" (no " — " suffix, D40). No option text contains a Cyrillic character. "DADGAD" appears in exactly one option.
78. **Data.** A console check confirms each new preset's `notes` equals the §6 table exactly (octaves included) and that every string's note is the one closest to its standard pitch (D39). Choosing "G G D D D# D" sets the pegs to G G D D Eb D (string 6 → 1); choosing "F# A E G# A E" sets F# A E Ab A E. With key A and Minor pentatonic, "D A E A A D" shows A at string 2 fret 0 and string 3 fret 0.
79. **Matching.** From Standard, set string 6 to F: the preset reads "F A D G B E". From DADGAD, set string 6 to E: "E A D G A D". From DADGAD, set string 6 to G: "Custom"; then string 1 to E: "G A D G A E". From "F# A E G A E", set string 3 to Ab: "F# A E G# A E".
80. **Uniqueness.** All 41 presets have distinct pitch-class sets; `selfTest()` asserts 41 and groups 6/6/7/4/4/3/11 and logs nothing.
81. **Persistence and summary.** Choose "F# A E G# A E", reload: it is still selected. At 390×844 the Settings toggle's line 2 reads "F# A E G# A E"; at 844×390 the summary bar contains it.
82. **Fit.** At 360×640 with the card expanded, choosing "F# F# F# F# E B" causes no horizontal overflow (AC5), the toggle's line 2 stays one line with an ellipsis if needed, and the toggle's height is unchanged.

**PDF export (v5)**

"The PDF" is the file from a Playwright `download` event, or `buildPdf(app.state, { date: new Date(2026, 11, 18, 9, 30), paper })` called in the page. Parsing uses pypdf (`strict=True`), `pdftotext -layout` and `pdftoppm`, all present in the build environment.

83. **Button.** `button#exportPdf` is inside `#controls`, has the visible text "Export PDF" and an `aria-hidden` icon, is ≥ 44px tall, and is reachable by Tab at 1440×900, at 390×844 with the card expanded, and at 844×390 with the panel open.
84. **Download and name.** At 1440×900, clicking it fires one download (synchronously in the click, no status link) whose `suggestedFilename` is `neckmap-a-minor-pentatonic-standard.pdf`. C#, Natural minor (Aeolian), Drop C# gives `neckmap-c-sharp-natural-minor-aeolian-drop-c-sharp.pdf`. Bb, Major (Ionian), "F# A E G# A E" gives `neckmap-b-flat-major-ionian-f-sharp-a-e-g-sharp-a-e.pdf`. A custom tuning ends in `-custom.pdf`. Eb, Minor pentatonic, Eb Standard gives `neckmap-e-flat-minor-pentatonic-eb-standard.pdf`.
85. **Structure.**
    - The bytes start with `%PDF-1.4\n`, the second line is exactly the 6 bytes `25 E2 E3 CF D3 0A`, everything after it is 7-bit ASCII, and the file ends with `%%EOF\n`.
    - Each xref entry's offset points at `N 0 obj`, `startxref` points at `xref`, and each stream's `/Length` equals its byte count.
    - pypdf opens it with `strict=True` and no warnings; it has exactly 2 pages.
    - With `locale: 'en-US'` (and a bare `en`) every `/MediaBox` is `[0 0 792 612]`; with `de-DE` and `en-GB` it is `[0 0 841.89 595.28]`.
    - The file is ≤ 150 KB.
86. **Fonts.** The only font resources are `/Helvetica` and `/Helvetica-Bold`, `/Type1`, `/WinAnsiEncoding`, with no `/FontDescriptor` or `/FontFile*`. No `/Filter` appears anywhere.
87. **Text.** `pdftotext` of page 1 contains "Neckmap", "A · Minor pentatonic", "Tuning: Standard — E A D G B E", "Labels: Notes", "SCALE NOTES", "A C D E G", "Made with Neckmap · 18 Dec 2026" and "Page 1 of 2". Page 2 contains "INTERVALS", "POSITIONS", "Position 1" through "Position 5", "frets 4–8" and "Page 2 of 2". The Info `/Title` is written as `<FEFF…>` hex in the raw bytes, pypdf decodes it to "Neckmap · A Minor pentatonic · Standard", and `/CreationDate` starts `D:20261218`.
88. **Board 1 equals the screen.** For the defaults, and again for D, Harmonic minor, Drop D, ♭ spelling, Degrees: page 1's `/NmBoard` holds as many `/NmNote` plus `/NmRoot` sequences as there are `.slot.on` on screen, and as many `/NmRoot` as `.slot.on.root`. The label strings drawn inside them, in board order, equal the slots' `text` contents (with ♭/♯ matched to `/NmFlat` / `/NmSharp` sequences).
89. **Board 2 label mode (D45).** In Notes and Degrees mode, page 2's caption is "INTERVALS" and its minor-pentatonic board contains `/NmFlat` sequences. In Intervals mode, page 1's caption is "INTERVALS" and page 2's is "NOTES".
90. **Positions (D46).**
    - `positionWindows` gives, in Standard tuning: A minor pentatonic 4–8, 7–11, 9–13, 11–15, 2–6; E minor pentatonic 0–3, 2–6, 4–8, 6–10, 9–13; A major 4–8, 6–10, 9–13, 11–15, 1–5; E Phrygian dominant 0–3, 3–7, 4–8, 6–10, 9–13.
    - **Exhaustive (critic, v5):** for all 17 keys × 19 scales × string 6 tuned to each of the 12 pitch classes (the other strings Standard), it returns exactly 5 windows with 5 distinct `lo`, each 4 or 5 frets wide (`hi − lo` = 3 or 4), all within 0–15, and each window's anchor tone is used once.
    - In the PDF, A minor pentatonic Position 1 draws exactly 12 markers: string 6 frets 5, 8; string 5 frets 5, 7; string 4 frets 5, 7; string 3 frets 5, 7; string 2 frets 5, 8; string 1 frets 5, 8; the three roots are `/NmRoot`: string 6 fret 5, string 4 fret 7 and string 1 fret 5 (**v5 build:** corrected; string 4 fret 5 is G). Position 5 (frets 2–6) has no open column; E minor pentatonic Position 1 (frets 0–3) has one.
91. **Deterministic.** `buildPdf` with a fixed state, date and paper returns identical bytes at 390×844 and 1440×900, in Light and Dark, and while a sweep is paused at fret 3 (D56). Two calls in a row are identical. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
92. **Looks right (render check).** `pdftoppm -r 100` renders both pages of the default PDF without errors. On page 1: the page corners are white; a pixel at the horizontal centre of the root marker at string 6 fret 5, 5pt below its top edge (clear of the label), is within 10 per channel of `#7c3aed`; the same point on the note marker at string 6 fret 8 is within 10 of `#6ee7b7`; the board face is within 6 of `#f1f5f9`; less than 25% of page 1's pixels are visibly inked (any channel below 230; **v5 build:** the pale board face alone covers about 27% of the page, so plain "non-white" could not hold, D-B28). Rendered at 300 dpi, the ♭ in "♭3" on the chips fits inside the 10.5pt line height and does not overlap the digit. Page 1's lowest non-white pixel above the footer is within 100pt of the footer, and so is page 2's (no large empty band).
93. **Palette.** Every `rg` / `RG` colour in both content streams is one of the §7a palette colours (the rosewood board colours and the gloss gradients never appear).
94. **Speed.** At 1440×900, `buildPdf` for Diminished (W-H) (the most markers) takes ≤ 150ms (median of 5 runs) in Chromium.
95. **No side effects.** Export at 1440×900 and at 390×844 (card expanded) leaves the `localStorage` string, `scrollY`, the `<svg>`, `#layer-board` and all 96 slot nodes identical (`===`), and focus on `#exportPdf`. A MutationObserver on `#layer-board` records nothing. During a playing sweep, export does not change `app.sweep.status`. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
96. **Phone path (stubbed).**
    - **iPhone:** Playwright's iPhone device (iPhone user agent, `hasTouch`, `isMobile`), with `navigator.canShare` stubbed → true and `navigator.share` stubbed to record its argument and resolve. Clicking Export calls `share` once; its argument has exactly one key, `files`, holding one `File` named as in AC84 with type `application/pdf`. No download happens.
    - **iPad (desktop-class UA):** `navigator.platform` stubbed to `MacIntel` and `maxTouchPoints` to 5 → `share` is called as above.
    - `share` rejecting with `AbortError` → no download, no status link, no console error. Rejecting with `NotAllowedError` → no automatic download; `#exportStatus` shows a "Download PDF" link whose `download` attribute is the AC84 name; clicking it fires one download.
    - With `navigator.canShare` undefined on the iPhone device → one download.
    - **Android:** Playwright's Pixel device (Android UA, touch, coarse pointer) with `canShare` and `share` stubbed as above → one download; `share` is not called.
    - At 1440×900 (fine pointer, desktop UA) with `canShare` stubbed true → one download; `share` is not called.
97. **Encoding.** A console check encodes every key, scale name, tuning name, label-mode and spelling word, and the footer through the WinAnsi encoder: none produces "?". The formula line for Minor pentatonic holds 2 `/NmFlat` sequences, each inside a `/Span << /ActualText <FEFF266D> >>` sequence; for Lydian 1 `/NmSharp` inside `<FEFF266F>`. `pdftotext` of page 1's summary line contains "♭3" (or "b3").
    - **Widths (critic, v5):** for every string the PDF draws in the default sheet and for all 19 scale names and 41 tuning names, the app's computed width in Helvetica and Helvetica-Bold at 10pt equals reportlab's `pdfmetrics.stringWidth` within 0.01pt (computed in Python and compared with the page's result).

**Fret sweep (v5)**

Timing tests install Playwright's fake clock (`page.clock.install()`) before load and advance it with `page.clock.runFor()`. "Revealed" = the frets of `.slot.on:not(.veiled)`. **Every time below is a step boundary; each check samples at that time + 50ms** (critic, v5), e.g. "after 2s" means `runFor(2050)` from Play, so a timer firing at its due time is never caught mid-step.

98. **[Retired in v5.1, D58]** **Controls and layout.**
    - `#sweepPlay` is in the header at 1440×900 and 390×844, and in the 44px bar at 844×390 and 640×360; it is 44×44, named "Play fret sweep".
    - `#sweepField` is in `#controls` with legend "Fret sweep" and, in order, Stop, Slower, `#sweepBpm` (min 40, max 200), Faster, `#sweepBeats` (1, 2, 4), `#sweepDir` (Up, Down, Up & down), Loop, Count-in and Click, each labelled; all ≥ 44px tall with ≥ 16px text. Count-in is checked by default and disabled while Click is off.
    - **Short bar (critic, v5):** at 640×360 and 844×390 with Open G sus4 (DGDGCD) and Melodic minor (ascending), the bar is still exactly 44px tall, the summary text ellipsizes (`scrollWidth > clientWidth`, one line), the bar has no horizontal overflow, and `#sweepPlay` and the theme toggle are fully inside the viewport.
    - Portrait at 360×640 and 390×844: the header is one row, the Settings toggle is ≥ 200px wide while the sweep is stopped (about 179px at 360 while Play and Stop both show, D-B25), and at 360 "Neckmap" is visually hidden but still the `<h1>`'s text.
    - AC70's measured values are unchanged (m 28 at 390×664; 32 at 390×750 and 430×740), and AC9 and AC50 still pass.
99. **[Retired in v5.1, D58]** **Up, loop, click off (defaults: 60 BPM, 2 beats).** Press Play. At once: revealed = {0}, `#sweep-band` is displayed over fret 0, `#sweepPlay` is named "Pause fret sweep". After `runFor(2000)`: revealed = {0, 1}. After a further `runFor(28000)` (30s): revealed = 0–15, band at fret 15. After `runFor(2000)`: revealed = {0} again. Every `.slot.on` stays `.on` throughout.
100. **[Retired in v5.1, D58]** **Down and Up & down.** Down: at once revealed = {15}; after 2s, {14, 15}; after 30s, 0–15. Up & down: after 30s revealed = 0–15 (fret 15); after 32s, 0–14; after 60s, {0} (fret 0, the seam); after 62s, {0, 1} (no repeated 0 step).
101. **[Retired in v5.1, D58]** **Pause, resume, stop, end.**
    - Pause at fret 5 (after 10s): `runFor(10000)` leaves revealed = 0–5 and the band at 5; the live region reads "Paused at fret 5". Play: revealed = 0–5 still; 2s later, 0–6.
    - Stop: every `.slot.on` is unveiled, the band is hidden, the button is named "Play fret sweep", `#sweepStop` is disabled, and the live region reads "Fret sweep stopped, all notes shown".
    - Loop off, Up: after 32s the status is stopped, all notes show, and the live region reads "Fret sweep finished".
    - The live region changes only at these events: over 10 steps of playing it records 0 mutations.
102. **[Retired in v5.1, D58]** **Changes while playing.**
    - At fret 4, change key A → C, then scale → Dorian, then preset → Drop D: still playing at fret 4; revealed = the new notes on frets 0–4; no `#layer-board` mutation and the `<svg>` is the same node across these changes and 20 steps.
    - At 60 BPM, 1 beat, change the tempo to 120 0.5s into a step: the next step comes at the old boundary (+0.5s), the one after it 0.5s later.
    - **2 beats (critic, v5):** at 60 BPM, 2 beats, click on, change the tempo to 120 0.5s into step 0: step 0's second click still sounds at +1.0s, step 1 starts at the old boundary (+2.0s) with clicks at +2.0s and +2.5s, and step 2 starts at +3.0s.
    - **Focus kept (critic, v5):** while playing, focus `#sweepBpm`, select its text and type "1" (no `change` event yet), then `runFor(2000)`: the field still reads "1" and still has focus. Likewise, with `#keySelect` focused during 3 steps, its value and focus are unchanged, and `syncControls` is not called by those steps (spy).
    - A direction change from Up at fret 6 to Down restarts at fret 15 (revealed = {15}).
    - Resize 390×844 → 844×390 while playing at fret 7: the board is rebuilt once (AC44), revealed = 0–7, and the band covers fret 7's space.
103. **[Retired in v5.1, D58]** **Click scheduling (stubbed audio).** An init script replaces `AudioContext` with a stub whose `currentTime` follows the fake clock and whose oscillators record `start(t)` and `frequency.value`.
    - On load, and with the click off for a whole pass, no `AudioContext` is constructed.
    - With the click on (60 BPM, 2 beats), Play constructs it inside the click handler: four count-in starts 1.0s apart (first at 1600 Hz, then 1000 Hz), then step 0 is applied at count-in start + 4.0s, then one start per second, 1600 Hz on every second one (each step's first beat), each within 1ms of its ideal time.
    - Resuming from pause gives no count-in. With Count-in unchecked and the click on, Play gives no count-in: step 0 and its accented click come at once.
104. **[Retired in v5.1, D58]** **Keyboard and a11y.**
    - With focus on `<body>`, Space toggles Play/Pause and the page doesn't scroll. With focus in `#keySelect` or `#sweepBpm`, on any button other than `#sweepPlay` (e.g. `#settingsToggle`, `#exportPdf`), on a radio (Labels) or on a checkbox (Loop), Space does nothing to the sweep and keeps its native action. With the short-landscape panel open, Space does not toggle it.
    - axe-core reports no serious or critical violations at 1440×900 and 390×844 (card expanded), playing and paused, in both themes.
    - `#sweepLive` has `aria-live="polite"`.
105. **[Retired in v5.1, D58]** **Persistence.**
    - Set tempo 90, beats 4, Down, loop off, click on, count-in off, then reload: all six are restored, and the status is Stopped with every note showing.
    - Saved `{ sweepBpm: 500, sweepBeats: 3, sweepDir: "sideways", sweepLoop: "yes", sweepClick: 1, sweepCountIn: "no" }` loads as 60, 2, Up, true, false, true.
    - Typing "abc" in `#sweepBpm` restores the previous value; typing 250 gives 200; "Faster" at 198 gives 200.
    - No sweep step causes a `localStorage.setItem` call (spy), while a tempo change causes exactly one.
106. **[Retired in v5.1, D58]** **Motion.** Without reduced motion, a slot turning veiled has `.mk` `transition-duration` 180ms (±20) and ends at opacity 0 with `visibility: hidden`. Under `prefers-reduced-motion: reduce`, it is `0s` and the final state is read synchronously after the step. `#sweep-band` has no transition in either case.
107. **[Retired in v5.1, D58]** **Hidden page.** While playing, dispatching `visibilitychange` with `document.visibilityState` stubbed to `hidden` pauses the sweep ("Paused at fret N").
108. **[Retired in v5.1, D58]** **Band.** `--sweep-band` and `--sweep-edge` compute to the §7b values in Light and Dark. The band is displayed only while the status is not stopped, spans exactly the current fret's space across all six strings, and is painted before (under) `#layer-markers`.
109. **Process.** Before-and-after Playwright screenshots at 360×640, 390×844, 844×390, 768×1024 and 1440×900, in Light and Dark, with the sweep paused at fret 7 and the card expanded where it applies; plus `pdftoppm` renders of both PDF pages, Letter and A4, saved in `docs/screenshots/v5-*`.
110. **iPhone device checklist (manual, user).** v5 is verified in **Chromium only** here, as in earlier versions; WebKit stays unverified until the user checks on a real iPhone (Safari):
    - Export PDF opens the share sheet, "Save to Files" saves a file with the AC84 name, and it opens in Files showing two clean landscape pages.
    - Closing the share sheet leaves the app as it was, with no download and no error.
    - With Click on: the count-in and click are heard with the ring/silent switch on ring; with it on silent the click is muted (D55) and the sweep still runs; a playing podcast or backing track keeps playing.
    - Play from the header in portrait and short landscape; Pause; locking the phone pauses the sweep.
    - On a desktop browser, Export downloads the file directly.
111. **Still valid in v5:** AC1–AC50 and AC64–AC76, with the v5 notes added above (AC2, AC10, AC20, AC35, AC42, AC43, AC64). With the sweep stopped, the app looks and behaves exactly as v4 apart from the new header button, the new card fields and the 11 tunings. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.

## 11. Open Questions

**v5: resolved by the user** (all six proposed answers stand):
1. **Narrow portrait header (D50).** Below 420px the word "Neckmap" is hidden; the logo stays.
2. **Paper size (D44).** Automatic from the region: Letter in the US, Canada, Mexico and the Philippines, A4 elsewhere. The PDF is two landscape pages. (Not asked separately; the proposed answer stands.)
3. **Click (D55).** The click follows the iPhone silent switch and mixes with other audio.
4. **Position numbering (D46).** Position 1 is the box at the root. (Not asked separately; the proposed answer stands.)
5. **One-tap Stop.** A 44px Stop button appears in the header next to Play only while the sweep isn't stopped. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
6. **Hidden notes (D49).** Notes are fully hidden until revealed. Ghost outlines stay under Later (D57).

Earlier versions: none blocking. The v2 answers are recorded as D1–D20, the v3 choices as D21–D24, D28 and D29, and the v4 choices as D31, D33, D34 and D35. Native dropdowns stay (D11). D25–D27 and D30 are retired. Decisions marked **(proposed)** stand unless the user objects.

Resolved by the user for v4: the board **stays steady** and never grows when Safari's bars collapse (D37); the theme toggle goes **into the card** in portrait (D32); rotation rebuilds instantly, with no animation (D24).

Resolved by the user for v5: the new tunings form **one new group named by their notes** (D38); the PDF is a **direct download** (share sheet on phones, D42); the PDF holds **scale notes and formula, an intervals board and position boxes** besides the main board (D45); the play-along mode is the **fret sweep** only (D49), with other ideas kept for later (D57). **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.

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

## 15. Build notes (v5)

Built by the single builder (not yet checked by the `reviewer` subagent). In Chromium: v2 checks 34/34, v3 checks 14/14 (AC38–50), v4 checks 14/14 (AC64–76), v5 checks 33/33 (AC77–AC108 plus a no-console-errors check). axe-core finds no violations at 1440×900, 390×844 (card collapsed and expanded), 844×390 and 640×360 (panel open), light and dark, and none serious or critical with the sweep playing or paused (AC104). Test suites updated only where a v5 note changes an AC: AC20 (41 presets, groups 6/6/7/4/4/3/11) and AC42 (`#layer-sweep` between the two layers). Screenshots: `docs/screenshots/v5-compare-*.png` (v4 vs v5, sweep paused at fret 7, light and dark), PDF renders `docs/screenshots/v5-pdf-page1.png` / `-page2.png` (Letter; also `v5-pdf-letter-*` and `v5-pdf-a4-*`), sample file `docs/sample-export.pdf` (81 KB).

- **D-B25 (Stop in the header).** Per the resolved §11.5, `button#sweepStopHdr` (44×44, "Stop fret sweep") sits next to `#sweepPlay` in a `.transport` group and is `hidden` while Stopped; the card keeps `#sweepStop` (disabled while Stopped). After the header Stop, focus moves to Play; after the card Stop, to "Slower" (Play may be inert behind the short-landscape panel). In portrait the header gap is 8px; the toggle is 231px at 360 wide while stopped (with Chromium's 15px scrollbar gutter; about 246px on a phone with overlay scrollbars) and 179px while the Stop button shows.
- **D-B26 (Theme field order in portrait).** D32 put the theme field last in the card; D48 puts Export PDF last. In portrait the theme field is now inserted before the Fret sweep fieldset, so the order is …Spelling, Theme, Fret sweep, Export PDF. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
- **D-B27 (caption spacing).** PDF captions use character spacing **0.6**, not 0.8: at 0.8 `pdftotext` splits the words ("S CA L E NOTES", "P O S IT IONS"), failing AC87. The summary line uses 2pt word spacing (`Tw`), because poppler merges single-letter words at normal spacing ("ACDEG"), even in reportlab's output.
- **D-B28 (AC92 "non-white").** The specified board face alone covers about 27% of page 1, so "less than 25% non-white" is read as "visibly inked": any channel below 230. Measured: 29% of pixels differ from pure white, under 25% are inked.
- **D-B29 (♭/♯ extraction).** Poppler applies `/ActualText` only to text drawn inside the span, so each vector glyph also draws an invisible stand-in character (render mode 3, `Tz`-scaled to the glyph's advance). `pdftotext` now reads "1 ♭3 4 5 ♭7".
- **D-B30 (click timing).** The first click of the next step lies on the already-fixed boundary, so the 25ms tick schedules it ahead like any other beat (otherwise it would be up to one tick late). Clicks scheduled for the future are stopped on Pause, Stop and a direction change. Play schedules its first click before rendering. Measured with the stub: every click within 1ms of its ideal time.
- **D-B31 (sweep render).** `render('sweep')` reuses the last geometry (`app.geo`), so a step can never rebuild the board or apply a pending height change before the D37 debounce. If the layout changed, it falls through to a full render.
- **D-B32 (header bar).** In short landscape only the summary button shrinks (`flex: 1 1 0`); brand, transport and theme toggle are `flex: none`. Without it the theme toggle was pushed 8px off-screen at 640×360 while playing.
- **D-B33 (Export button style).** Full card width, outlined in `--accent` with accent text (fills on hover) rather than a solid accent bar, which dominated the wide card.
- **Spec corrections found while testing:**
  - AC90 says Position 1's roots are at fret 5 on strings 6, 4 and 1. String 4 fret 5 is G; the root on string 4 is **fret 7**. The PDF draws roots at s6 f5, s4 f7, s1 f5, and the test checks that.
  - AC98 asks the short bar's summary to ellipsize at 844×390. With the sweep stopped, "A · Melodic minor (ascending) · Open G sus4 (DGDGCD)" fits there, so nothing is cut. The test accepts "fits, or is truncated with an ellipsis"; it does truncate at 640×360 and at 844×390 while playing.
  - AC105 "typing abc": Chrome's number input won't accept letters, so the test commits an empty value, which is what the field holds then. It restores the previous value.
  - AC99–AC102 "revealed = 0–15": frets 4, 6 and 11 hold no notes in A minor pentatonic, so the tests compare with the frets that hold notes, plus `sweepFret()` where those sets coincide.
- **Reviewer fixes (after the v5 build):**
  - **D-B34.** The click resumes the AudioContext whenever it isn't `running`; iOS reports `interrupted` after a lock, a call or an app switch, and the click would otherwise stay silent until reload.
  - **D-B35.** When the context is not yet running, the count-in starts 350ms ahead instead of 100ms, and the click scheduler waits for the clock to run, so the first count-in beat isn't late or bunched.
  - **D-B36.** A synchronous throw from `navigator.share` now falls back to the "Download PDF" link, like a rejection does.
  - **D-B37.** The Export button's hover fill applies only on devices that hover, so it doesn't stick after a tap on iPhone.
  - **D-B38.** The paper-size check stops at locale extensions, so `de-u-ca-gregory` isn't read as Canada.
  - **D-B39.** A repeated live-region message gets a trailing no-break space so screen readers read it again. The empty export status stays rendered (visually hidden), so its announcement isn't dropped. Space with a link focused follows the link instead of toggling the sweep.
  - **Not changed:** catching up after a long timer stall still plays every step (D51 says "never skips a step"); the BPM keypad on iPhone has no Return key, so a typed tempo commits on blur; `.hint` stays 14px as the spec sets it.
- **Not verified:** WebKit and a real iPhone (AC110). Add to the iPhone checklist: lock the phone, unlock, press Play, and the click is audible: the share sheet and "Save to Files", the silent switch and mixing with other audio, locking the phone. Chromium has no `navigator.share` for files here, so the phone paths are stubbed (AC96). The reviewer pass is still to run.

### v5.1: fret sweep removed (D58)

- Removed as listed in D58. `index.html` shrank from about 2,370 to about 1,950 lines.
- **Tests (Chromium):** v2 34/34, v3 14/14 (AC42 now checks that no sweep layer, band or veiled class exists), v4 14/14, v5 AC77–AC97 plus the no-console-errors check 22/22 (AC91 and AC95 lost their sweep steps; AC98–AC108 are retired). axe-core finds no violations at 1440×900, 390×844 (card collapsed and expanded), 844×390 and 640×360, light and dark.
- **Screenshots:** `docs/screenshots/v5.1-compare-phone.png` and `v5.1-compare-landscape-desktop.png` (with the sweep vs. without).
- The iPhone checklist keeps only the PDF items: the share sheet, Save to Files and the download.
