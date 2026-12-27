# SPEC: Stringshift (guitar scale visualizer, v6.6; formerly "Neckmap")

Status: **v7 (apple-design craft) built on branch `claude/apple-design-retool`; awaiting the user's look on device.** The user asked to retool the UI with the installed `apple-design` skill and chose "Apple craft, keep the look": the luthier style, wood neck, brass and layout stay, and the skill's motion, material, typography and accessibility rules are applied (D109). A lean pass at the user's request: no screenshots, no spec/critic subagents.

Previous status: v6.7 built (on `claude/sweet-cannon-a2gong`).

Previous status: v6.6 built and reviewed.

v6.5 built and reviewed. v6.5 gives the layout breathing room, at the user's request ("The UI feels very crammed … add a border with a slight bit of breathing room around the fret board? Same with the 'Stringshift' logo and the button revealing the menu … I don't want to fill the screen 98-100% as it is right now"). From the mockup `docs/screenshots/room-options.png` the user chose **"Soft"** and **"Keep 15 frets on screen"** (D92–D99): wider page margins (14–18px), a roomier header (10px top and bottom, below any safe-area inset), the board in a padded card with 10px corners and a faint shadow in every layout that has room for it (landscape from 700px wide, at no extra height), a 1160px column on desktop, and a portrait fit that subtracts the new space exactly (read from the computed styles, not hard-coded), so all 15 frets still fit and the markers shrink by at most 2px. In the portrait header a thin vertical divider now separates the logo and name from the Settings toggle, with 10–14px of room on each side (D100; the user's "A · Divider" from `docs/screenshots/header-options.png`). **Departure from the mockup:** to keep the 67px header, the name is 15px below 390 wide (rising to 17px at 390), where the mockup kept a fixed 17px; and the room is 10–14px, not a fixed 14px. The board's drawing, markers, controls, text sizes (apart from the portrait name, 15px on phones up to 375 wide) and the PDF are unchanged, and the only new colour tokens are the card shadow and the divider. Spec in §7h; acceptance criteria AC176–AC187; open questions in §11. Approved by the user and built (build notes §21).

v6.4 built and reviewed. (Spec approved by the user; built by the single builder; build notes in §20.) v6.4 makes the Export PDF button easier to spot, at the user's request ("can we make the 'export PDF' button just a bit more obvious? even just highlighting it as a button could work"). From the mockup `docs/screenshots/pdf-button-options.png` the user chose **"A · Brass outline"** and the label **"Export PDF"** (D87–D91): the raised plate keeps its fill and shadow and gains a 1.5px brass border with brass text and icon, in normal case at 14px. Its place is unchanged (by the board; in the panel on short landscape). The PDF, the board, the markers and every other control are unchanged. Spec in §7g; acceptance criteria AC167–AC175; open questions in §11. Build notes in §20.

v6.3 built and reviewed. (Spec approved by the user; built by the single builder; build notes in §19.) v6.3 renames the app from "Neckmap" to **Stringshift** at the user's request ("Can we call the app Stringshift?"; D82–D86). The visible name, the `<title>`, the PDF's brand, footer, metadata and file names change; saved settings move from `neckmap.v1` to `stringshift.v1` with a one-time migration in the pre-paint script (D83); the portrait brand drops from 20px to 17px so the longer word leaves the Settings toggle its v6.2 width and the board its v6.2 size (D84). Nothing else changes: the board, markers, colours, chrome, layouts, fit, tunings and the PDF's layout. Spec in §7f; acceptance criteria AC159–AC166; open questions in §11. Build notes are in §19. **History is kept as written:** decisions, ACs, build notes and earlier status lines that say "Neckmap" describe what was true then; read them as "Stringshift" where they describe the current app (D86).

v6.2 built and reviewed. (Spec approved by the user; built by the single builder; build notes in §18.) v6.2 replaces the mint and violet marker colours with warm ones that match the parchment-and-brass chrome and the rosewood neck: brass-gold note circles and garnet root squares (the user's choice, "A · Brass & Garnet", from `docs/screenshots/warm-palette-options.png`; D76–D81). Only colour values change: tokens, the header logo's marker shapes, the PDF's `INK` table and its shading stops. Shapes, sizes, domes, glints, the board, the chrome and the layouts are unchanged. Spec in §7e; acceptance criteria AC148–AC158; ACs that named the old colours are amended in place (listed in AC156); open questions in §11. Build notes in §18.

v6.1 built and reviewed; build notes in §17. v6.1 adds soft depth to the markers and chrome (domed markers and chips, recessed fields, a brass key for the selected tab, raised plates, bevelled pegs; D69–D71), makes long text shrink and then wrap instead of ending in "…" (D72–D74), and shades the PDF markers to match (D75). Spec in §7d; acceptance criteria AC129–AC147; open questions in §11; build notes in §17.

v6 approved by the user and built; build notes in §16. v6 is a visual redesign of everything around the neck, in the "Luthier" direction the user chose (D59–D68, §7c), with a quieter Export PDF button by the board (D67). The PDF follows the new look (D68): a warm off-white page, brown text, brass captions, a light warm board and Times headings, with the same two-page layout. The board, the markers, the layouts, the fold, the fit and the tunings are unchanged. Acceptance criteria AC112–AC128. Build notes go in §16.

v5.1 built: v5 minus the fret sweep, removed at the user's request (D58); build notes in §15. v5 adds 11 alternate tunings (D38–D40, §6), a PDF export (D41–D48, §7a) and a fret-sweep play-along mode (D49–D57, §7b). Acceptance criteria AC77–AC111. The critic's review is applied (marked "critic, v5"). Build notes go in §15. v4 was built and reviewed; build notes in §14. v4 adds a fold-in-place portrait settings card and a portrait board that fits the screen (D31–D37). v3 was approved and built (build notes in §12–13). v2 was approved and built before it. v3 adds the "Aurora" palette, a cool slate theme, marker animation, a sticky glass header, and glossy markers with a root glow (D21–D24, D28, D29). Dropdowns stay native everywhere (D11).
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
10. **v6:** chrome with its own character (warm paper, brass, serif display type) instead of the default iOS look, while the neck stays as it is. Export PDF becomes a small, quiet control (§7c). **v6.4:** still small and in the same place, but outlined in brass and labelled "Export PDF" so it reads as a button (§7g).
11. **v6.5:** the page breathes: visible margins round the board, the logo and the Settings toggle, without losing any of the 15 frets on a portrait phone (§7h).
12. **v6.6:** in landscape on an iPhone, the whole board fits the screen with Safari's bars showing (§7i).

## 3. Non-goals (this build)

- PWA, service worker, native apps, accounts, backend, analytics.
- Sound of any kind (it is in the backlog). **v5:** the fret sweep's optional metronome click is the only sound. Tap-to-hear stays in the backlog. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
- Bottom-sheet pickers, share links, left-handed mode, tap-to-highlight, key stepper arrows, colour-by-interval and an ebony fingerboard (all backlog, §9).
- Instruments other than 6-string guitar.
- Locking the physical screen orientation (iOS Safari can't). We change the layout instead.
- **v6:** web fonts or any downloaded font file. The serif comes from fonts already on the device (§7c).
- **v6:** a headline above the board ("Key of A / A minor pentatonic / …"). The user said no (D59).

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
| D16 | The app is named **Neckmap**. The name appears in `<title>`, the header and the storage key. **No trademark or domain check has been done.** **v6.2:** a new name is being discussed separately and is not part of v6.2 (§11). **v6.3: superseded by D82** (the app is named Stringshift). | The user's answer to Q9. |
| D17 | Save choices in `localStorage` under `neckmap.v1` (one JSON object) inside a try/catch. If storage fails, use the defaults silently. **v6.3:** the key becomes `stringshift.v1`, with a one-time migration from `neckmap.v1` (D83); the rest stands. | `CLAUDE.md` persistence rule. |
| D18 | **(proposed)** One mutable state object, `app`. Constant data tables (`NOTES`, `SCALES`, `TUNINGS`) are module-level `const`s. This is allowed under `CLAUDE.md`'s "one state object" rule, because they are data, not state. | Clarifies the rule for the builder. |
| D19 | The root is a rounded square. Other notes are circles. | Colour-blind-safe shape difference (`CLAUDE.md`). |
| D20 | Fix the document: one `<!DOCTYPE html>`, one `<html lang="en">`/`<head>`/`<body>`, charset, `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`, `<meta name="color-scheme" content="light dark">`, and a `<label>` for every control. | The current structure is invalid. `viewport-fit` is needed for notched phones. |
| D21 | **"Aurora" marker palette.** Scale notes: mint `#6ee7b7` with text `#052e1f` (9.72:1). Root: violet `#7c3aed` with white text (5.70:1), and a 2px `#ede9fe` ring. These replace the old yellow and red everywhere: board markers, scale-strip chips, logo and theme accent. **v6:** the markers, chips and logo keep these colours; the theme accent becomes brass (D60). **v6.2: colours superseded by D76** (brass `#e3b55f` notes, garnet `#9e2a3a` roots, `#f6dfc0` ring); the shapes, the 2px ring and the glow stay. | The user's choice in v3. |
| D22 | **Accent colour.** Light: `#6d28d9` with white text (7.10:1). Dark: `#c4b5fd` with `#2e1065` text (8.25:1). **v6:** superseded by brass, `#7a4e12` / `#d9a84e` (D60, §7c). | The user's choice in v3. |
| D23 | **Cool slate chrome.** Near-white cool greys in light, deep slate-navy in dark, with the exact tokens in §7. The rosewood board stays in both themes (D13). Ebony goes to the backlog. **v6:** superseded by warm parchment and walnut chrome (D60, §7c). The rosewood board stays. | The user's choice in v3. They did not pick ebony. |
| D24 | **Two SVG layers.** A static board layer, rebuilt only when the geometry changes, and a marker layer of 96 fixed slots (6 strings × 16 frets), keyed by string and fret and updated in place. Markers fade and scale in and out in 180ms. No animation under `prefers-reduced-motion`. | Lets markers animate. A key, scale, tuning, label or spelling change no longer rebuilds the whole SVG (the reviewer's proposal, §12). A rebuild clears the slots' last-drawn cache, so every slot is redrawn (§7). |
| D28 | **Sticky glass header** in the portrait and wide layouts: `position: sticky; top: 0`, a translucent surface with `backdrop-filter: blur(14px) saturate(140%)`, and a solid `--surface` fallback when `backdrop-filter` isn't supported. Short landscape keeps its 44px bar, styled the same, but **not** sticky: that layout fits on one screen. **v6:** the hairline becomes a 3px double rule and the glass alpha rises to .92 (D60, D66). The short-landscape bar is not glass in v6: it is transparent over the page (grain included), with no rule. | The user's choice in v3. The controls and theme stay in reach while scrolling a long portrait board. |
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
| D41 | **PDF export, built in the app.** A hand-written PDF 1.4 writer in `index.html`: no libraries, no network, works from `file://`. Vector only, the two base-14 fonts Helvetica and Helvetica-Bold (not embedded), uncompressed content streams. `buildPdf(state, { date, paper })` is a pure function: the same state, date and paper size always give the same bytes, whatever the viewport, theme or sweep state (§7a). **v6:** two more base-14 fonts, Times-Italic and Times-Bold (also not embedded), for the headings (D68). | The user's v5 answer: "Direct download". It must work offline on iPhone and desktop. A pure builder can be tested byte for byte. |
| D42 | **How the file is saved (critic, v5).** The PDF is built **synchronously inside the click handler**, so the browser still sees a user gesture. **Only on iOS or iPadOS** (`/iP(hone|ad|od)/.test(navigator.userAgent)`, or `navigator.platform === 'MacIntel' && navigator.maxTouchPoints > 1` for iPadOS) **and** when `navigator.canShare?.({ files: [file] })` is true, call `navigator.share({ files: [file] })`, with **no** `title` or `text` (with them, some iOS versions share the text instead of the file). The share sheet offers "Save to Files". **Everywhere else** (desktop, Android) download through a temporary `<a download>` with an object URL, revoked after 60s. `AbortError` (the user closed the sheet) does nothing. **Last resort:** if `share` rejects with anything else, the user gesture is already spent, so a programmatic download may be blocked. Instead a status line under the button (`<p id="exportStatus" role="status">`) shows "PDF ready: **Download PDF**", a real `<a download>` link to the object URL, kept until the next export (the URL is revoked then, not after 60s). File name: `neckmap-<key>-<scale>-<tuning>.pdf` (§7a). | The user wants "Save to phone" on iPhone and a plain download elsewhere. Android's share sheet has no reliable "save" target, and desktop browsers with file sharing would show a sheet where the user expects a download. The 60s delay lets Safari start the download before the URL goes away. |
| D43 | **Paper palette, not the screen theme.** White page, slate text, Aurora markers (mint circles with the `#047857` edge, violet rounded-square roots). The fingerboard is a **light slate neutral** (`#f1f5f9`, slate fret wires and strings, a dark slate nut), not rosewood. The PDF ignores the app's theme. Exact colours in §7a. **v6:** superseded by D68's warm paper palette (§7c, "PDF paper"); the light board, the flat shapes and ignoring the app's theme stay. **v6.2:** the marker colours become brass and garnet (D79, §7e); roots still print darker than notes. | A full rosewood board prints as two large dark blocks: heavy on ink and slow on home printers. On a light board the violet root still reaches 5.2:1 and the mint edge 5.0:1, and in greyscale roots print darker than notes while also keeping their square shape. The markers, logo and accent keep the app's look. |
| D44 | **(proposed)** **Page size from the locale:** US Letter landscape (792 × 612 pt) when `navigator.language` has region US, CA, MX or PH, or is a bare `en`; A4 landscape (841.89 × 595.28 pt) otherwise. The layout is drawn for the smaller of the two in each direction, so both look the same; A4 just has a little more width. | No extra control for something most people never change. The open question in §11 asks whether the user wants a picker. |
| D45 | **Two landscape pages.** Page 1: header, the **board as currently shown** (current key, scale, tuning, label mode and spelling), the scale notes with their intervals, the one-line "notes · formula" summary and the legend. Page 2: a compact header, a **second board** and **five position boxes**. The second board shows **Intervals**, or **Notes** when the app's label mode is already Intervals, so the PDF always holds both names and intervals. The position boxes use the app's current label mode. Layout in pt in §7a. | The user picked: scale notes + formula, an intervals board, and position boxes. All of it on one page would shrink the boards below comfortable reading size. |
| D46 | **Position boxes: five fret windows anchored on string 6** (§7a). P = min(5, number of scale tones). Anchor k (0…P−1) is the scale tone whose interval above the root is nearest to 12·k/P semitones (a tie goes to the lower tone). Its fret on string 6 is counted from the root's lowest fret there; the window is the anchor fret −1 to +3 (five frets), clamped at the nut, and moved down an octave if it would end past fret 15. **If that window's start (`lo`) equals an earlier window's start, the next-nearest unused tone is tried instead** (critic, v5). Every scale note inside the window is drawn, on every string. Numbering starts at the root ("Position 1"). | Deterministic for every scale and tuning, using the app's one note-math path. For pentatonic and blues scales in standard tuning it gives the five classic boxes; for 7-note scales it spreads the five windows evenly across the octave. |
| D47 | **♭ and ♯ are drawn as small vector glyphs** in the PDF, because WinAnsiEncoding has no ♭ or ♯. "·" (0xB7), "—" (0x97) and "–" (0x96) are in WinAnsi and stay text. Note names already use ASCII "#" and "b" ("C#", "Bb") as on screen. Any other character outside WinAnsi becomes "?", and a self-test proves no scale, key or tuning name produces one. | Base-14 fonts can't be extended without embedding a font, and embedding would break the "no external assets" rule or bloat the file. |
| D48 | **v6: superseded by D67** (a small quiet button by the board). **One "Export PDF" button, last in the controls card** (`button#exportPdf`, a download icon plus the text "Export PDF", at least 44px tall, full width of the card's grid). It is therefore in the card on wide screens, in the folded card in portrait, and in the panel on short landscape. Export never changes app state. | One DOM node, no layout-specific placement code, and the portrait fit (D34) and the short bar's budget (§5) are untouched. |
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
| D59 | **v6 direction: "Luthier's workshop" (mockup A).** Warm paper and walnut chrome, a brass accent, serif display type, quiet text tabs and underlined fields instead of filled pills and boxes. The **neck is unchanged**: rosewood board, frets, inlays, strings, pegs' position, the mint circles and violet square roots, their gloss and glow (D13, D21, D29). **No headline** above the board. **v6.2:** the marker colours change to brass and garnet (D76); the rest of the neck is still unchanged. | The user said the app has "a very default iOS feel", that they like the neck and that everything else is uninspiring. Of three mockups they picked A, and they declined the headline that all three showed. |
| D60 | **Colour tokens for v6** (exact values and ratios in §7c). They replace the v3 slate tokens (D23) and the violet accent (D22). Only token values change; light and dark still swap variables only. Changes from the mockup: `--header-glass` alpha **.92** in both themes (the mockup's .86 gives muted text 4.40:1 in light when a dark peg scrolls under the header, and the Settings toggle's rule 2.92:1); new `--peg-bg-hover`, `--scrim`, `--shadow` (panel only), `--chip-edge`, `--chevron` and `--grain` values. Marker tokens are unchanged. | AA text (4.5:1) and 3:1 control boundaries in both themes, checked for the worst case behind the glass (§7c). |
| D61 | **Paper grain, baked into the page background.** A small tiled SVG noise image (`feTurbulence`) as a data URI in the `--grain` token, with its opacity **baked into the image's alpha** (at most .05 dark specks in light, at most .09 light specks in dark). It is a **background layer of `body`** that scrolls with the page (`background-attachment: scroll`). The existing top glow stays, also without `fixed`, sized to 100% × 900px at the top of the page so it doesn't stretch over a long page (critic, v6). No extra element, no `position: fixed` layer, no `opacity` on a pseudo-element. Cards and the board are opaque and show no grain. | Offline and cheap: the tile is rasterised once and scrolled like any other page content, so scrolling never repaints. `background-attachment: fixed` is ignored by iOS Safari and makes desktop Chromium repaint the background on every scroll, so v6 also drops it from the glow. A fixed full-screen layer would cost a viewport-sized GPU layer on iPhone. A token per theme keeps "themes swap only variables" (as `--chevron` already does). |
| D62 | **Typography.** A system serif stack, `--font-serif: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, "Noto Serif", "DejaVu Serif", serif`, for the brand, the tagline, the selected value of the Tuning, Key and Scale selects (18px), the Settings toggle's first line, the short-landscape summary, the panel heading and the footer (italic for brand, tagline and footer). Field labels, legends, the strip title and the Export button: **13px**, bold, upper case, letter-spacing .16em, `--muted`. (**v6.4:** the Export button leaves this group: 14px, normal case, brass, D87.) Everything else (body text, pegs, tab text, marker and fret-number text) stays the system sans. iPhone and Mac get Iowan Old Style, Windows Palatino Linotype, Android Noto Serif, Linux (including the test environment) usually DejaVu Serif. Naming the last two keeps the fallback predictable instead of leaving it to the generic `serif` (critic, v6). | A serif gives the chrome a printed, crafted feel without a web font. **Why 13px, not the mockup's 12px:** labels are not body text, and CLAUDE.md's 16px rule exists to stop iOS zooming into focused inputs, which labels never are; but small upper-case text with wide tracking loses legibility fast, and 13px upper case has about the cap height of 16px lower-case x-height. 13px muted on the card is 6.36:1 (light) and 7.24:1 (dark), well over AA. |
| D63 | **Fields are underlined, not boxed.** The Tuning, Key and Scale selects: transparent background, no side or top border, a 1.5px `--control-border` bottom rule, radius 0, no left padding, the chevron kept, at least 44px tall. The per-string pegs keep their filled pill shape (they sit on the board and must read as six separate controls), in the new warm tokens. | A ruled form line reads as a field without a box. The bottom rule is ≥ 3:1 on every background it sits on (§7c), and the chevron is a second cue. |
| D64 | **Segmented controls become text tabs.** Labels, Spelling and Theme (in the wide header, the portrait card and the short bar): no pill or box; a 1px `--control-border` baseline under the group; unselected tabs in `--muted`, the selected tab in `--text` with a **3px brass underline** (an inset box-shadow, so heights don't change). The portrait **Settings toggle** and the short-landscape **summary button** lose their glass pill and get the same underlined field look as the selects. | One consistent control language across the app. The selected state differs by an underline (a shape), not only by colour. |
| D65 | **Cards are flat.** The controls card and the board card: radius 4px, 1px `--border`, **no drop shadow**. The scale-strip chips lose their gloss gradient and glow (flat mint circles and violet rounded squares, ring and edge kept). The only shadow left is on the short-landscape panel, which floats over a scrim. The board's own static shadow rects (D-B13) are part of the neck and stay. | Luthier look: paper and ink rather than floating glass. |
| D66 | **Header: a thin double rule.** The sticky header (portrait and wide) gets `border-bottom: 3px double var(--border)` instead of the 1px hairline, and keeps its glass and fallback (D28). **Its height in portrait stays 63px** at 360 and 390 wide: the Settings toggle goes from 46 to exactly 44px tall, which pays for the 2 extra pixels of rule, so the portrait fit (D34) and AC70 are unchanged. In wide layouts the header grows from 61 to 63px (no fit there). The short-landscape bar keeps no rule and stays exactly 44px (AC50). | The double rule is the "printed page" motif; it is reused above the scale strip. Keeping the portrait header height fixed keeps the board geometry identical to v5.1. |
| D67 | **Export PDF: a small quiet button by the board.** `button#exportPdf` shows a down-arrow icon and the text "PDF" (13px upper case, `--muted`, no border, no fill), has the accessible name "Export PDF", and keeps a ≥ 44×44 hit area. **Wide and portrait:** in a new `.strip-row` below the board, inside the board card: at the right end of the scale-strip row (wide), or on the strip's title line, top right (portrait); both are below `#boardWrap`, so the fit is untouched. **Short landscape:** the strip is hidden there and the board card has no padding, so `render()` moves the button (and `#exportStatus`) to the end of the settings panel, as it already moves the theme field (D32). The status line and its "Download PDF" link still appear under the button. The export handler and the file's layout are unchanged (§7a); its colours and heading fonts change (D68). **Portrait placement is the user's answer ("Below the board"):** the quiet PDF button stays at the right of the scale-notes row under the board. In portrait the board fills the screen, so the button is one scroll away; nothing is added to the header. | The user: Export PDF "shouldn't be as dominant a visual cue as it is now", and chose "small icon by board". Below the board it never costs portrait height. **v6.4:** the styling and the label "PDF" are superseded by D87–D90 (a brass-outlined plate reading "Export PDF"); the places, the target size and the moves stand. |
| D68 | **The PDF matches the new look (user's answer: "Match the new look").** Same two pages and the same layout in pt (§7a); only colours and heading fonts change. The page is warm off-white `#fbf8f2` (the app's light `--surface`), drawn as one full-page fill; no dark fill and no grain. Text `#2a1d14`, muted text `#6b5848`, captions brass `#7a4e12`. The board face is `#f3ede3` (the app's light `--bg`) instead of light slate, with warm brown wires, strings, nut and inlays. Notes stay mint circles and roots violet squares, as on screen (**v6.2:** brass circles and garnet squares, D79). Headings use base-14 Times, not embedded: **Times-Italic** for the "Neckmap" brand (both pages), **Times-Bold** for page 1's key · scale title. Every other label stays Helvetica or Helvetica-Bold. Exact palette, contrast and font objects in §7c ("PDF paper"). The bytes change, so AC121 no longer pins the v5.1 hashes. | In v5 the user asked that the PDF "match the feel of the interface"; with the parchment and brass look, they chose to keep that. The page stays light and ink-friendly: the off-white fill has every channel ≥ 242 and the board face ≥ 227, so a home printer lays down almost no ink for them. Times is the base-14 serif, the nearest built-in match for the app's serif headings without embedding a font (D41, D47). |
| D69 | **v6.1: soft depth (user's answer: "Soft depth").** Markers become domes: a radial highlight and edge shade (`#dome-c`, `#dome-r`) replace the linear gloss, an `feDropShadow` replaces the `.mk-shadow` circle, and circles get a thin inner white rim. The chrome gets shallow relief: the Tuning, Key and Scale fields become recessed wells; each tab group becomes an inset tray whose selected tab is a raised brass key with `--on-accent` text; Export PDF, the Settings toggle and the short-landscape summary button become raised plates; pegs get a bevel; scale chips get the same dome as the markers. Cards, header, panel and the board itself stay flat. All values in §7d. **Supersedes** D29's gloss, D63's bare underline, D64's text tabs and transparent toggle/summary, D65's flat chips and D67's borderless, fill-less Export button (its size and place stay). **v6.4:** the Export plate gains a brass border and text (D87). | The user: "more shading and refinement to the UI's buttons and the circles … less flat"; chose "Soft depth" over "Rich / tactile" from the mockups. |
| D70 | **The root's sheen is a small glint kept off the label.** The mockup's soft `dome-r` (white .32 at `cy .25`) puts about 26% white under a root label: white on that violet is 3.5:1. The highlight moves to the top-left corner and shrinks (§7d), so the white over any label is 0 and the label stays 5.70:1 or better. The edge shade (up to 25% black) only raises root contrast. **v6.2:** the glint's geometry and alphas stay; on garnet the label is 7.38:1 or better (§7e). | AA on markers (CLAUDE.md) outranks matching the mockup exactly. |
| D71 | **The brass key's top is lightened 12%, not the mockup's 22% (light theme).** With 22% white the top of the key is 4.02:1 under `--on-accent`; with 12% it is 5.08:1. Dark keeps the mockup's values (5.44:1 at the darkest point). | AA at every point of a gradient that text sits on. |
| D72 | **Long text: shrink, then wrap; never truncate (user's answer: "Shrink, then wrap").** Every text listed in §7d "Fit targets" first shrinks from its design size down to **13px** to fit on one line; if it still doesn't fit at 13px it wraps (normally to two lines) at 13px. No `text-overflow: ellipsis` remains anywhere, and no listed text is clipped. One shared, deterministic routine, `fitText()`, does it from `render()` (§7d). **Supersedes** D-B47's truncating summary and D-B48's 16px rule for line 1 below 375px. | The user: in the tuning area it "shouldn't trail off the extra text as '…'". |
| D73 | **The three main selects show their value in an overlay label.** The real `<select>` keeps its 18px font (≥ 16px, so iOS doesn't zoom on focus), sits on top of the field with transparent text for hit-testing, focus and the native picker, and a `<span aria-hidden="true">` underneath shows the selected option's text and can shrink and wrap. | A native select can't wrap its value, and shrinking its own font below 16px would make iOS zoom on focus. |
| D74 | **Fit and the board.** A target's width never depends on its own text, so the fit depends only on the text, its box width and the fonts, never on height; it runs in `render()` before the board geometry is measured. A wrapped Settings toggle makes the portrait header taller and the board is fitted to what's left, in the same render. D37's latch is unchanged: it latches the viewport height, not the header. | No measure → resize → re-fit loops; the board still fits the screen. |
| D75 | **The PDF's markers are shaded too (user's answer: "Shade the PDF too").** Each mint circle and violet square is filled with an opaque radial shading (`/ShadingType 3`) that matches the screen dome, drawn through two shared Form XObjects. No transparency, no soft masks, no compression. `buildPdf` stays pure and deterministic. The size cap is v6's defaults + 25% (§7d). Roots stay darker than notes everywhere in greyscale. **Supersedes** §7a's "No gloss, glow or shadow" for markers (still no glow or drop shadow in the PDF). **v6.2:** the same rule and the same geometry, recomputed for brass and garnet (D79, §7e). | The user's choice. Opaque shadings print predictably and are PDF 1.3+, so the file stays PDF 1.4 with no transparency groups. |
| D76 | **v6.2: "Brass & Garnet" markers (user's choice, option A of four).** Note circles are brass-gold: `--note-bg #e3b55f`, `--note-text #2a1d14` (the light theme's `--text`), `--note-ring rgba(42,29,20,.35)`. Root squares are garnet: `--root-bg #9e2a3a`, `--root-text #ffffff`, `--root-ring #f6dfc0`, `--root-glow #e07a7a`. Same in both themes, as before, because the board is rosewood in both (D13). Everything else about the markers stays: circles and rounded squares (D19), the 2px ring, the glow's geometry (AC41), the domes, glint, rim and drop shadow (§7d). They are neutral white and black alphas, so they need no new values. **Supersedes** D21's colours and §7's and §7c's marker rows. | The user: the green and purple should be "warmer … match the warmer aesthetic of the rest of the UI and the guitar neck". Of four mockups (Brass & Garnet, Bone & Oxblood, Honey & Ember, Saffron & Plum) they chose A. Brass ties the notes to the brass accent (`--accent #7a4e12`) and the tab key; garnet reads as a deep red-brown lacquer next to rosewood. In dark, brass sits close to the dark accent `#d9a84e` (the tab key, links, focus ring); that is intended: notes and the accent are the same brass family, and they never share a surface (markers on the wood, chips on the card under their own edge and dome). |
| D77 | **Chip edge: `#7a4e12` in both themes (as in the mockup the user approved).** `--chip-edge` is set once in `:root` and the dark override goes. The border is opaque, so its painted pixel is `#7a4e12` itself (the `--chip-lo` 18% black gradient under it does not show through; only anti-aliased pixels on the curve blend). Light: the edge is **6.77:1** against the card (brass alone is 1.79), so it carries the 3:1 boundary. Dark: the edge is **2.49:1** against the card, below 3:1, so in dark it is **decorative**: the boundary is the chip's fill, whose darkest ring next to the border (brass + 18% black, `#ba944e`) is **6.35:1** against the dark card (the plain brass 9.40), plus the circle and square shapes and the root's `#f6dfc0` ring (13.82). The edge against the fill just inside it is 2.55. | The user approved the mockup, which used `#7a4e12` in both themes. One value, in the palette already (the light `--accent`), and no theme override for a marker colour. |
| D78 | **The header logo takes its marker colours from the tokens.** Its dot and square are drawn with `style="fill: var(--note-bg)"`, `style="fill: var(--root-bg); stroke: var(--root-ring)"` instead of hard-coded hex, as the dome stops already do (§7d), so the logo can never drift from the markers again. The logo's wood, nut, wires and strings keep their v6 literal colours (`#4e2a1b`, `#e2e8f0`, `#94a3b8`, `#cbd5e1`); recolouring those is out of scope (§11). The PDF logo already takes its colours from `INK` (D68). | One source of truth for marker colour. The v6 note "the header logo's hard-coded colours are unchanged" no longer holds for the marker shapes. |
| D79 | **PDF markers in brass and garnet.** `INK.note #e3b55f`, `INK.root #9e2a3a`, `INK.noteText #2a1d14` (= `INK.text`), `INK.noteEdge #7a4e12` (= `INK.caption`); `rootText` stays white. The five shading stops are recomputed by D75's rule (the screen dome composited over the base, opaque, rounded to the nearest 8-bit value; the values in §7e are normative, so `rootShade` is `#76202c` even though `Math.round(118.5)` would give `#77`): `noteHi #f0d6a7`, `noteMid #e5bb6c`, `noteShade #b18d4a`, `rootSpot #ad4a58`, `rootShade #76202c` (§7e). The shading geometry, objects, forms and the 15% PDF glint are unchanged. | Matches the screen and the user's choice. Reusing text and caption colours for the label and edge shrinks the palette by two. A 32% glint would again bring the lightest root grey within 9 levels of the darkest note grey (`#bd6e79`, luma 134.9, against 144.1), so the PDF keeps D75's 15%. |
| D80 | **Roots separate from the wood by their ring, not their fill.** Garnet against the rosewood is only 1.01–2.17:1 (1.56–2.17 on the plain wood; 1.01 at the worst point, the lightened open-string column under a light grain stroke), lower than violet's 1.31–2.81 over the same five wood colours. That is accepted, as D21 already relied on the ring: the 2px `#f6dfc0` ring is **≥ 5.76:1** against every wood colour, the open column included (§7e), and the `#e07a7a` glow adds a halo. The ring, its 2px width and its paint order (above the glow) are therefore required, not decorative (AC152). | The ring did this job in v3 too ("violet alone is 2.31, so the ring does the separating", §7). A lighter red that stands out from the wood on its own would lose white-label contrast or drift toward orange, close to the brass. |
| D81 | **Brass notes stay distinct from the pearl inlays, the bone nut and the gold wound strings.** The inlays are near-neutral cream (CIELAB chroma 3.6–11.7); brass is a saturated gold (chroma 49.9). Their colour difference, CIEDE2000, is **≥ 16.7** for every pearl stop composited at the inlays' .92 opacity over every wood colour (mint's was ≥ 24.7); in the PDF, brass against `INK.inlay #d3c4ad` is 15.2. Colour is not the only cue: inlays sit between strings, never on one; they are at most 18px across (radius `min(.17·S, 0.2·fret, 9)`) against markers of 24px or more; they have no label, ring or shadow, and markers paint above them. The wound strings (`#d2bb8e`) are the nearest colour (ΔE00 9.2), but they are 2.5–3.5px lines that pass under each marker, and the marker's dark `--note-ring` edge and drop shadow separate the two. | The user asked for warm colours, and warm colours sit nearer the bone and pearl of a real neck than mint did. The check makes sure a brass dot is never mistaken for an inlay, by colour, size, position and label. |
| D82 | **v6.3: the app is named Stringshift (user's request: "Can we call the app Stringshift?").** Spelled **"Stringshift"**: one word, capital S only (never "StringShift", "String Shift" or all capitals). Lower case only where a slug or key needs it: the PDF file-name prefix `stringshift-` and the storage key `stringshift.v1`. The tagline stays **"Scales in any tuning"** (nothing in the new name conflicts with it). It replaces "Neckmap" everywhere the app shows or writes its name; the full list is in §7f. **Script side:** one constant, `APP_NAME = 'Stringshift'`, with the other constants at the top of the script (next to `STORAGE_KEY`), feeds every name the script writes: the PDF brand on both pages, the footer, `/Title`, `/Creator`, `/Producer`, the file-name prefix (`pdfSlug(APP_NAME)`), the `selfTest` width check and its WinAnsi word list, and the `console.assert` message prefixes. **Static HTML** (`<title>`, the meta description, the `<h1>`) keeps the name as literal text, so it is right before any script runs. **No trademark or domain check has been done** (as for D16). | The user picked the name. One constant means a later rename touches three HTML literals and one line of script. |
| D83 | **Storage key `stringshift.v1`, migrated once from `neckmap.v1`.** The data's shape is unchanged, so it stays version 1. The **pre-paint script** (D-B7, the first code that touches storage) does the migration, then reads the theme as before; `loadState()` and `saveState()` use only `STORAGE_KEY = 'stringshift.v1'`. Inside the pre-paint script's existing `try`:<ol><li>`cur` = `getItem('stringshift.v1')`, `old` = `getItem('neckmap.v1')`.</li><li>If `cur === null` and `old !== null`: `setItem('stringshift.v1', old)` (the raw string, copied unparsed), then `cur = old`.</li><li>If `old !== null` (and step 2 did not throw): `removeItem('neckmap.v1')`. When both keys existed, the new one wins and the old one is removed unread.</li><li>The theme is read from `cur` as today.</li></ol>**Corrupt data:** the string is copied as it is; `loadState()` then treats it exactly as v6.2 treated a corrupt `neckmap.v1`: unparsable JSON or a non-object gives the D15 defaults, and `sanitize()` drops each invalid field to its default and keeps the valid ones. The first `render()` saves the sanitized state over it (`saveState()` runs at the end of every render, as now). **Storage unavailable:** any throw leaves the rest of the steps undone, and the old key is never removed unless the copy succeeded. If `getItem` throws, the app uses the defaults and the system theme (D17, AC36). If only `setItem` throws, `neckmap.v1` stays where it was (a later visit with working storage migrates it) and the app uses the defaults, as D17 says for failing storage. **Rare case:** if the copy fails but a later `saveState()` in the same session succeeds (a passing quota error, say), `stringshift.v1` then holds that session's state, and the next load finds both keys and removes `neckmap.v1` unread, so the v6.2 settings are dropped. That is accepted. The v6.3 app never writes `neckmap.v1`; an old copy of the app, or a v6.2 tab still open, can write it again, and the next v6.3 load deletes it unread (the new key exists). The string `neckmap.v1` appears **once** in `index.html`, as the legacy key literal in the pre-paint script. | Users keep their saved key, scale, tuning, labels, spelling, theme and fold state. Migrating before the first paint keeps a saved "Dark" theme from flashing light on the first visit after the update. Copying the raw string keeps one validator (`sanitize`) and the v6.2 behaviour for bad data. Removing the old key leaves no stale copy. |
| D84 | **The brand never truncates, wraps or hides; in portrait it is 17px (was 20px).** The `<h1>` keeps `white-space: nowrap; flex: none`. It is **not** a `fitText` target: its width is its own text, which D74's box rule forbids for a target, and the row's other items are sized from what it leaves. Its size is fixed per layout in CSS: **24px wide** (unchanged), **17px portrait** (`.layout-portrait .header .brand`, was 20px), **20px short landscape** (unchanged). Budget at 360×640 portrait (test environment, DejaVu Serif Bold, synthetic oblique; phone emulation): the row's fixed parts measure 70px (side padding, the 30px logo and two 8px gaps), and the Settings toggle needs ≥ 185px so that line 1 at the defaults ("A · Minor pentatonic", 150.7px at 13px) fits on one line in its 151px. So the brand text may take **≤ 105px**. Measured: "Neckmap" 20px 103.8px; "Stringshift" 20px **119.4px** (toggle 170.6px, line 1 wraps, header 63 → 73px, board m 27 → 26: fails AC139 and AC147), 18px 107.5px (fails the same way), 17.5px 104.5px (passes by 0.5px), **17px 101.5px** (toggle 188.5px; header, toggle text sizes and board m equal v6.2's at 360×640, 375×548, 390×664 and 390×844, defaults and stress state). Short landscape at 20px (119.4px) and wide at 24px (143.3px) fit as they are: the short bar stays 44px and only the summary shrinks a step (640×360 defaults 16 → 15px; 844×390 stress 15 → 14.5px); the wide tagline stays 16px on one line (257 → 239px at 768). If a width below 360px or a wider device font ever leaves less room, the toggle (the row's flexible item) gives way: its lines shrink and wrap per D72–D74 and the board refits; the brand itself stays whole. | The user's name is 10 letters against 7; at the portrait size it would cost the toggle 15.6px and the board a pixel of marker at 360 wide. 17px keeps every v6.2 portrait measurement, and the brand stays bold italic and fully readable. **One portrait size for simplicity:** 17px at every portrait width, although 390px and wider would have room for 20px; a width-dependent size would add a breakpoint and a second set of measurements for a 3px difference (§11). **Iowan Old Style (iPhone) is not measured here** (it is not installed in the test environment); it is expected to be narrower than DejaVu Serif. If it is wider, the Settings toggle shrinks and wraps first (D72–D74) and the brand stays whole; the manual iPhone check (AC166) looks at line 1. |
| D85 | **The PDF says Stringshift.** Page 1 brand (Times-Italic 20, x 32, y 18) and page 2 brand (Times-Italic 13, x 22, y 12) read "Stringshift"; the footer reads "Made with Stringshift · 18 Dec 2026"; Info `/Title` is "Stringshift · A Minor pentatonic · Standard" (UTF-16BE hex with BOM, as before), `/Creator (Stringshift)`, `/Producer (Stringshift)`; file names are `stringshift-<key>-<scale>-<tuning>.pdf` (§7a's slug rules unchanged). **Layout:** unchanged, except what follows the brand's width: page 2's subtitle still starts 12pt after the brand, so it moves right by 54.18 − 48.37 = **5.81pt** (Times-Italic 13), and the footer words after the brand move right by 126.28 − 124.50 = **1.78pt** (the Helvetica 8 footer string). The longest page-2 subtitle over every key, scale and tuning name then ends at about x 366, far inside W (720 / 769.89). The longest file name over all 17 × 19 × 41 combinations becomes 83 characters (was 79), under the 120 cap, so no name is cut. **Bytes:** deterministic as before (AC91, AC142); about 40 bytes longer; the caps (Letter ≤ 103,045, A4 ≤ 107,458, every file ≤ 150 KB) are unchanged. New reference sizes and SHA-256 hashes go in §19 and replace §18's; `docs/sample-export.pdf` is regenerated. | The PDF carries the app's name in four places plus its file name; they must all follow the rename. Widths are from reportlab's Times-Italic and Helvetica metrics (`stringWidth`), the same source as the app's width tables. |
| D86 | **Docs: the name changes going forward; history stays as written.** SPEC.md's title, status and the current-spec rows that size or name the brand (§7a "File name", §7c "Type") get the new name or a v6.3 note. Decisions D1–D81, ACs AC1–AC158, §11's earlier entries and the build notes §12–§18 keep "Neckmap" where they record what was built or decided then; D82 says how to read them. `CLAUDE.md` names no app ("Browser-based guitar scale visualizer") and needs no change. There is no README; none is created. `.claude/agents/reviewer.md` names no app. `docs/screenshots/` file names carry no app name; earlier screenshots stay as they are (they show the app as it was). The test suites' header comments in the scratchpad are not shipped and may keep "Neckmap". **Out of scope:** the repository's name and folder (`guitar-scales`), any hosting or domain, a favicon, a web-app manifest or `application-name` meta (none exists today), and the logo's artwork (it shows a neck and markers, not a letter, so it fits the new name). | Rewriting history would hide what earlier versions did and why. The repository name is the user's call, outside the app. |
| D87 | **v6.4: Export PDF is a brass-outlined plate labelled "Export PDF" (user's choices: "A · Brass outline" and "Export PDF", from `docs/screenshots/pdf-button-options.png`).** `#exportPdf` keeps §7d's raised plate (the `--plate-top` → `--plate-bottom` gradient, `--plate-shadow`, `--plate-pressed`, radius 6px, `padding: 0 12px`, gap 6px, the 14px down-arrow icon) and changes only: `border: 1.5px solid var(--accent)` (was 1px `--border`); text and icon `color: var(--accent)` (was `--text`; the icon is `currentColor`); visible text **"Export PDF"** (was "PDF") in the system sans at **14px**, weight 700, `text-transform: none`, `letter-spacing: 0` (was 13px upper case, .16em, D62). Exact CSS in §7g. **Supersedes** D67's styling and its visible label "PDF" (its places, its ≥ 44×44 target, the status line and the move logic stay), §7c's "Export button" bullet and markup line, D62's "Export button" in the small-label group, and §7d's `#exportPdf` plate bullet (border, colour, ≤ 96px width). | The user: the button should be "just a bit more obvious … even just highlighting it as a button could work". A brass outline is the smallest change that reads as a button: the accent already marks the selected tab key, links and focus, so brass means "you can press this". The label in words says what it does; upper-case tracked 13px text read as a caption, like "SCALE NOTES" beside it. |
| D88 | **The accessible name comes from the visible text.** The `aria-label="Export PDF"` attribute is removed; the button's name is its content, "Export PDF" (the icon stays `aria-hidden="true"`). No `title` (as D67). | With the visible text equal to the name, the attribute is redundant; one source can't drift. Label-in-name (WCAG 2.5.3) holds exactly: name = visible text. |
| D89 | **States.** Rest as D87. **Hover** (only under `@media (hover: hover)`, and not while pressed): a second, 1px brass ring outside the border, `box-shadow: var(--plate-shadow), 0 0 0 1px var(--accent)`, so the outline looks 2.5px thick; no size or colour change, no layout shift. **Pressed** (`:active`): §7d's `--plate-pressed` inset shadow and `translateY(1px)`, the 1.5px brass border kept, no hover ring. **Focus:** the global 3px `--focus` outline at 2px offset (unchanged). **Reduced motion:** as today (transitions `0s`, pressed `transform: none`). **Forced colours:** no new rule; the system draws the border, text and icon in its button colours, drops the gradient and shadows, and the outline marks focus (measured, §7g). | v6.1 plates had no hover (D-B55); a button that now asks to be pressed should answer the pointer. A ring in box-shadow changes no metric, so the fit, the grid and the portrait placement are untouched; text contrast is the same in every state. |
| D90 | **Fit: the button never wraps, and its neighbours make room.** `white-space: nowrap; flex: none`. D74's rule (a box width that never depends on its own text) is for `fitText` targets; the button is not one, its width is its text, and that is accepted, because two things guarantee room: **wide** — the strip-row grid becomes `minmax(0, 1fr) minmax(0, auto) minmax(128px, 1fr)` with `column-gap: 12px`. The button's column is never narrower than the button's 128px cap, and its minimum is a fixed length, so it does not depend on any content: `#exportStatus`, which spans all three columns, cannot change the track sizes (with `max-content` its "PDF ready: Download PDF" text widened column 3 and wrapped or off-centred the chips; critic, v6.4). The chips stay ≥ 12px from the button (18.1px measured when squeezed). They are centred when there is room and otherwise shift left. They wrap where v6.3 wrapped, and also where v6.3's chips ran into its button (700×900 with 7 chips; §7g); **portrait** — the "Scale notes" title keeps **136px** clear at its right (was 80px). The button must be ≤ **128px** wide, so ≥ 8px stays between the title's box and the button. Measured in the test environment: **121.9px** (was 77.7px). | At 768×1024 with 7 or 8 chips the v6.3 grid let the wider button overlap the last chip (measured); a content-sized column 3 would let the status line move the chips, and at 360 and 390 wide the 80px margin put the title's box under the button. Both rules are CSS only; `render()` and the export-move code are unchanged. |
| D91 | **Contrast at the worst point.** Brass text on the plate: light `#7a4e12` on `--plate-top` `#fbf9f3` 6.82, on `--plate-bottom` `#f3ede3` **6.16**; dark `#d9a84e` on `#2c2219` **7.16**, on `#1d1611` 8.22 (≥ 4.5:1). The border (non-text, ≥ 3:1) against the card or panel (`--surface`) 6.77 / 8.22 and against the plate just inside it ≥ 6.16 / 7.16. The hover ring is the same colour on the same card. Pressed: the inset shadow darkens only the top 1–3px, above the text; light plate-top + 12% black is 5.19 against brass (dark only gets darker, so higher). Focus ring as today (6.77 / 8.22 on the card). | AA for text (CLAUDE.md) and 3:1 for the control's boundary. In v6.1 the plate's `--border` edge (1.41 / 1.34) was decorative; the brass border is now a real 3:1 boundary. |
| D92 | **v6.5: "Soft" breathing room (user's choices: "Soft" and "Keep 15 frets on screen", from `docs/screenshots/room-options.png`).** Page side margin `clamp(14px, 4vw, 18px)` (was 12px) in portrait and wide; header padding 10px top and bottom (was 8px; the top is added to the safe-area inset, D99) and the same side margin as the page; portrait: 12px between the header and the board card (was 6px), board card padding `12px clamp(8px, 3vw, 12px) 6px` (was `4px 8px`); wide: the column is 1160px (was 1240px) and the board card padding `clamp(16px, 2vw, 24px)` (D97); short landscape from 700px wide (D96): 18px at the sides (was 8px), the board in a bordered `--surface` card with `2px 10px` padding (was no card), and the vertical cost of that card paid back by 6px body padding top and bottom and a 4px bar-to-card gap (were 8px and 6px), so the page's height is exactly v6.4's; every card has 10px corners and the board card a faint shadow (D93, D98). Values from the mockup script's "Soft" `lv(...)` call except where D95–D99 say otherwise. Exact CSS in §7h. **Supersedes** D65's "radius 4px" and "no drop shadow" for the board card, the controls card and the panel, D66's portrait and wide header height (63 → **67px**), §7's fit overhead (header margin 6, card padding 4/4, safety 4), D-B3's 8px short-landscape padding where D96 applies, and D-B11's 1240px column. | The user: the UI "feels very crammed … More breathing room will make this look more sophisticated and intentional vs. thrown together. I don't want to fill the screen 98-100%". Of "Now", "Soft" and "Generous" they chose Soft; and they chose keeping all 15 frets on a portrait screen over keeping the marker size. |
| D93 | **Spacing tokens.** The new spacing values are custom properties in `:root`, the same in both themes: `--page-x`, `--header-y`, `--header-gap`, `--card-radius`, `--board-pad-top`, `--board-pad-portrait`, `--fit-room`, `--board-pad-wide`, `--app-max`, `--short-x`, `--short-y`, `--short-gap`, `--board-pad-short`, and `--divider-x` (D100) (values in §7h). The shadow and the header divider are colours, so `--card-shadow` and `--divider` (D100) are set per theme in `:root` and `[data-theme="dark"]` (CLAUDE.md: colours come from custom properties; themes swap only variables). No colour literal appears outside the token blocks. All cards share `--card-radius` (10px): `.controls`, `.board-card` and the short-landscape panel (which is `.controls`), so no card is left at the old 4px beside a 10px one. Each selector that v6.5 touches keeps **one** rule per property: the two `.layout-portrait .header { margin-bottom }` rules of v6.4 (12px at ≈ line 240, overridden by 6px at ≈ line 625) become one. | One place to tune the room later (the "Generous" step would be a change of token values only). The mockup rounded only the board card; a 4px controls card next to a 10px board card reads as two styles. Duplicate rules are how the dead 12px crept in. |
| D94 | **The portrait fit reads the spacing it must leave, instead of hard-coding it.** `geometry()` computes `above = header margin-bottom + board card border-top-width + board card padding-top` from `getComputedStyle`, and `room` from a separate token, `--fit-room` (read from the board card's computed style), and `avail = Hv − Hh − above − room − 66` (was `Hv − Hh − 6 − 8 − 4 − 66`). `--fit-room` is the breathing space left between the bottom of the board and the bottom of the visible area; it is defined as `var(--board-pad-top)` (12px), so by default the board has the same room below it as above it inside its card, but it can be tuned on its own. The card's bottom padding is **not** counted: the scale strip sits between the board and the card's bottom edge, below the fold in portrait (D-B4), so the old formula's "+4 bottom padding" only ever left slack. The board card is pinned once in `setup()` as `E.boardCard`, not looked up on every pass. Everything else in §7's formula stands (`mMax`, `mEq`, the 24px floor and fallback, the blend test, font sizes, D35, D36, D37). With the v6.5 values: `above` 25, `room` 12 (v6.4 effectively left 7px below the board). | The user chose "keep 15 frets on screen", so the fit must subtract the new space exactly. Reading computed values keeps CSS and JS from drifting: the mockup's patch subtracted a guessed 30px (16px too much), and a hard-coded constant silently breaks the next spacing change (measured: with v6.4's constant and a 20px card top padding the board overruns the screen by 9px; with D94 the board still ends 12px above the bottom). A separate token makes "room below the board" a design value rather than a side effect of the card's padding. |
| D95 | **The Settings toggle gives 2px a side so line 1 still fits at 360px.** `#settingsToggle` padding becomes `2px 4px` (was `2px 6px`, D-B51) at every portrait width. Measured at 360×640 (test environment): with the wider margins alone the toggle is 183.7px, its lines' box 149.7px, and the defaults' line 1 ("A · Minor pentatonic", 150.7px at 13px) wraps, so the header grows to 77px (the mockup's three lines). With 4px padding the lines' box is **153.7px** (v6.4: 154.5) and line 1 is on one line. The toggle stays ≥ 44px tall, its plate, chevron, gap and text sizes are unchanged. **Header height:** 67px at the defaults in portrait and wide (63 + the 2 × 2px of the chosen header padding); with the stress state 76px at 360 and 77px at 375–430 (v6.4: 72/73), i.e. the same line layout as v6.4 plus 4px everywhere. The toggle's text sizes and line counts equal v6.4's at 360, 390 and 430 wide in the defaults, stress and 8-chip states, except line 1 at 375×548 (defaults) and 412 wide (8 chips): half a step smaller (14.5 → 14px; 17 → 16.5px). **Supersedes** D-B51's 6px and D84's "toggle ≥ 185px at 360" budget (the budget is now the lines' box ≥ 151px). | Of six ways measured (§7h), this is the only one that keeps the user's full margin round the logo and the toggle, the brand's size (D84) and the 8px gaps, at the cost of 2px inside the plate, where it isn't seen as crowding. |
| D96 | **Short landscape: the card from 700px wide, at no cost in height (critic, v6.5).** The gate is width only, `@media (min-width: 700px)`: Safari's landscape viewport with its bars showing is about 330–380px tall (a 390-tall iPhone gives about 340–365), so a height gate would hide the card on the phones it is for. Height is paid for instead: the card's 2px border and `2px` top and bottom padding (6px in all) are exactly what the body padding (8 → 6px, twice) and the bar-to-card gap (6 → 4px) give back, so the page's total height equals v6.4's at every size and **no viewport scrolls more than in v6.4**. The width comes from the 18px sides and the card's 10px side padding; below 700px wide there is no width to spare, so the v6.4 short layout stands there (8px padding, no card). Measured (§7h): at 844×340 v6.4 already scrolls 16px, and so does v6.5; at 844×365, 932×380 and 844×390 neither scrolls; 640×360 and 667×330 keep v6.4's look and numbers (667×330 scrolls 26px in both). The board sits 1px higher than in v6.4 and 21px further from each side. | AC9 (whole board, no scroll, where v6.4 had none) outranks vertical room, and on a landscape phone the side room is what the user sees as breathing space; the height there is already spent on the six strings. The Soft mockup's 10px body padding and 6px card padding would add 18px of height and make 844×365 scroll 9px. |
| D97 | **Wide board card padding `clamp(16px, 2vw, 24px)`, not a flat 24px.** 16px up to 800px wide (as v6.4), rising to 24px at 1200px and above (as the mockup at 1440). With a flat 24px, a 768px tablet loses 2px of marker (31 → 29) and Diminished (W-H)'s 8 chips wrap to two rows; with the clamp it loses 1px (31 → 30) and every chip row equals v6.4's at 700, 768 and 1440 wide. | The mockup only showed 1440×900. Tablets have less width to give, and D90's strip-row fit should not regress. |
| D98 | **The board card's shadow, both themes, every layout with a card.** `--card-shadow`: light `0 1px 3px rgba(0, 0, 0, .08)` (the mockup's); dark `0 1px 3px rgba(0, 0, 0, .4)` (the mockup's .08 is invisible on `#15100c`; .4 gives the same faint lift). It is on `.board-card` in portrait, wide and short landscape from 700px wide (D96); the controls card and the panel keep theirs (none / `--shadow`). The shadow is decorative and never carries a boundary: the 1px `--border` edge stays. | The mockup showed the shadow on the portrait card only; one rule for the board card wherever it is a card is simpler and reads as the same object at every size. |
| D99 | **Header top: `calc(var(--header-y) + env(safe-area-inset-top))`, sides `max(var(--page-x), env(…))` (critic, v6.5).** Where there is a top inset (a notch or Dynamic Island with the page under the status bar, e.g. a Home Screen web app in portrait), the header's content gets its 10px of room *below* the inset; v6.4's `max(8px, inset)` put the toggle right under the status bar. In Safari's browser UI the top inset is 0, so nothing changes there (67px). The sides keep `max()`: a side inset (landscape notch) is already empty space beside the content, so adding the margin to it would only take width from the board. The short-landscape bar keeps `max(var(--short-y), env(safe-area-inset-top))` (landscape has no top inset). The portrait fit reads the header's height, so a taller header with an inset is fitted automatically. | Room around the toggle is what the user asked for; under a status bar it must be measured from the bar, not from the screen edge. |
| D100 | **v6.5: a divider between the brand and the Settings toggle in portrait (user's choice "A · Divider", from `docs/screenshots/header-options.png`).** The user, on the v6.5 draft: "the space and proper breathing room between the logo and the top dropdown still feels unresolved". In portrait, `.header-inner`'s gap becomes 0 and the brand (logo + name) gets `align-self: stretch`, a 1px right border in the new `--divider` token, and equal padding-right and margin-right of `--divider-x` = `clamp(10px, calc(10px + (100vw - 360px) * 4 / 70), 14px)` (10px at 360, 10.8 at 375, 11.7 at 390, 13 at 412, 14 from 430). The divider runs the header's full content height (44px at the defaults). **The portrait brand becomes fluid:** `clamp(15px, calc(15px + (100vw - 375px) * 2 / 15), 17px)`: 15px up to 375 wide, 17px from 390 (still bold italic, one line, never hidden, D84's other rules stand). Wide and short landscape are unchanged (no divider; brand 24px / 20px). **Limit: classic scrollbars** (the kind of limit D-B51 records). Both clamps use `100vw`, which includes a classic scrollbar's gutter (`scrollbar-gutter: stable`, e.g. desktop Chromium in a narrow window, no phone emulation) while the header loses those 15px. Measured non-emulated (defaults): header **77px** with line 1 on 2 lines at 360×640, 375×548 and 390×664 (m 26 at 390×664), 67 at 430×740; the v6.5 draft (`fin2`) gives 77 / 67 / 67 / 67. Accepted: phones use overlay scrollbars and are not affected; on a desktop the portrait layout appears only in a window under 700px wide. **Option, not adopted:** container query units: `.layout-portrait .header { container-type: inline-size }` and `100cqw + 2 * var(--page-x)` in place of `100vw` in both clamps (`fin6.html`) measure gutter-independent: non-emulated 77 / 67 / 67 / 67 (= the draft) and phone-emulated identical to `fin5`; it adds size containment to the header, so it would need its own regression pass. Measured on `scratchpad/v65m/fin5.html` (test environment): the header is **67px with the defaults and line 1 on one line at every portrait width from 360 to 699** (each 1px step checked); stress state 76/77px and marker sizes exactly as the v6.5 draft (D95); clearances in §7h. **Supersedes** D84's "17px at every portrait width" and its "one portrait size" reason, the 8px logo-to-toggle gap of D95's budget, and the line-1 sizes D95 lists for 375–430 (now §7h's table). | The mockup's fixed 14px either side (29px with the line, against 8px before) costs the toggle 21px: at 360 wide line 1 wraps and the header grows to 77px, which the user's "Keep 15 frets" choice can't afford. Of the nine variants measured (§7h), scaling the spacing with the width and taking 2px off the brand below 390 is the only one that keeps 67px everywhere with ≥ 10px of clear room on each side of the line. Below 390 the room the brand gives up goes to the toggle, which therefore stays 194.9px wide from 375 to 390, so 375-wide phones keep v6.5's line-1 size (14px). `--border` (1.28:1 light, 1.42:1 dark on the header) was too faint for a lone hairline; the divider is decorative and needs no 3:1, but should read at a glance, so it gets `--control-border` at reduced alpha (≈ 1.9–2.0:1). |
| D101 | **v6.6: short landscape does not reserve the bottom safe-area inset.** The body's bottom padding in short landscape is `var(--short-y)` (6px) from 700px wide and `8px` below, with no `env(safe-area-inset-bottom)`. Top, left and right keep their `max(…, env(…))`. | The 21px landscape home-indicator inset alone costs 15px on a real iPhone, and honouring it makes the fit impossible at 844×340 even with 40px strings (measured: 1px of scroll; 11px at 844×330). Apple's guidance is to keep *interactive* controls out of the home-indicator area; content may run under it. What sits there now is the card's bottom edge and the lower part of the fret-number row, which is text, not a control. The lowest peg stays ≥ 21px above the viewport bottom in every fitted case (AC191), so no control enters the inset. |
| D102 | **v6.6: the short-landscape board is fitted to the visible height.** In `geometry()`'s short branch, `chrome` = body padding top + bottom + header `offsetHeight` + header margin-bottom + card border top + bottom + card padding top + bottom, all from the computed styles (as D94); `avail = Math.floor(fitHeight()) − chrome`; `S = max(SHORT_S_MIN, min(44, floor((avail − 20) / 6)))`; fret-number row `R = max(20, min(26, avail − 6·S))`; board height `6·S + R`. | "Ever so slightly smaller", only as much as needed: the row is trimmed before the strings, S never exceeds today's 44 and R never today's 26, so wherever v6.5 fitted (e.g. 844×365, 844×390, 640×360) the board is byte-identical. Reading the chrome from styles keeps the fit right if spacing tokens change, and picks up D101 (and any future inset rule) by itself. |
| D103 | **v6.6: markers and labels follow S, with floors.** `m = max(28, min(32 (mBase), S − 10, floor(F/15) − 6))` (the portrait rule's `S − 10`, so neighbouring strings' markers keep ≥ 10px between them, as today's 12px); label font unchanged (`max(13, min(16, round(0.44·m)))` → 14px at m 32, 13px at m 30, 29, 28); fret numbers stay 14px, centred `R/2 + 2` below the wood (15 at R 26, as today). | Legibility: no label below 13px (landscape `fontMin`), no marker below 28px (today's floor at 640×360). At S 40 the marker is 30px, 2px smaller than today. |
| D104 | **v6.6: pegs are `min(44, S)` tall, centred on their string.** Set inline in `render()` (`height` and `min-height`; the CSS `min-height: 44px` stays for portrait and wide), width unchanged (`TC − 6` = 50px). `SHORT_S_MIN` is a constant in the data tables at the top of the script: **40: the user chose option b** ("b · Down to 40px", asked with `docs/screenshots/v6.6-landscape-fit-options.png`), which grants the landscape-only exception to CLAUDE.md's 44×44 rule for the string pegs. | Pegs sit one per string, edge to edge, so their height cannot exceed S. Option b's floor: 40×50px is 91% of the 44px target and far above WCAG 2.2 SC 2.5.8 (AA, minimum 24×24 CSS px, or spacing so a 24px circle on each target does not overlap another); it does not meet SC 2.5.5 (AAA, 44×44) or CLAUDE.md's ≥ 44×44, so it needs the user's exception, landscape-only and only on screens under ~356px of visible height. Below 40 the page scrolls instead of shrinking further. |
| D105 | **v6.6: the D37 latch governs the landscape fit too.** `fitHeight()` is unchanged; it is now also read in short landscape. It latches per width and orientation, follows every shrink (after the 350ms height-only debounce; not while pinch-zoomed or while a `<select>` has focus) and ignores growth of ≤ `FIT_REGROW` (150px). | Safari's bars showing and hiding change the visible height by ~30–50px: a shrink re-fits once to the new minimum; the bars hiding never regrows the board, so scroll jitter never rebuilds it (measured: 340 → 380 → 345 → 390 → 340 keeps the same geometry key; 340 → 330 rebuilds once; back to 340 keeps it). A rotation re-measures, and **400ms after any width change (a rotation) the latch is cleared and the fit re-read once** (critic, v6.6): an in-between height reported mid-rotation could otherwise latch an undersized board that the ≤ 150px regrow rule would never undo (measured: 390×844 → 844×300 → 844×365 left S 40 / R 20 without the re-read, S 44 / R 26 with it, 3 of 3 rotations). Known, as in portrait: a desktop window made taller by < 150px keeps the smaller board until its width changes. |
| D106 | **v6.6: scope.** Only the short layout's bottom padding (D101), the short branch of `geometry()`, the landscape fret-number `y`, the landscape peg sizing and one new state field `fitShort` (`{ chrome, avail, S, R }`, declared beside `fitChrome`, for the tests) change. Portrait, wide, the markup rules, colours, the strip row, Export PDF and the PDF are unchanged. | Keep the change as small as the request. Measured on the scratch build: `#boardSvg` markup, peg rects and page scroll identical to v6.5 at 360×640, 390×844, 768×1024, 1440×900, 844×390, 844×365, 932×380 and 640×360; panel rect and internal scroll identical at 844×340, 844×330 and 932×350 (in Chromium, where the insets are 0). **The open panel changes in one value (critic, v6.6):** `max-height: calc(100dvh − max(8px, env(safe-area-inset-top)) − max(8px, env(safe-area-inset-bottom)))` (was `calc(100dvh − 16px)`, which ran 13px into a 21px home-indicator inset); its `top` is unchanged, it still scrolls inside. With both insets 0 the value is the same as before. Also new: the 400ms rotation re-read in the resize handler (D105). |
| D107 | **v6.6: option a's extra trims are not specified.** Trimming the body top padding (6 → 4), the bar gap (4 → 2) and the card's vertical padding (2 → 0) would save 8px more but still leaves 844×340 2px short and 844×330 12px short with 44px pegs, and takes back the breathing room the user asked for in v6.5. | Measured (`a+` in §7i); recorded so the trade is visible. |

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

**Colour tokens (v3, D21–D23).** All colours are CSS custom properties. Ratios are WCAG contrast ratios, computed from the hex values. **v6:** the chrome rows of this table are superseded by §7c (D60); the marker rows (`--note-*`, `--root-*`) are unchanged. **v6.2:** the marker rows and `--chip-edge` are superseded by §7e (D76, D77).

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

The marker tokens are the same in both themes because the board is rosewood in both. The `--header-glass` alpha must never drop below .80. **v6:** .92 (§7c).

**Markers:**
- Marker diameter is `clamp(28px, …, 36px)` (D-B2 applies). Labels are 13–16px bold. **Portrait fit mode (D34):** markers can go down to 24px, with labels at least 12px bold.
- Non-root markers are mint circles with a 1px `rgba(5,46,31,.35)` edge. Roots are violet rounded squares (**v6.2:** brass circles with a 1px `rgba(42,29,20,.35)` edge and garnet squares, §7e) (`rx` = 22% of the size) with a 2px `--root-ring` stroke.
- **Gloss (D29):** gradients are defined once in the board layer's `<defs>` and shared by every marker. **v6.1:** replaced by the domes, drop shadow and rim of §7d (D69, D70); the numbers below are v3's.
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
- Portrait and wide layouts: `position: sticky; top: 0; z-index: 5`, `padding-top: max(8px, env(safe-area-inset-top))`, a `--header-glass` background, `backdrop-filter: blur(14px) saturate(140%)` (plus `-webkit-`), and a hairline `--border` bottom edge. **v6:** a 3px double `--border` rule instead of the hairline (D66).
- `@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px)))` → a solid `--surface` background.
- A ResizeObserver writes the header height to `--header-h`, and `html { scroll-padding-top: calc(var(--header-h) + 8px) }`, so focused or scrolled-to elements never sit under it.
- Short landscape keeps its existing 44px summary bar (the §5 budget is unchanged) with the same glass styling. **It is not sticky** (`position: static`): that layout fits on one screen, so there is nothing to scroll past.
- **Z-order:** header 5 (enough to sit above the board while sticky), panel scrim 10, settings panel 20. When the short-landscape panel is open, the header sits **below** the scrim and stays inert (D-B6).

**Theme:** `:root` holds the light tokens and `[data-theme="dark"]` overrides them. The 3-state segmented toggle (System / Light / Dark) persists, and System mode follows the OS live. Colour transitions are 150ms and are switched off under `prefers-reduced-motion`. The pre-paint theme script (D-B7) is unchanged.

**Portrait fold and fit (v4, D31–D37):**
- **Header row (portrait):** `[logo] Neckmap [Settings toggle →]`. The toggle is `<button type="button" id="settingsToggle" aria-expanded="false|true" aria-controls="controls">`, at least 44px tall, and fills the rest of the row (about 195px at 360 wide).
  - Its content is two lines plus a chevron. Line 1 is "Key · Scale" (16px, bold). Line 2 is the tuning name (14px). **v6:** line 1 is the serif at 17px, the toggle is exactly 44px tall and underlined, not boxed (D64, D66, §7c).
  - Both lines use `--text`, not `--muted`. Muted text over the dark glass drops to 3.52:1 when white content scrolls behind it.
  - Each line truncates with an ellipsis. **v6.1:** no ellipsis; each line shrinks, then wraps (§7d, D72). The full summary is in the accessible name ("Settings: A, Minor pentatonic, Standard tuning") and in `title`.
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
- **Theme toggle in portrait:** a "Theme" field, last in the card, with the same 3-state segmented control. **v6:** last again, since Export PDF leaves the card (D67); the order is …Labels, Spelling, Theme.
- **Fit formula (portrait):**
  - `Hv` comes from D37. `Hh` is the header's `offsetHeight` (about 61px including its border). 6px header margin, 4px board-card padding at the top and bottom, and a 4px safety margin.
  - `avail = Hv − Hh − 6 − 8 − 4 − 66`, where 66 = peg row 46 + open-column extra 8 + nut 8 + end pad 4. **v6.5 (D94):** `avail = Hv − Hh − above − room − 66`, with `above` (header margin-bottom + card border-top + card padding-top) and `room` (card padding-top) read from the computed styles; §7h.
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

**Chrome:** on wide layouts, the sticky header holds the logo (rosewood tile with a mint dot and a violet square, D21), "Neckmap" and the theme toggle. In portrait it holds the logo, "Neckmap" and the Settings toggle, and the theme toggle moves into the card (D32). The spelling control stays in the controls card (D-B1). A system font stack, no web fonts. **v6:** plus a system serif stack for display text (D62, §7c); still no web fonts.

## 7a. PDF export (v5, D41–D48)

**Trigger.** `button#exportPdf` (D48; **v6:** placed and styled per D67, handler unchanged). Its handler reads `app.state`, picks the paper size (D44), calls `buildPdf(app.state, { date: new Date(), paper })`, and saves the bytes (D42). It never calls `render()` or `saveState()` and changes no DOM outside the temporary `<a>`.

**File name.** `neckmap-${slug(keyName)}-${slug(scale.name)}-${slug(tuningName)}.pdf` (**v6.3:** the prefix is `stringshift-`, from `pdfSlug(APP_NAME)`, D85; e.g. `stringshift-a-minor-pentatonic-standard.pdf`), where `slug(s)` = replace each `#` with `-sharp`, lower-case, turn every run of other non-`[a-z0-9]` characters into one `-`, and trim `-` from both ends. The key is first written in words for flats: `Bb` → `B-flat`, so a key never loses its accidental. The tuning name is the preset name or "Custom". The **tuning name** is the preset's display name (or "Custom") through the same `slug`, with no other changes: "Eb Standard" → `eb-standard`, "DADGAD (Dsus4)" → `dadgad-dsus4`, "F# F# F# F# E B" → `f-sharp-f-sharp-f-sharp-f-sharp-e-b`. Only the key gets the flat-in-words rule, because "eb" is unambiguous inside a tuning name but a bare key "b" could be B or a flat. The whole name is capped at 120 characters before `.pdf`. Examples:
- A, Minor pentatonic, Standard → `neckmap-a-minor-pentatonic-standard.pdf`
- C#, Natural minor (Aeolian), Drop C# → `neckmap-c-sharp-natural-minor-aeolian-drop-c-sharp.pdf`
- Bb, Major (Ionian), F# A E G# A E → `neckmap-b-flat-major-ionian-f-sharp-a-e-g-sharp-a-e.pdf`

**Paper (D44).** Letter landscape `[0 0 792 612]` or A4 landscape `[0 0 841.89 595.28]`. Margins 36pt on every side. The content box is `W = pageW − 72` wide (720 / 769.89) and `Hc = pageH − 72` tall (540 / 523.28). All positions below are in pt, **top-down from the content box's top-left** (the writer converts: `x_pdf = 36 + x`, `y_pdf = pageH − 36 − y`). Every vertical position is chosen to fit `Hc = 523.28`; only the footer is anchored to the bottom.

**Palette (D43).** **v6: replaced by the "PDF paper" table in §7c (D68).** Every hex colour named in §7a below (board block, pages, position boxes) maps by its role to that table: `#0f172a` → text, `#475569` and `#64748b` → muted, `#6d28d9` → caption, `#cbd5e1` → hairline or inlay, `#f1f5f9` → board face, `#ffffff` open column → open column, `#94a3b8` → wire, `#64748b` strings → string, `#334155` → nut, `#e9eef5` → pill. The v5 table is kept for history. v5: only these colours appear in the content streams:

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

No gloss, glow or shadow: flat shapes print cleanly. **v6.1:** markers get opaque radial shadings, still no glow or shadow (§7d, D75). Roots stay rounded squares (corner radius 22% of the size) and notes circles (D19). There is no root ring: on the light board the violet already stands out.

**Fonts and text.** **v6 (D68):** four fonts: `/F1` Helvetica, `/F2` Helvetica-Bold, `/F3` Times-Italic, `/F4` Times-Bold, all as below; the width tables gain Times-Italic and Times-Bold (§7c, "PDF paper"). v5: `/F1` = Helvetica, `/F2` = Helvetica-Bold, both `/Type1` with `/Encoding /WinAnsiEncoding`, not embedded. Strings are WinAnsi-encoded, then written as PDF literal strings with `\`, `(` and `)` escaped and every byte ≥ 0x80 written as an octal escape (`·` → `\267`), so the file is 7-bit ASCII after its second line. Centring and right-alignment use two width tables (Helvetica and Helvetica-Bold; codes 32–126 plus 0x96 (–), 0x97 (—) and 0xB7 (·); units of 1/1000 em), as `const` arrays in the data tables. **The builder generates them with a script from `reportlab.pdfbase._fontdata`** (Adobe's Core14 AFM metrics, installed in the build environment), **not from memory**, and pastes the output. Minimum text size anywhere is 7pt.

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
- "Neckmap", Helvetica-Bold 18 `#0f172a`, x 32, y 18. **v6:** Times-Italic 20, text colour, same position.
- Key · scale, Helvetica-Bold 15 `#0f172a`, x 0, y 46: "A · Minor pentatonic". **v6:** Times-Bold 16, text colour, same position.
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
- Compact header: the logo at 16 × 16 at (0, 0); "Neckmap", Helvetica-Bold 12 `#0f172a`, x 22, y 12; then, 12pt after it, Helvetica 10.5 `#475569`: "A · Minor pentatonic · Standard". **v6:** "Neckmap" in Times-Italic 13, text colour; the line after it starts 12pt after its Times-Italic width and stays Helvetica 10.5, muted.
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

**File structure.** `%PDF-1.4`, then a binary comment line: `%` followed by the four **bytes** `0xE2 0xE3 0xCF 0xD3` (one character each in the byte string, not UTF-8-encoded text). **v6 objects (D68):** 1 Catalog, 2 Pages, 3 `/F1` Helvetica, 4 `/F2` Helvetica-Bold, 5 `/F3` Times-Italic, 6 `/F4` Times-Bold, 7 page 1, 8 its content, 9 page 2, 10 its content, 11 Info; the trailer has `/Size 12 /Root 1 0 R /Info 11 0 R`; each page's `/Resources << /Font << /F1 3 0 R /F2 4 0 R /F3 5 0 R /F4 6 0 R >> >>`. Each content stream starts with the full-page paper fill. Otherwise as v5. v5 objects: 1 Catalog, 2 Pages (`/Count 2`), 3 `/F1`, 4 `/F2`, 5 page 1, 6 its content stream, 7 page 2, 8 its content stream, 9 Info (`/Title` "Neckmap · A Minor pentatonic · Standard", **written as a UTF-16BE hex string with a byte-order mark**, `<FEFF…>`, so every character survives whatever its encoding; `/Creator` and `/Producer` "Neckmap", `/CreationDate` from the `date` argument in local time, `D:YYYYMMDDHHmmSS`). Each page has `/MediaBox`, `/Resources << /Font << /F1 3 0 R /F2 4 0 R >> >>` and `/Contents`. Streams are uncompressed with exact `/Length`. A classic `xref` table (one 20-byte entry per object, offsets in bytes), a `trailer` with `/Size 10 /Root 1 0 R /Info 9 0 R`, `startxref`, `%%EOF` and a final newline. Numbers are written with at most 2 decimals, trailing zeros and "-0" removed. The output is built as a string of byte-sized characters and turned into a `Uint8Array`. Expected size 40–100 KB; the limit is 150 KB.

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

## 7c. Visual design v6 (Luthier, D59–D68)

**Scope.** CSS and a small markup change around the board. Not changed: the board SVG and its markup, the marker and board tokens, the layouts (D2), the fold (D31–D33), the fit formula (D34–D37), the short-landscape budget (§5), the tunings (§6) and the PDF's layout (§7a). The PDF's colours and heading fonts follow the new look (D68, "PDF paper" below). One `render()` path, as before. No headline above the board (D59).

**Colour tokens (D60).** Light in `:root`, dark in `[data-theme="dark"]`. Ratios are WCAG contrast ratios from the hex values. "Glass worst" is `--header-glass` composited over the darkest content that can scroll under it in light (the `#2a1d14` peg) and the lightest in dark (white, standing in for the bone nut and mint markers; the dark-mode pegs stay dark, so they are not the worst case); blur and saturation are ignored, which only makes the real case better. "Grain worst" is the page background under a grain speck at full strength: over `--bg` in light (the glow is lighter there, so `--bg` is the worst case) and over `--bg-glow` in dark (the glow is lighter than `--bg`, and the white specks lighten it further). Composites are computed in floating point (critic, v6).

| Token | Light | Dark | Checks (light / dark) |
|---|---|---|---|
| `--bg` | `#f3ede3` | `#15100c` | text 14.04 / 15.16; muted 5.79 / 7.65 |
| `--bg-glow` | `#f7f2ea` | `#1c1510` | top glow (decorative); muted on it 6.05 / 7.31 |
| `--surface` (cards, panel) | `#fbf8f2` | `#1d1611` | text 15.43 / 14.34; muted 6.36 / 7.24 |
| `--surface-2` (panel close, hover fills) | `#f3ede3` | `#251c15` | text 14.04 / 13.42; muted 5.79 / 6.77 |
| `--text` | `#2a1d14` | `#efe5d6` | glass worst 12.05 / 12.47; grain worst 12.59 / 11.35 |
| `--muted` | `#6b5848` | `#b5a28b` | glass worst **4.97** / 6.29; grain worst 5.19 / 5.73 |
| `--border` (decorative rules, card edges) | `#ddd2c1` | `#3a2d22` | 1.41 / 1.34 on surface; never the only boundary of a control |
| `--control-border` (select and toggle rules) | `#8c7a66` | `#8f7a62` | surface 3.89 / 4.36; bg 3.54 / 4.61; grain worst 3.18 / 3.45; glass worst **3.04** / 3.80 (needs 3:1) |
| `--accent` (tab underline, links, active) | `#7a4e12` | `#d9a84e` | as text: surface 6.77 / 8.22, bg 6.16 / 8.69, glass worst 5.29 / 7.15, grain worst 5.53 / 6.50 |
| `--on-accent` | `#fff8ec` | `#1d1408` | on accent 6.80 / 8.36 (kept for any filled accent use) |
| `--focus` (3px ring, 2px offset) | `#7a4e12` | `#d9a84e` | surface 6.77 / 8.22; bg 6.16 / 8.69 |
| `--peg-bg` / `--peg-text` | `#2a1d14` / `#f3ede3` | `#2e231a` / `#efe5d6` | peg text on peg 14.04 / **12.29**; the peg against the card 15.43 / 1.17 (dark: see "Pegs" below) |
| `--peg-bg-hover` | `#45311f` | `#3a2d22` | peg text on it 10.53 / 10.67; the hover border is `--accent` (dark: 6.12 against the hover fill) |
| `--fretnum` / `--fretnum-strong` | `#6b5848` / `#2a1d14` | `#b5a28b` / `#efe5d6` | on surface 6.36 / 7.24 at minimum |
| `--header-glass` | `rgba(243,237,227,.92)` | `rgba(21,16,12,.92)` | glass worst composites `#e3dcd2` / `#28231f`; alpha must stay ≥ .92 |
| `--scrim` | `rgba(42,29,20,.45)` | `rgba(8,5,3,.62)` | — |
| `--shadow` (short-landscape panel only) | `0 8px 24px rgba(42,29,20,.16)` | `0 12px 32px rgba(0,0,0,.6)` | — |
| `--chip-edge` | `#047857` | `rgba(5,46,31,.35)` | light: 5.17 on surface (mint alone 1.44); dark: mint is 11.72 on the card. **v6.2:** `#7a4e12` in both themes (D77, §7e) |
| `--chevron` | data URI, stroke `#6b5848` | data URI, stroke `#b5a28b` | as `--muted` |
| `--grain` | data URI, dark specks, alpha ≤ .05 | data URI, light specks, alpha ≤ .09 | see "Grain worst" |
| `--font-serif` | `"Iowan Old Style", "Palatino Linotype", Palatino, Georgia, "Noto Serif", "DejaVu Serif", serif` | same | — |
| Marker and board tokens (`--note-*`, `--root-*`, `--marker-shadow`, `--board-shadow`) | unchanged (§7) | unchanged | AC38, AC40. **v6.2:** `--note-*` and `--root-*` per §7e |

The violet root chip on the dark card is 3.14:1 as a shape, and it keeps its 2px `#ede9fe` ring (13+:1 there). The header logo's hard-coded colours are unchanged: it already shows rosewood, mint and violet, and it reads well on parchment. **v6.2:** the garnet root chip is 2.42:1 on the dark card and its `#f6dfc0` ring 13.82:1; the logo's dot and square take the marker tokens (D78, §7e). (The PDF logo, `pdfLogo()`, keeps its shapes and takes its colours from the PDF palette: wood, mint and violet as before, its nut, wires and strings in the new warm face, wire and hairline colours; see "PDF paper".)

**Pegs (user's answer: "Stay dark").** Light-mode pegs are as above (walnut fill, cream letters). In dark mode the pegs stay dark with light letters, as in v5.1, in warm espresso values instead of v5.1's slate (`#2a3650` / `#36446a` / `#e2e8f0`):
- Peg text on the peg: **12.29:1** (hover **10.67:1**), over AA.
- The peg fill against the dark card (`--surface` `#1d1611`) is only **1.17:1**, and 1.23:1 against `--bg`. That is accepted and need not reach 3:1: the peg's light letter is what identifies the control and is 12.29:1, the six pegs sit in a fixed row above the strings, and hover adds the `--accent` border. The v5.1 slate pegs were 1.41:1 against their card and were accepted for the same reason. The peg border stays transparent (D-B16).
- **Focus ring:** the global 3px `--focus` outline with a 2px offset, so the ring sits on the card, not on the peg. Dark: `#d9a84e` is **8.22:1** on the card, 8.69 on `--bg` and **7.04:1** against the peg itself (≥ 3:1 on both sides). Light: 6.77 on the card; against the walnut peg it is 2.28, but the 2px card-coloured gap separates them, so the ring's surroundings are the card (≥ 3:1 holds).

**Page background (D61).**
- `body { background-color: var(--bg); background-image: var(--grain), radial-gradient(ellipse at top, var(--bg-glow), var(--bg) 60%); background-repeat: repeat, no-repeat; background-size: 180px 180px, 100% 900px; background-position: 0 0, center top; background-attachment: scroll, scroll; }`. That is **two image layers** over the `--bg` colour, and the v3 `fixed` goes.
- **Glow size (critic, v6):** without `fixed`, an unsized gradient would stretch over the whole body, so a long portrait page would show a faint, very tall glow. The glow is therefore a fixed-size layer, 100% wide and **900px** tall, at the top of the page, `no-repeat`. Below 900px the page is plain `--bg` (under the grain). The 60% stop ends well inside that box, so there is no visible edge.
- The tile: `<svg xmlns=… width="180" height="180"><filter id="n"><feTurbulence type="fractalNoise" baseFrequency=".85" numOctaves="2" stitchTiles="stitch"/><feColorMatrix values="…"/></filter><rect width="100%" height="100%" filter="url(#n)"/></svg>`, URL-encoded. The colour matrix sets RGB to black (light) or white (dark) and scales the noise into alpha so that **no pixel's alpha exceeds .05 (light) or .09 (dark)**. The builder may tune `baseFrequency` and the matrix by eye within those caps.
- No grain on cards, the panel or the board. The grain shows on the page around the cards, under the translucent header and around the short-landscape board.
- AC33's "no `feTurbulence` in the DOM" still holds: the grain is a CSS image, not a DOM element.

**Type (D62).**

| Element | Font | Size / weight / style | Colour |
|---|---|---|---|
| Brand "Neckmap" (**v6.3:** "Stringshift") | serif | 24px wide, 20px portrait and short (**v6.3:** 17px portrait, D84; **v6.5:** 15px up to 375 wide → 17px from 390, D100); 700 italic; letter-spacing −.01em | `--text` |
| Tagline (wide only) | serif | 16px, 400 italic | `--muted` |
| Tuning, Key, Scale selects (selected value) | serif | 18px, 400 | `--text` |
| Settings toggle line 1 | serif | 17px, 700, line-height 1.2 | `--text` |
| Settings toggle line 2 | sans | 14px, 500, line-height 1.2 | `--text` (v4 reason: muted fails over the dark glass) |
| Short-landscape summary | serif | 17px, 600, one line, ellipsis (**v6.1:** shrinks, then wraps, §7d) | `--text` |
| Panel heading "Settings" | serif | 20px, 700 italic | `--text` |
| Field labels and legends, strip title, Export button (**v6.4:** not the Export button, D87) | sans | **13px**, 700, upper case, letter-spacing .16em | `--muted` |
| Tab text (Labels, Spelling, Theme) | sans | 16px, 600 (selected and unselected alike, so widths don't jump) | unselected `--muted`, selected `--text` |
| Chip interval labels | sans | 14px, 700 (unchanged) | `--muted` |
| Footer | serif | 15px, 400 italic | `--muted` |
| Pegs, marker labels, fret numbers, body | sans | unchanged | unchanged |

**Header (D66).**
- Portrait and wide: sticky glass as D28, `border-bottom: 3px double var(--border)` (two 1px lines with a 1px gap), the `@supports` fallback to `--surface` kept.
- **Portrait height stays 63px**: padding 8 + toggle 44 + padding 8 + rule 3. Wide: 8 + 44 + 8 + 3 = 63 (was 61). **v6.5:** padding 10 + 44 + 10 + 3 = **67** in both (D92, D95).
- Short landscape: unchanged, 44px, no rule, not sticky, transparent over the page.
- Wide header contents: brand, tagline, then the theme tabs at the right (icons plus words).

**Fields (D63).** `#presetSelect`, `#keySelect`, `#scaleSelect`:
- `background-color: transparent`, the `--chevron` image at `right 2px center`, `padding: 0 28px 0 0`, `border: 0; border-bottom: 1.5px solid var(--control-border); border-radius: 0`, `min-height: 44px`.
- Hover (only under `(hover: hover)`): the bottom rule turns `--text`. Focus: the global 3px `--focus` outline with a 2px offset.
- At device-pixel-ratio 1 Chromium paints the 1.5px rule as 1px; that is fine, the colour carries the 3:1.
- `select.peg` keeps its pill: radius 10px, `--peg-bg` fill, `--peg-text`, hover `--peg-bg-hover` with an `--accent` border.
- Labels sit above their field with a 4px gap.

**Tabs (D64).** `.seg-opts`: no background, `border-radius: 0`, `box-shadow: inset 0 -1px 0 var(--control-border)` (the group baseline, in the control colour so the set reads as a control: ≥ 3:1 per the table; critic, v6). Each `label > span`: at least 44×44, `padding: 0 12px`, transparent, `border-radius: 0`. Checked: `color: var(--text); box-shadow: inset 0 -3px 0 var(--accent)`. Unchecked: `color: var(--muted)`; hover (hover devices only) `--text`. Keyboard focus: the existing 3px `--focus` outline on the span. The colour and underline transitions are 150ms and `0s` under reduced motion. In the short bar the theme tabs show icons only, as now, inside the 44px.

**Settings toggle and summary button (D64).** Both: `background: transparent`, no `backdrop-filter`, no box border, `border-bottom: 1.5px solid var(--control-border)`, `border-radius: 0`, the chevron in `--muted`. The Settings toggle: `height: 44px`, `padding: 2px 0 2px 4px` (two lines are 20.4 + 16.8px). The summary button: `height: 44px`, one serif line. Their accessible names, behaviour and the chevron's rotation are unchanged (AC64, AC66).

**Cards and chips (D65).**
- `.controls`, `.board-card`: `border-radius: 4px; border: 1px solid var(--border); box-shadow: none; background: var(--surface)`. Padding unchanged (portrait board card `4px 8px`; short landscape board card none). **v6.5:** radius `--card-radius` (10px) for both and the panel; the board card has `--card-shadow` and new padding; short landscape has a board card from 700px wide (D92–D99, §7h).
- Short-landscape panel: radius 4px, 1px `--border`, `box-shadow: var(--shadow)`. The panel close ✕: 44×44, transparent, no border, `--text`, hover `--surface-2`.
- `.chip-dot`: no `background-image`, no `box-shadow`; mint fill with the `--chip-edge` 1px edge; root chips violet with the 2px `--root-ring`, radius 9px (≤ 25%). AC38's colours hold.

**Strip row and Export (D67).** New markup in the board card, after `#boardWrap`:

```
<div class="strip-row" id="stripRow">
  <div class="strip" id="strip" role="group" aria-label="Notes in this scale"></div>
  <button type="button" class="export-btn" id="exportPdf" aria-label="Export PDF">
    <svg aria-hidden="true" …>(14px down arrow, currentColor)</svg><span>PDF</span>
    (v6.4: no aria-label; the span reads "Export PDF", D87, D88)
  </button>
  <p class="export-status" id="exportStatus" role="status"></p>
</div>
```

- `renderStrip` still fills only `#strip`, so the button and status are never rebuilt.
- `.strip-row`: `margin-top: 14px; padding-top: 10px; border-top: 3px double var(--border)`. `.strip` loses its own top border, margin and padding.
- **Export button:** `display: inline-flex; align-items: center; gap: 6px; min-width: 44px; min-height: 44px; padding: 0 6px; border: 0; background: transparent; color: var(--muted)`, 13px bold upper case, letter-spacing .16em, no shadow. Hover (hover devices): `--text`. Active: `--accent`. Focus: the global ring. About 65px wide. **v6.4:** superseded by §7g (D87–D90).
- **Wide (including 768×1024):** `.strip-row { display: grid; grid-template-columns: minmax(72px, 1fr) minmax(0, auto) minmax(72px, 1fr); align-items: center }`. The strip is in the middle column (chips stay centred and wrap if squeezed), the button in the right column with `justify-self: end`, the status on a second row across all columns, right-aligned.
- **Portrait:** `.strip-row { position: relative }`. The strip's title takes the first line on its own (`flex-basis: 100%`, `min-height: 44px`, left-aligned, `padding-right: 80px`; **v6.4:** 136px clear, D90), the chips stay centred below it, and the button sits `position: absolute; top: 10px; right: 0`, on the title line. Measured from the outer edge of the strip row, the button's top is 13px below the top of the 3px rule (3px rule + 10px padding). The status follows the strip, right-aligned.
- **Short landscape:** `.strip-row` is hidden. `render()` appends `#exportPdf` and then `#exportStatus` to the end of `#controls` (after Spelling), where the button spans the grid row with `justify-self: start`. In other layouts it puts them back into `.strip-row` after `#strip`. Moves happen only when the layout changes.
- **Order of the moves (critic, v6).** The v5.1 code places the theme field with `E.controls.insertBefore(E.themeField, E.exportPdf)`, which throws once `#exportPdf` is no longer a child of `#controls`. In v6, `render()` first moves `#exportPdf` and `#exportStatus` to their layout's place, then places the theme field: in portrait `E.controls.appendChild(E.themeField)` (last in the card); elsewhere back to the header as before. In short landscape the theme field is in the bar and Export ends the panel; in portrait the theme field ends the card and Export is in `.strip-row`.
- **Focus across a move.** Before moving, `render()` notes whether `document.activeElement` is `#exportPdf` or the "Download PDF" link inside `#exportStatus`. After the move: if that element is displayed, focus goes back to it. If it is not (wide or portrait → short landscape with the panel closed, so `#controls` is `display: none`), focus goes to `#summaryBtn`, the control that opens the panel holding it.
- No `title` attribute: the accessible name already says "Export PDF", and a hover tooltip on a 13px label would only add noise (critic, v6). The handler, the file name, the share and download paths, the 60s revoke and the "PDF ready: Download PDF" fallback link (D42) are unchanged. The link is 44px tall, `--accent`, underlined.

**PDF paper (D68).** The user chose "Match the new look". Layout, page count, sizes in pt, markers, marked-content tags, ♭/♯ glyphs and file name are as §7a; only these colours and the heading fonts change. `buildPdf` stays pure and still ignores the app's theme (the PDF looks the same whether the app is in Light or Dark).

*Palette.* Only these colours appear in the content streams (the `INK` table in the data section). Ratios are WCAG contrast from the hex values; "page" is `#fbf8f2`, "face" is `#f3ede3`.

| Use | Colour | Check |
|---|---|---|
| Page fill (one `re f` over the whole MediaBox, first in each content stream) | `#fbf8f2` (app light `--surface`) | every channel ≥ 242; no grain, no dark fill |
| Main text (brand, title, legend, summary, "Position n", bold fret numbers) | `#2a1d14` | 15.43:1 on page |
| Muted text (tuning line, labels line, page 2 subtitle, fret numbers, chip intervals, "frets 4–8", footer) | `#6b5848` | 6.36:1 on page |
| Captions ("NOTES", "SCALE NOTES", "POSITIONS", …) | brass `#7a4e12` | 6.77:1 on page |
| Hairlines (under the headers) | `#ddd2c1` | 1.41:1; decorative |
| Board face (both boards and the position boxes) | `#f3ede3` (app light `--bg`) | 1.10:1 against the page; every channel ≥ 227 |
| Open-string column | `#fbf8f2` (the page colour) | — |
| Inlays | `#d3c4ad` | 1.47:1 on face; decorative |
| Board outline, fret wires | `#a08b75` | 2.80:1 on face; decorative, the markers carry the meaning (v5's slate wire was 2.56) |
| Strings | `#7d6a58` | 4.43:1 on face |
| Nut | `#3d2e22` | 11.19:1 on face |
| String-name pills / their text | `#ece3d4` / `#2a1d14` | text 12.85:1 |
| Note marker / edge / text | `#6ee7b7` / `#047857` / `#052e1f` (unchanged) | text 9.72:1; edge 4.71:1 on face (≥ 3:1). **v6.2:** `#e3b55f` / `#7a4e12` / `#2a1d14`, text 8.60, edge 6.16 (§7e) |
| Root marker / text | `#7c3aed` / `#ffffff` (unchanged) | text 5.70:1; shape 4.89:1 on face. **v6.2:** `#9e2a3a` / `#ffffff`, text 7.38, shape 6.34 (§7e) |
| Logo wood | `#4e2a1b` (unchanged) | decorative |

Every text/background pair is ≥ 4.5:1 (AA); the lowest is muted text on the page, 6.36:1. All text is on the page fill except marker labels (on their markers) and pill letters (on the pills). Greyscale still works: roots print darker than notes (as in D43) and keep their square shape. The logo is drawn with these colours (wood, face for its nut, wire, hairline for its strings, mint, the open-column colour behind the violet square, violet).

*Fonts.* Four base-14 Type1 fonts, all `/WinAnsiEncoding`, none embedded, none with `/FontDescriptor` or `/FontFile*`: `/F1` Helvetica, `/F2` Helvetica-Bold, `/F3` Times-Italic, `/F4` Times-Bold. Every page lists all four in its `/Resources`.
- Times-Italic: "Neckmap" on page 1 (20pt, x 32, y 18) and page 2 (13pt, x 22, y 12).
- Times-Bold: page 1's key · scale title (16pt, x 0, y 46). Titles never contain ♭ or ♯ (key names use ASCII "#" and "b", and no scale name has either), so the vector glyphs and their Helvetica stand-in text are not needed in Times.
- Everything else stays Helvetica or Helvetica-Bold, as in §7a.
- Times-Roman is not used.

*Width tables.* `TIMES_ITALIC_WIDTHS` and `TIMES_BOLD_WIDTHS` join the two Helvetica tables, in the same form (codes 32–126, then 0x96, 0x97, 0xB7; 98 entries; 1/1000 em). **The builder generates them with a script from `reportlab.pdfbase._fontdata`** (`widthsByFontGlyph['Times-Italic']` and `['Times-Bold']`, reportlab 5.0.1 in the build environment), not from memory, and pastes the output. `textWidth(str, font, size)` takes the font resource name (`'F1'`…`'F4'`) instead of a `bold` flag, and `c.text` takes `font` in place of `bold` (defaulting to `'F1'`).

*selfTest* gains, besides its current checks:
- each of the four width tables has 98 entries, all positive integers;
- `textWidth('Neckmap', 'F3', 10)` is 37.21 and `textWidth('A · Minor pentatonic', 'F4', 10)` is 89.44 (within 0.01; reportlab's `stringWidth`);
- the key · scale titles of all 17 keys × 19 scales contain no ♭ or ♯ (so Times never needs the vector glyphs) and pass the WinAnsi check.

**Motion.** No new animation. Tab underline and colour changes use the existing 150ms colour transition; all `0s` under `prefers-reduced-motion: reduce` (AC14).

**Test sizes.** 360×640, 390×664, 390×750, 390×844 (portrait), 844×390, 640×360, 430×740, 768×1024 and 1440×900, light and dark.

## 7d. v6.1: soft depth and text that fits (D69–D75)

**Scope.** CSS, the marker markup inside the board SVG's `<defs>` and slots, a wrapper around the three main selects, one new JS routine (`fitText`), and the PDF's marker drawing. Not changed: the board's geometry and `#layer-board`, the marker and board colours (AC38), the layouts (D2), the fold (D31–D33), the fit formula (D34–D37), the tunings (§6), the PDF's layout, text and fonts (§7a, §7c). One `render()` path, as before. Values come from the "Soft depth" mockup (`depth.js`, `soft`), except where D70 and D71 change them for contrast.

### Tokens (D69)

All new colours are custom properties. Light in `:root`, dark in `[data-theme="dark"]`. The marker tokens are the same in both themes, because the board is rosewood in both (D13). Gradients and shadows are built from these tokens; no colour literal appears in a rule outside the token blocks (the SVG stops read them through `style="stop-color: var(--…)"`).

| Token | Light | Dark | Use |
|---|---|---|---|
| `--dome-hi` | `#ffffff` | same | highlight stops of `#dome-c` / `#dome-r` (alpha in `stop-opacity`) |
| `--dome-lo` | `#000000` | same | shade stops of `#dome-c` / `#dome-r` |
| `--marker-rim` | `rgba(255,255,255,.35)` | same | inner rim on circles |
| `--marker-shadow` | `rgba(0,0,0,.40)` (was `.35`) | same | `feDropShadow` flood |
| `--well-bg` | `rgba(243,237,227,.7)` | `rgba(37,28,21,.7)` | field wells (`--surface-2` at 70%) |
| `--well-shadow` | `inset 0 1px 2px rgba(0,0,0,.08), inset 0 -1px 0 rgba(255,255,255,.12)` | `inset 0 1px 3px rgba(0,0,0,.4)` | field wells |
| `--tray-bg` | `rgba(243,237,227,.6)` | `rgba(37,28,21,.6)` | tab trays (`--surface-2` at 60%) |
| `--tray-shadow` | `inset 0 1px 2px rgba(0,0,0,.08)` | same | tab trays |
| `--key-top` / `--key-bottom` | `#8a632e` / `#623e0e` | `#e1bb75` / `#ae863e` | selected tab: `--accent` + 12% white (light, D71) or + 22% white (dark) at the top; `--accent` at 55%; `--accent` + 20% black at the bottom |
| `--key-shadow` | `0 1px 2px rgba(0,0,0,.22), inset 0 1px 0 rgba(255,255,255,.3)` | same | selected tab |
| `--plate-top` / `--plate-bottom` | `#fbf9f3` / `#f3ede3` | `#2c2219` / `#1d1611` | raised plates (top: `--surface` + 10% white in light) |
| `--plate-shadow` | `0 1px 2px rgba(0,0,0,.1), inset 0 1px 0 rgba(255,255,255,.5)` | `0 1px 2px rgba(0,0,0,.6), inset 0 1px 0 rgba(255,255,255,.06)` | plates at rest |
| `--plate-pressed` | `inset 0 1px 2px rgba(0,0,0,.12)` | `inset 0 1px 3px rgba(0,0,0,.5)` | plates while `:active` |
| `--peg-sheen` | `linear-gradient(to bottom, rgba(255,255,255,.09), rgba(0,0,0,.14))` | same | peg bevel (over `--peg-bg`) |
| `--peg-shadow` | `0 1px 2px rgba(0,0,0,.3), inset 0 1px 0 rgba(255,255,255,.1)` | same | peg bevel |
| `--chip-hi` / `--chip-lo` | `rgba(255,255,255,.45)` / `rgba(0,0,0,.18)` | same | note chips |
| `--chip-root-hi` / `--chip-root-lo` | `rgba(255,255,255,.3)` / `rgba(0,0,0,.22)` | same | root chips |
| `--chip-shadow` | `0 1px 2px rgba(0,0,0,.25)` | same | all chips |

### Markers (D69, D70)

**Defs.** `#gloss-c` and `#gloss-r` go. In the board's `<defs>` (built once per geometry, as now):

```
<radialGradient id="dome-c" cx=".38" cy=".30" r=".75">
  <stop offset="0"   style="stop-color: var(--dome-hi)" stop-opacity=".45"/>
  <stop offset=".35" style="stop-color: var(--dome-hi)" stop-opacity=".08"/>
  <stop offset=".75" style="stop-color: var(--dome-lo)" stop-opacity="0"/>
  <stop offset="1"   style="stop-color: var(--dome-lo)" stop-opacity=".22"/>
</radialGradient>
<radialGradient id="dome-r" cx=".32" cy=".12" r=".85">          <!-- D70: mockup was cx .35 cy .25, white .32 → 0 at .4 -->
  <stop offset="0"   style="stop-color: var(--dome-hi)" stop-opacity=".32"/>
  <stop offset=".12" style="stop-color: var(--dome-hi)" stop-opacity="0"/>
  <stop offset=".55" style="stop-color: var(--dome-lo)" stop-opacity="0"/>
  <stop offset="1"   style="stop-color: var(--dome-lo)" stop-opacity=".25"/>
</radialGradient>
<filter id="drop" filterUnits="userSpaceOnUse" x="-half-3" y="-half-3" width="m+6" height="m+8">
  <feDropShadow dx="0" dy="1.2" stdDeviation="1" style="flood-color: var(--marker-shadow)"/>
</filter>
```

(`half`, `m` are the geometry's marker values, written as numbers.) Both gradients use the default `objectBoundingBox` units, so one definition serves every marker size. `#glow` is unchanged (AC41).

**Slot contents.** Each slot's `<g class="mk">` holds:

```
<g class="mk-c">
  <circle class="mk-shadow" cy="1.5" r="half"/>     (v6's static shadow, kept for the lite switch)
  <circle class="mk-note" r="half"/>
  <circle r="half" fill="url(#dome-c)"/>
  <circle class="mk-rim" r="half − 1.2"/>
</g>
<g class="mk-r">
  <rect class="mk-root" …/>                         (glow filter as now)
  <rect … fill="url(#dome-r)"/>
  <rect class="mk-ring" …/>
</g>
<text class="mk-text" …/>
```

- `.mk-rim { fill: none; stroke: var(--marker-rim); stroke-width: 1 }`. Circles only; roots keep their 2px `--root-ring`, painted last.
- The drop shadow is applied in CSS, `.mk-c, .mk-r { filter: url(#drop) }`, on the shape groups, not on `.mk`, so labels cast no shadow. Its region reaches 3px beyond the shape at the sides and top and 5px below (dy 1.2 + 3σ). In tight fret spaces (gap ≥ 4px, D34) its faint tail may reach a neighbour, which paints over it.
- **Lite switch (cost fallback).** One class on `<html>`, `marker-lite`, turns the filter off and brings back v6's static shadow: `.marker-lite .mk-c, .marker-lite .mk-r { filter: none }`; `.mk-shadow { display: none }`, `.marker-lite .mk-shadow { display: inline }` (fill `--marker-shadow`). The domes and rim stay. It is set from one constant, `MARKER_LITE` (default `false`), with the other constants at the top of the script, and never from user input. If the iPhone check (AC146) or the AC145 trace shows jank on marker changes, the builder sets `MARKER_LITE = true` and records why in the build notes. Label contrast is the same either way (the shadow circle sits under the shape).
- Theme changes swap only variables; `<defs>` is never rebuilt for a theme change (AC43).

**Contrast under labels.** (**v6.2:** brass and garnet values in §7e.) Over a label's box, the mint circle gets at most 22% black (the `#dome-c` edge stop; mint + 22% black under `#052e1f` is **5.88:1**; white only raises it). The root gets **0% white** over any label: the nearest point of the text band (the middle 50% of the height, `y ≥ .25`) is ≥ .13 bbox units from the glint centre `(.32, .12)`, i.e. `t ≥ .13 / .85 = .153 > .12`; the edge shade reaches at most 25% black (**8.54:1**); the base is 5.70:1. The inner rim lies within 2px of the edge, outside every label box. This replaces §7's "Gloss (D29)" numbers.

### Chrome (D69, D71)

**Fields (Tuning, Key, Scale).** Each select is wrapped (D73):

```
<div class="sel">
  <span class="sel-val" id="presetVal" aria-hidden="true"></span>   (keyVal, scaleVal)
  <select id="presetSelect">…</select>
</div>
```

- `.sel`: `position: relative; display: flex; align-items: center; min-height: 44px; box-sizing: border-box; padding: 4px 28px 4px 10px; background: var(--chevron) no-repeat right 8px center, var(--well-bg); box-shadow: var(--well-shadow); border: 0; border-bottom: 1.5px solid var(--control-border); border-radius: 6px 6px 2px 2px`. Hover (hover devices only): the bottom rule turns `--text`.
- `.sel-val`: `flex: 1 1 0; min-width: 0`; serif, 18px, 400, `line-height: 1.2`, `color: var(--text)`; a fit target.
- The select: `position: absolute; inset: 0; width: 100%; height: 100%; margin: 0; padding: 0 28px 0 10px; font-size: 18px` (≥ 16px, iOS); `color: transparent; -webkit-text-fill-color: transparent; text-shadow: none; background: transparent; border: 0; border-radius: 6px 6px 2px 2px` (the same as `.sel`, so the focus outline follows the field's shape)`; appearance: none`. It is the top element over the whole field, so taps, clicks and the native picker work as before. Its `<label for>`, accessible name and keyboard behaviour are unchanged. Focus: the global 3px `--focus` outline on the select, which covers the field. Options keep `--surface` / `--text` (D-B46).
- `render()` sets each `.sel-val`'s text to the selected option's text (`select.selectedOptions[0].textContent`, which is "Custom" for a custom tuning) in `syncControls`, before `fitText`.
- Text on the well: `--text` is **14.45 / 13.70** (well over the card); the bottom rule `--control-border` is **3.65 / 4.17** against the well (≥ 3:1). The inset shadow covers only the top 1–3px, above the text (4px padding).
- **Forced colours:** `@media (forced-colors: active) { .sel-val { display: none } .sel > select { color: CanvasText; -webkit-text-fill-color: CanvasText } }`. The select then shows its own text in the system colours (a long value may be cut off natively there; shrink-and-wrap is not offered in that mode).
- Pegs (`select.peg`) are not wrapped and keep their pill (below).

**Tabs (Labels, Spelling, Theme).**
- `.seg-opts`: `background: var(--tray-bg); border-radius: 8px; box-shadow: var(--tray-shadow); padding: 0; border: 0` (the v6 baseline goes). **No padding in any layout**: the tray is drawn by its fill and inset shadow only, the spans stay exactly 44px tall, and the header heights stay as v6 (63px portrait and wide, 44px in the short bar; AC147).
- Each `label > span`: `border-radius: 6px`, no underline, at least 44×44 (unchanged).
- Checked: `color: var(--on-accent); background: linear-gradient(to bottom, var(--key-top) 0%, var(--accent) 55%, var(--key-bottom) 100%); box-shadow: var(--key-shadow)`. Unchecked: `color: var(--muted)`, transparent; hover (hover devices) `--text`.
- Contrast: `--on-accent` on the key at its lightest / mid / darkest point: light **5.08** / 6.80 / 8.96; dark 10.03 / 8.36 / **5.44**. `--muted` on the tray: over the card 6.01 / 6.96; over the header glass worst 5.45 / 6.59. The key against the tray (non-text, needs 3:1), over the card / over glass worst: light top 4.80 / 4.34, `--accent` 6.40 / 5.80, bottom 8.46 / 7.66; dark top 9.47 / 8.96, `--accent` 7.91 / 7.48, bottom 5.14 / 4.86. Lowest 4.34. The tray's edge is decorative: the tabs are identified by their text, the selection by the key.
- Keyboard focus: the existing 3px `--focus` outline with 2px offset (≥ 5.80 against the tray, light; ≥ 7.48 dark).
- Short bar: icon-only theme tabs as before, inside the 44px.

**Raised plates (Export PDF, Settings toggle, summary button).** Shared rule: `border: 1px solid var(--border); background: linear-gradient(to bottom, var(--plate-top), var(--plate-bottom)); box-shadow: var(--plate-shadow); color: var(--text)`. `:active`: `box-shadow: var(--plate-pressed); transform: translateY(1px)`. Transition `box-shadow .12s, transform .12s`.
- `#exportPdf`: `border-radius: 6px; padding: 0 12px`; text `--text` (was `--muted`); size, icon, label, accessible name and place as D67. About 80px wide (≤ 96, AC120). **v6.4:** border and text become `--accent`, label "Export PDF" at 14px, ≤ 128px wide (§7g, D87–D90).
- `#settingsToggle` (**v6.5:** padding `2px 4px`, D95): `border-radius: 8px; padding: 2px 6px; gap: 4px; min-height: 44px` (D-B51; was 2px 10px / 8px in the draft) (was a fixed 44px height); the bottom rule goes into the plate border.
- `#summaryBtn` (short landscape): `border-radius: 8px; padding: 0 10px; min-height: 44px`, the same plate. (Not in the mockup; it is the Settings toggle's short-landscape twin, D64.)
- Text on plates: light 15.52 (top) / 14.04 (bottom); dark 12.48 / 14.34. The pressed inset shadow covers the top 1–3px only.
- The plate's `--border` edge (1.41 / 1.34) is decorative (**v6.4:** except on `#exportPdf`, whose brass border is ≥ 3:1, D91): a plate is identified by its text, as a text tab was. The 3:1 rule still applies to the field wells' bottom rule and to the focus ring.

**Pegs.** `select.peg`: `background-image: var(--peg-sheen); box-shadow: var(--peg-shadow)`; the pill, colours, hover and transparent border as now. Peg text at the lightest point of the sheen: **10.76 / 9.33**; on hover 7.99 / 8.06.

**Chips.** `.chip-dot`: `background: radial-gradient(circle at 38% 30%, var(--chip-hi), transparent 40%), radial-gradient(circle at 50% 50%, transparent 60%, var(--chip-lo)), var(--note-bg); box-shadow: var(--chip-shadow)`; the `--chip-edge` edge stays. `.chip.root .chip-dot`: `background: radial-gradient(circle 3px at 30% 9%, var(--chip-root-hi), transparent), radial-gradient(circle at 50% 50%, transparent 55%, var(--chip-root-lo)), var(--root-bg)` (D70, D-B53: the glint has an explicit 3px radius at 30% 9%, ending at y 6.1px, above the label line box at 7.5px. Without a size, a radial gradient is sized to the farthest corner, so the glint would reach far down and put 10–19% white under the label. In the 34px padding box its centre is at (10.2, 4.1)px, so it ends at y 8.1px, above the label band, which starts at y 8.5px (the middle 50%)); its 2px `--root-ring` border stays. Note-chip labels ≥ 6.49:1 (mint + 18% black); root-chip labels ≥ 5.70:1 (no white over the label).

**Motion.** New transitions: plates (`box-shadow`, `transform`, 120ms) and the tab key (`color`, `box-shadow`, 150ms; the key's fill is a `background-image` gradient, which does not transition, so it swaps instantly). Under `prefers-reduced-motion: reduce` all compute `0s`, and `:active` uses the pressed shadow with `transform: none`. Marker motion is unchanged (D24).

**Performance.** 96 slots carry the drop filter; hidden slots are `visibility: hidden` and not painted. The builder records a trace of a key change at 390×844 (paint time, v6 vs v6.1) in the build notes; not pass/fail.

### Text that fits (D72–D74)

**Fit targets.** No other text in the app may overflow its box; these are the ones that can.

| Target | Design (max) size | Min | Was |
|---|---|---|---|
| `#presetVal`, `#keyVal`, `#scaleVal` (`.sel-val`) | 18px serif | 13px | the select's own text, ellipsis |
| `#stLine1` | 17px serif bold | 13px | ellipsis; 16px below 375px (D-B48, retired) |
| `#stLine2` | 14px sans | 13px | ellipsis |
| `#summaryText` | 17px serif 600 | 13px | ellipsis (D-B47, retired) |
| `.tagline` (wide header) | 16px serif italic | 13px | ellipsis |

Every `text-overflow: ellipsis` goes: today on `.tagline`, `.summary-btn`, `#summaryText`, the global `select` rule and `.st-line1, .st-line2`. The tab spans, pegs, Export button, labels and chips are not fit targets; they must not overflow either (AC136). The max sizes live in one constant table at the top of the script, `FIT_TARGETS = [{ id: 'presetVal', max: 18 }, { id: 'keyVal', max: 18 }, { id: 'scaleVal', max: 18 }, { id: 'stLine1', max: 17 }, { id: 'stLine2', max: 14 }, { id: 'summaryText', max: 17 }, { sel: '.tagline', max: 16 }]`, not read back from computed style; the CSS uses the same values (D62). Targets have no horizontal padding or border, so their box width is their content width. `line-height: 1.2` on all targets. `FIT_MIN = 13` sits with the other constants at the top of the script.

**Box rule (D74).** A target's width must not depend on its own text: `flex: 1 1 0; min-width: 0`, a grid track, or `width: 100%` of a box whose width is set by the layout. `.st-lines` and `#summaryText` change from `flex: 1 1 auto` to `flex: 1 1 0`. `.tagline` gets `flex: 1 1 0; min-width: 0` (its row: brand and theme tabs `flex: none`). `.summary-btn` keeps `flex: 1 1 auto; min-width: 0`: it is the only flexible item in the short bar, so it always takes exactly the space left whatever its text, and `#summaryText` inside it is `flex: 1 1 0`. The Settings toggle keeps its header width (AC117's ≥ 185px at 360×640). Containers use `min-height`, never a fixed height, so a wrapped line is never clipped.

**`fitText()`.** Called once in `render()`, right after the texts are set (`syncControls`, `#summaryText`, `#stLine1/2`) and before `geometry()` measures the header. Batched across all targets, at most **five** layout reads per call:
1. *Read (cache check, before any write):* each target's `getBoundingClientRect().width` (`avail`, fractional; targets have no padding or border, and by the box rule it does not depend on the font size) and text. Targets with `avail` 0 (not displayed) are skipped and keep no cached result. A target whose `text | avail | max` equals its cached key is skipped with no writes.
2. *Write:* for each remaining target, set the inline `font-size` to `max` and the `fit-1` class (`white-space: nowrap`), removing `fit-wrap`.
3. *Read:* `need` = the width of a `Range` over the target's text (`getBoundingClientRect().width`, fractional). It fits when `need ≤ avail + 0.01` (both fractional, from the same layout, so no whole-pixel rounding is involved).
4. *Write:* fits → done at `max`. Otherwise `size = clamp(floor2(max × avail / need), FIT_MIN, max)`, where `floor2` rounds down to 0.5px.
5. *Read, write (twice at most):* read 3 checks the estimate and read 4 the first step-down; after each, targets still overflowing above 13px step down 0.5px.
6. *Read, write:* the last read (read 5) checks the second step-down. Any target that still overflows, whatever its size, goes **straight to 13px with `fit-wrap`** (`white-space: normal; overflow-wrap: anywhere`): it wraps between words, and inside a word only if one word alone is wider than the box. A target that overflows at 13px on its first estimate gets the same treatment at that point.
- **No step-up.** Text width is close to linear in font size, so the estimate in step 4 lands at the largest fitting size or just below it. The routine does not try larger sizes; AC137 accepts a size within 1px of the largest that fits.
- **Cache:** after a fit, each target stores `text | avail | max`. A second `render()` with nothing changed therefore does one read (step 1) and no writes.
- **Deterministic:** the result depends only on the text, the box width and the fonts. Two runs give the same inline styles.
- **When:** every `render()` (text, layout, panel and fold changes already call it), and on width changes: the existing `resize` path, plus one `ResizeObserver` over the targets' parent boxes. It keeps a `Map` from each observed element to its last rounded width, and calls `schedule()` only when some element's width differs from its own last value (as the board's observer does for one box). The fit changes only font size and wrapping, never a target's width, so it cannot re-trigger itself.
- `app.fitStats = { reads, writes }` records the layout reads and the targets written in the last call (for AC139, AC140).

**Effect on the layouts (D74).**
- *Portrait:* if `#stLine1` or `#stLine2` wraps, the toggle grows (13px × 1.2 = 15.6px per extra line) and the header with it (63px → up to about 79px). `geometry()` reads `header.offsetHeight` after the fit in the same render, so the board is fitted to the space left (D34). The header's `ResizeObserver` then fires once, `render()` runs again, the fit cache and the geometry key both hit, and nothing changes. D37's latch is untouched: the board changes size only when the text or the width changes, never when Safari's bars move.
- *Short landscape:* the summary at 13px on two lines is 31.2px, so the 44px bar (§5 budget) does not grow.
- *Wide:* a wrapped tagline or field makes its row taller; the wide board is not height-fitted.

### PDF markers (D75)

**Colours** (join `INK`; opaque, from the screen dome composited over the base colours). **v6.2:** recomputed for brass and garnet by the same rule; the v6.2 values and checks are in §7e and replace this table's.


| INK | Colour | Rel. lum. | Luma (0–255) | Label on it |
|---|---|---|---|---|
| `noteHi` (mint + 45% white) | `#aff2d7` | .775 | 219 | 11.64 |
| `noteMid` (mint + 8% white) | `#7ae9bd` | .660 | 195 | 10.02 |
| `note` (unchanged) | `#6ee7b7` | .639 | 189 | 9.72 |
| `noteShade` (mint + 22% black) | `#56b48f` | .367 | 148 | **5.88** |
| `rootSpot` (violet + 15% white) | `#9058f0` | .191 | 122 | 4.36: never under a label |
| `root` (unchanged) | `#7c3aed` | .134 | 98 | 5.70 |
| `rootShade` (violet + 25% black) | `#5d2cb2` | .073 | 74 | 8.54 |

Greyscale: printers and `pdftoppm -gray` use luma, .299R + .587G + .114B. On that scale every root colour (lightest `rootSpot`, 122) is at least **26 levels** darker than every note colour (darkest `noteShade`, 148), and the same holds for relative luminance (.191 against .367), so roots still print darker (D43). The PDF glint is therefore weaker than the screen's (15% white, not 32%): with 32% white `rootSpot` would be `#a679f3`, luma 148, the same grey as `noteShade`. The note edge stroke stays `#047857` (4.71:1 on the face).

**Objects.** Four new objects after Info (11), so 1–11 keep their numbers:
- **12** note shading: `<< /ShadingType 3 /ColorSpace /DeviceRGB /Coords [-0.24 0.4 0 -0.24 0.4 1.5] /Extend [true true] /Function << /FunctionType 3 /Domain [0 1] /Bounds [0.35 0.75] /Encode [0 1 0 1 0 1] /Functions [F(noteHi→noteMid) F(noteMid→note) F(note→noteShade)] >> >>`.
- **13** root shading: the same with `/Coords [-0.36 0.76 0 -0.36 0.76 1.7]`, `/Bounds [0.12 0.55]`, `/Functions [F(rootSpot→root) F(root→root) F(root→rootShade)]`.
  - `F(a→b)` is `<< /FunctionType 2 /Domain [0 1] /C0 [a] /C1 [b] /N 1 >>`, components written with `pdfNum` from the hex (`pdfRgb` without the operator).
  - The coordinates are the screen gradients in a unit shape centred on 0 with y up: `cx .38, cy .30, r .75` → centre `(-0.24, 0.4)`, radius 1.5; `cx .32, cy .12, r .85` → `(-0.36, 0.76)`, radius 1.7.
- **14** `/MkN` Form XObject: `<< /Type /XObject /Subtype /Form /BBox [-1 -1 1 1] /Resources << /Shading << /Sh 12 0 R >> >> /Length n >>`; stream: the unit circle (four Béziers, k = 0.5523), `W n /Sh sh`.
- **15** `/MkR` Form XObject: the same with a unit rounded square from −1 to 1, corner radius 0.44 (22% of the size), and `/Sh 13 0 R`.
- Every page's `/Resources` gains `/XObject << /MkN 14 0 R /MkR 15 0 R >>`. The trailer becomes `/Size 16 /Root 1 0 R /Info 11 0 R`. Still no `/Filter`, no `/ExtGState`, no `/SMask`, no `/ca` or `/CA`.

**Drawing.** `c.marker()`:
- Note: `/NmNote BMC  q r 0 0 r X Y cm /MkN Do Q  <#047857> RG 0.75 w <circle path at r> S  <label>  EMC`, with `r = size/2 − 0.375` (so the edge stroke covers out to `size/2`, as in v6).
- Root: `/NmRoot BMC  q h 0 0 h X Y cm /MkR Do Q  <label>  EMC`, `h = size/2`. No ring, as in v6.
- The legend's circle and square use the same two forms (inside `/NmLegend`). The header logo stays flat.
- Labels, positions and font sizes are unchanged, so `pdftotext -bbox` matches v6 word for word.
- **Label clearance:** for every root label, every point of its box (centre ± width/2 by the width table; from the baseline up 0.72 × size and down 0.21 × size), in the marker's unit coordinates, is at least 0.12 × 1.7 = 0.204 from `(-0.36, 0.76)`, so no label sits on the spot. The builder records the smallest clearance found (board, chips, position boxes, legend) in the build notes.

**Size.** The defaults (Standard, A, Minor pentatonic, Notes, Auto) must stay within v6 + 25%: **Letter ≤ 103,045 bytes, A4 ≤ 107,458 bytes**; every file ≤ 150 KB (AC85). A form call is about 45 bytes against the ~250 of a root's rounded-square path, so the files should stay close to v6's size.

**Determinism.** `buildPdf` stays pure; the shading numbers are constants written with `pdfNum`. New reference sizes and SHA-256 hashes are recorded in the v6.1 build notes.

**Test sizes.** As §7c, with CLAUDE.md's five as the required set: 360×640, 390×844, 844×390, 768×1024, 1440×900, Light and Dark.

## 7e. v6.2: warm marker colours (D76–D81)

**Scope.** Colour values only: the marker tokens and `--chip-edge` (now set once, in `:root`), the header logo's dot and square (D78), the PDF's `INK` table including its five shading stops (D79), and comments that name the old colours. **Not changed:** marker shapes and sizes (D19), the ring's 2px width and paint order, the glow's geometry (AC41), the domes, glint, rim and drop shadow and all their alphas (§7d), the board SVG's markup (every marker colour already comes through `var()`, so `#boardSvg`'s `outerHTML` stays byte-identical, AC150), the chrome, the layouts and fit, `fitText`, and the PDF's layout, text, fonts, objects, shading geometry and marked content. One `render()` path, as before. The source of the values is the mockup script (`warm.js`, option A), which overrode exactly these tokens.

### Tokens (D76, D77)

All the same in both themes; the dark block no longer overrides `--chip-edge`. Ratios are WCAG contrast ratios from the hex values; composites are in floating point.

| Token | v6.1 | v6.2 Light | v6.2 Dark | Use |
|---|---|---|---|---|
| `--note-bg` | `#6ee7b7` | `#e3b55f` | same | note circles, note chips, logo dot |
| `--note-text` | `#052e1f` | `#2a1d14` | same | note labels |
| `--note-ring` | `rgba(5,46,31,.35)` | `rgba(42,29,20,.35)` | same | 1px edge of note circles |
| `--root-bg` | `#7c3aed` | `#9e2a3a` | same | root squares, root chips, logo square |
| `--root-text` | `#ffffff` | `#ffffff` (unchanged) | same | root labels |
| `--root-ring` | `#ede9fe` | `#f6dfc0` | same | 2px ring on root squares and root chips, logo square's stroke |
| `--root-glow` | `#a78bfa` | `#e07a7a` | same | glow flood (60%), decorative |
| `--chip-edge` | `#047857` / `rgba(5,46,31,.35)` | `#7a4e12` | same (the dark override is removed) | 1px edge of note chips (D77) |

Unchanged, because they are neutral white or black alphas: `--dome-hi`, `--dome-lo`, `--marker-rim`, `--marker-shadow`, `--board-shadow`, `--chip-hi`, `--chip-lo`, `--chip-root-hi`, `--chip-root-lo`, `--chip-shadow`.

**Every place the old colours appear today** (the builder greps for each before and after; AC148):
- `:root`: `--note-bg`, `--note-text`, `--note-ring`, `--root-bg`, `--root-text` (unchanged), `--root-ring`, `--root-glow`, `--chip-edge` (its comment "mint alone is 1.44:1 on the card" becomes "brass alone is 1.79:1 on the card"); and the block comment `Board colours ("Aurora", SPEC D21)`, which becomes `Board colours ("Brass & Garnet", SPEC D76)`.
- `[data-theme="dark"]`: its `--chip-edge` line (the only marker-related token it overrides) is deleted, so dark inherits `#7a4e12`.
- The CSS rules that use them (`.mk-note`, `.mk-root`, `.mk-ring`, `.mk-text`, `.slot.root .mk-text`, `.chip-dot`, `.chip.root .chip-dot`, the `#glow` filter's `feFlood`) read tokens already and need no change.
- The header logo: `<circle … fill="#6ee7b7">` and `<rect … fill="#7c3aed" stroke="#ede9fe">` (D78: these become `style` declarations reading the tokens).
- The PDF data: `INK.note`, `INK.noteEdge`, `INK.noteText`, `INK.root`, `INK.noteHi`, `INK.noteMid`, `INK.noteShade`, `INK.rootSpot`, `INK.rootShade` (`INK.rootText` stays `#ffffff`). `PDF_SHADINGS` names stops by key and needs no change.
- Comments and doc strings: "The mint circle" (`noteShape`), "violet rounded square for the root, mint circle otherwise" (`marker`), "mint dot, violet square" (`pdfLogo`); they say brass and garnet instead.
- No visible text, `aria-label`, legend or tagline names a marker colour (the tagline is "Scales in any tuning"; the PDF legend says "Root" and "Scale note"), so no copy changes.
- After the change, `index.html` contains none of `#6ee7b7`, `#052e1f`, `#7c3aed`, `#ede9fe`, `#a78bfa`, `#047857`, `#aff2d7`, `#7ae9bd`, `#56b48f`, `#9058f0`, `#5d2cb2`, `rgba(5, 46, 31` (any spacing or case), nor the words "mint", "violet" or "Aurora" (matched as whole words, AC148).

### Label contrast at the worst point (both themes; the markers are the same in both)

| Where | Worst background under the label | Ratio (v6.1) | How |
|---|---|---|---|
| Note marker | brass + 22% black (`#dome-c` edge stop, the bound) | **5.29** (5.88) | AC131's sampling. v6.1 measured at most 11.1% black under any label, which gives 6.80 on brass |
| Note marker, lightest | brass + 45% white (highlight) / + 35% white (rim) | 11.59 / 10.87 | white only raises dark-text contrast |
| Note marker, base | `#e3b55f` | 8.60 (9.72) | |
| Root marker | garnet, 0% white over any label (D70 geometry unchanged) | **7.38** (5.70) | the edge shade (≤ 25% black) only raises it, to 10.43 |
| Root glint, not under a label | garnet + 32% white | 3.70 | recorded only; AC131 requires 0 white over a root label |
| Note chip | brass + 18% black (`--chip-lo`, the bound) | **5.81** | v6.1 measured no black under chip labels (9.72 on mint), so 8.60 is expected |
| Root chip | garnet, 0% white over the label (D-B53 glint, 3px at 30% 9%) | **7.38** | the glint itself (30% white, 3.87) ends above the label's line box |
| PDF note label | `noteShade` `#b18d4a` (the darkest note stop) | 5.28 | `noteHi` 11.59, `noteMid` 9.08 |
| PDF root label | `root` `#9e2a3a` (no label on `rootSpot`, §7d clearance) | 7.38 | `rootShade` 10.43; `rootSpot` 5.39, never under a label |

Garnet leaves headroom (with 10% white the label would still be 6.03), but the glint keeps its v6.1 size and position, so AC131's "0 white over a root label" stays exact and nothing else moves.

### Shapes against what they sit on (non-text, ≥ 3:1)

| Shape | Background | Ratio | Result |
|---|---|---|---|
| Note circle | rosewood `#341b11` / `#4a2717` / `#55301d` | 8.42 / 6.93 / 6.04 | ≥ 3:1 |
| Note circle | open-string column at the lightest wood (`#55301d` + 10% `rgb(255,236,210)` = `#66432f`), and that under a light grain stroke (+7% `rgb(255,214,170)` = `#714d38`) | 4.58 / **3.91** (mint: 4.88) | ≥ 3:1 |
| Root square fill | the same wood colours | 2.17 / 1.79 / 1.56 / 1.18 / **1.01** | below 3:1: separated by the ring (D80) |
| Root ring `#f6dfc0` | the same wood colours | 12.38 / 10.19 / 8.89 / 6.74 / **5.76** (old ring: 6.27) | ≥ 3:1, required |
| Root glow `#e07a7a` | mid wood `#4a2717` | 4.54 | decorative |
| Note chip fill | light card `#fbf8f2` / dark card `#1d1611` | 1.79 / 9.40 | light: separated by the edge |
| Note chip edge `#7a4e12` (opaque; the painted pixel) | light card | **6.77** | ≥ 3:1 (D77) |
| Note chip edge `#7a4e12` | dark card | 2.49 | **decorative** in dark (D77): the boundary is the fill |
| Note chip fill at its darkest, next to the border (brass + 18% black `#ba944e`) | dark card / light card | **6.35** / 2.65 | dark: ≥ 3:1; light: the edge carries it |
| Note chip edge | the fill just inside it (`#ba944e`) | 2.55 | decorative |
| Root chip fill | light card / dark card | 6.96 / **2.42** | dark: separated by the ring |
| Root chip ring `#f6dfc0` | dark card | **13.82** | ≥ 3:1 (on the light card the fill does it, 6.96) |
| PDF note edge `#7a4e12` | board face `#f3ede3` / page `#fbf8f2` | 6.16 / 6.77 | ≥ 3:1 (the brass fill alone is 1.63 on the face) |
| PDF root square | board face / page | 6.34 / 6.96 (violet: 4.89) | ≥ 3:1; no ring in the PDF, as before |

The board is rosewood in both themes, so the wood rows hold in Light and Dark. The legend shapes in the PDF sit on the page and use the same forms (rows above). On screen there is no separate legend: the scale-strip chips are the key.

### Root vs note, for colour-blind readers

Shape is the primary cue and is unchanged (D19: circles vs rounded squares, AC12, AC41). Luminance backs it up: relative luminance .502 (brass) against .092 (garnet), a **3.88:1** ratio between them (mint and violet were 3.74:1); greyscale luma 185 against 78.5. Simulated with Machado et al. (2009) at full severity, the two stay apart: protanopia 4.58:1, deuteranopia 3.55:1, tritanopia 3.84:1 (CIEDE2000 ≥ 35 in each). These are recorded, not required beyond AC153's floor of 3:1.

### Inlays, nut and strings (D81)

| Neck colour | ΔE00 to brass `#e3b55f` (mint was) | Contrast |
|---|---|---|
| pearl stops `#fffdf6` / `#e7dfcf` / `#b9ae9a` | 25.9 / 19.9 / 16.5 (25.6 / 24.7 / 26.7) | 1.87 / 1.44 / 1.15 |
| pearl at .92 opacity over each wood colour (worst: `#b9ae9a` over the open column under the light grain stroke) | **≥ 16.7** | — |
| PDF inlay `#d3c4ad` | 15.2 (26.5) | 1.11 |
| bone nut `#f4ecd8`, binding `#e9dcc2` | 20.5, 16.9 | — |
| wound strings `#d2bb8e` | **9.2** (28.2) | 1.02 |

Brass's CIELAB chroma is 49.9; the pearl stops' are 3.6–11.7 and the PDF inlay's 13.5, so brass reads as gold and the inlays as cream. The check (AC154) is ΔE00 ≥ 15 for every inlay colour, plus the geometry: inlays lie between strings, are ≤ 18px across against markers ≥ 24px, have no label and are painted under the marker layer. The wound strings are the closest colour; they are thin lines under the markers, and each marker has the dark 1px `--note-ring` edge and the drop shadow around it, so the close crop in AC157 must show the marker's edge clearly against a wound string.

### PDF palette (D79)

The stops follow D75: the screen dome composited over the base colour (`#dome-c`: 45% white, 8% white, base, 22% black; `#dome-r`: 15% white for the PDF glint, base, 25% black), each channel rounded to the nearest integer.

| INK | v6.1 | v6.2 | Rel. lum. | Luma (0–255) | Label on it |
|---|---|---|---|---|---|
| `noteHi` (brass + 45% white) | `#aff2d7` | `#f0d6a7` | .694 | 216.4 | 11.59 |
| `noteMid` (brass + 8% white) | `#7ae9bd` | `#e5bb6c` | .533 | 190.6 | 9.08 |
| `note` | `#6ee7b7` | `#e3b55f` | .502 | 185.0 | 8.60 |
| `noteShade` (brass + 22% black) | `#56b48f` | `#b18d4a` | .289 | 144.1 | **5.28** |
| `noteEdge` | `#047857` | `#7a4e12` (= `caption`) | — | 84.3 | edge 6.16 on the face |
| `noteText` | `#052e1f` | `#2a1d14` (= `text`) | — | — | — |
| `rootSpot` (garnet + 15% white) | `#9058f0` | `#ad4a58` | .145 | 105.2 | 5.39: never under a label |
| `root` | `#7c3aed` | `#9e2a3a` | .092 | 78.5 | 7.38 |
| `rootShade` (garnet + 25% black) | `#5d2cb2` | `#76202c` | .051 | 59.1 | 10.43 |
| `rootText` | `#ffffff` | unchanged | — | — | — |

- **Greyscale (D43, AC143).** Every root colour (lightest `rootSpot`, luma 105.2) is **≥ 38 levels** darker than every note colour (darkest `noteShade`, 144.1); the rule needs 20. Relative luminance agrees (.145 against .289). With the screen's 32% glint `rootSpot` would be `#bd6e79` (luma 134.9, only 9 levels), so the PDF keeps 15% (D79).
- The note edge (luma 84.3) prints as a dark outline round each note; AC143's pixel checks already exclude the edge stroke.
- **Clearance.** The shading geometry (`/Coords`, `/Bounds`) and every label position are unchanged, so §7d's label-clearance result (smallest 0.368, position boxes) still holds; AC155 reruns it.
- **Operators.** `pdfRgb` writes `#7a4e12` as `0.48 0.31 0.07`, so each note edge is `0.48 0.31 0.07 RG` (the caption's `rg` already uses the same numbers). The shading functions' `/C0`/`/C1` arrays are the stops above through `pdfNum`.
- **Palette set.** The colours in the content streams are §7c's "PDF paper" colours with the v6.2 note and root (`#e3b55f`, `#9e2a3a`); the edge and label add no new colour. The stops appear only inside the shading objects 12 and 13.
- **Logo.** `pdfLogo` draws its dot in `INK.note` and its square in `INK.root` on an `INK.open` backing, so it follows without code changes.
- **Size and bytes.** Only number strings change, so the file stays close to v6.1's (Letter 80,740, A4 83,785 bytes); the caps stay v6's + 25% (Letter ≤ 103,045, A4 ≤ 107,458). The bytes change, so new reference sizes and SHA-256 hashes go in §18.

### Test sizes

CLAUDE.md's five, each in Light and Dark: 360×640, 390×844 (portrait and 844×390 landscape), 768×1024, 1440×900.

## 7f. v6.3: the app is named Stringshift (D82–D86)

**Scope.** The name wherever the app shows or writes it, the storage key and its migration (D83), the portrait brand size (D84), and the PDF's name strings, footer, metadata and file name (D85). **Not changed:** the board SVG, markers, colours and tokens, the chrome's styling apart from one font size, the layouts, `fitText` and its targets, the fit formula, the tunings, the tagline, the logo artwork, and the PDF's layout, fonts, objects and colours. One `render()` path, as before.

### Every occurrence today and what it becomes

Found by a case-insensitive search for "neckmap" over the repository (excluding `.git`): only `index.html`, `SPEC.md` and `docs/sample-export.pdf` contain it. Line numbers are the v6.2 build's (`b514be1`).

| Where (index.html) | Today | v6.3 |
|---|---|---|
| L7 `<meta name="description">` | "Neckmap: guitar scales in any tuning, readable in any orientation." | "Stringshift: guitar scales in any tuning, readable in any orientation." |
| L8 `<title>` | `Neckmap` | `Stringshift` |
| L13 pre-paint script | reads `neckmap.v1` for the theme | the D83 migration, then reads `stringshift.v1`; `'neckmap.v1'` stays here once, as the legacy key literal |
| L759 header `<h1>` `.brand-text` | `Neckmap` | `Stringshift` (accessible name of the `<h1>` "Stringshift"; the logo SVG stays `aria-hidden`) |
| L947 constants | `const STORAGE_KEY = 'neckmap.v1';` | `const STORAGE_KEY = 'stringshift.v1';` plus `const APP_NAME = 'Stringshift';` beside it |
| L2060 comment on `pdfFileName` | `neckmap-<key>-<scale>-<tuning>.pdf` | `<slug(APP_NAME)>-<key>-<scale>-<tuning>.pdf` (so the comment holds no literal name and AC159 stays strict) |
| L2065 file-name prefix | `'neckmap'` | `pdfSlug(APP_NAME)` (= `stringshift`) |
| L2090 PDF footer | `Made with Neckmap · ${dateText}` | `` `Made with ${APP_NAME} · ${dateText}` `` |
| L2099 PDF page 1 brand | `'Neckmap'` | `APP_NAME` |
| L2130–2131 PDF page 2 brand and the subtitle's x | `'Neckmap'`, `textWidth('Neckmap', 'F3', 13)` | `APP_NAME`, `textWidth(APP_NAME, 'F3', 13)` |
| L2163 Info dictionary | `/Title` "Neckmap · …", `/Creator (Neckmap)`, `/Producer (Neckmap)` | `` `${APP_NAME} · …` ``, `/Creator (Stringshift)`, `/Producer (Stringshift)` (written from `APP_NAME`; ASCII, so the literal-string form stays) |
| L2232–2246 `selfTest` | message prefixes "Neckmap: …"; WinAnsi word "Made with Neckmap · 18 Dec 2026"; `textWidth('Neckmap', 'F3', 10)` ≈ 37.21 | prefixes `` `${APP_NAME}: …` ``; the word built from `APP_NAME`; `textWidth(APP_NAME, 'F3', 10)` ≈ **41.68** (reportlab `stringWidth('Stringshift', 'Times-Italic', 10)`); a new assert that `APP_NAME` is printable ASCII (`/^[\x20-\x7e]+$/`) with no `(`, `)` or `\`, so `/Creator` and `/Producer` stay valid PDF literal strings without escaping |
| CSS `.layout-portrait .header .brand` | `font-size: 20px` | `font-size: 17px` (D84; v6.5: fluid 15–17px and the divider, D100) |

| Elsewhere | v6.3 |
|---|---|
| `docs/sample-export.pdf` (brand, footer and Info hold "Neckmap") | regenerated from the v6.3 build (Letter, defaults, fixed date) |
| `SPEC.md` | title and status renamed; history kept (D86) |
| `CLAUDE.md`, `.claude/agents/reviewer.md`, `docs/screenshots/*` file names | no app name; unchanged |
| README | none exists; none is created |

Checked and **not** present: no `aria-label`, `title` attribute, `alt` text, legend, footer text on screen, `og:`/`application-name` meta, manifest or favicon names the app. The on-screen footer reads "Square = root · Circle = scale note · Strings numbered 1 (high) to 6 (low)" and is unchanged.

**After the change:** a case-insensitive search of `index.html` for "neckmap" finds exactly one match, the `'neckmap.v1'` literal in the pre-paint script (its comment says "the pre-v6.3 key", not the old name). Every match of `/stringshift/i` is either "Stringshift" or the lower-case key `stringshift.v1`. The PDF file names' lower-case prefix is computed, not written.

### Migration (D83)

The pre-paint script, in its existing ES5 style and `try`/`catch`:

```
var t = 'system';
try {
  var KEY = 'stringshift.v1', OLD_KEY = 'neckmap.v1';      // OLD_KEY: the pre-v6.3 key
  var cur = localStorage.getItem(KEY);
  var old = localStorage.getItem(OLD_KEY);
  if (cur === null && old !== null) { localStorage.setItem(KEY, old); cur = old; }
  if (old !== null) localStorage.removeItem(OLD_KEY);
  t = (JSON.parse(cur || '{}') || {}).theme || 'system';
} catch (e) { /* storage unavailable or bad JSON: system theme */ }
```

(A sketch; the builder may arrange it differently if the behaviour is the same.) If the `JSON.parse` throws after a successful migration, the copy and the removal have already happened, which is the intended order. Outcomes:

| Before load | After load | App state |
|---|---|---|
| only `neckmap.v1`, valid | only `stringshift.v1` (holding the sanitized state after the first render) | the saved choices, theme applied before first paint |
| only `neckmap.v1`, corrupt (`{not json`, `"x"`, `[]`, `null`, an object with bad fields) | only `stringshift.v1` | as v6.2 with that value: defaults for whatever is invalid, valid fields kept; no console error |
| both keys | only `stringshift.v1`, its value from before (old one removed unread) | from `stringshift.v1` |
| only `stringshift.v1` | unchanged; no `setItem`/`removeItem` from the migration | from `stringshift.v1` |
| neither | as v6.2 (the first render saves the defaults under `stringshift.v1`) | defaults |
| `getItem` throws | nothing changes | defaults, system theme, no console error (AC36) |
| `setItem` throws, only `neckmap.v1` | `neckmap.v1` kept, not removed | defaults (D17) |

### Brand in the header (D84)

| Layout | Brand size | "Stringshift" width (test env.) | Effect |
|---|---|---|---|
| Portrait (360–699px wide) | **17px** (was 20) | 101.5px (Neckmap at 20px: 103.8) | Settings toggle 188.5px at 360 (v6.2: 186.3); header and board as v6.2 |
| Short landscape | 20px | 119.4px (+15.6) | bar 44px; summary may be one 0.5–1px step smaller |
| Wide | 24px | 143.3px (+18.8) | header 63px; tagline 16px on one line at 768 and 1440 |

The brand is never truncated, wrapped, hidden or set by `fitText`.

### PDF (D85)

Text, metadata and file name as D85. `buildPdf` stays pure; the page layout, fonts (Times-Italic is still used only for the two brand words), objects, shadings and colours are unchanged. `pdftotext -bbox` against v6.2 differs only in the brand words' text and widths, page 2's subtitle (+5.81pt) and the footer words after the brand (+1.78pt).

### Test sizes

CLAUDE.md's five, each in Light and Dark: 360×640, 390×844 (portrait and 844×390 landscape), 768×1024, 1440×900; plus 640×360, 375×548 and 390×664 for the header budget (AC161).

## 7g. v6.4: Export PDF reads as a button (D87–D91)

**Scope.** The Export PDF button's CSS, its visible label and its `aria-label` attribute; the wide strip-row grid's columns and gap; the portrait "Scale notes" title's right clearance. **Not changed:** where the button lives and how `render()` moves it (D67, §7c "Order of the moves", "Focus across a move"), the export handler and the PDF (bytes, layout, names: AC164's hashes stay the reference), `#exportStatus` and its "Download PDF" link, the Settings toggle and summary plates, the board, markers, colours, tokens, header heights and the portrait fit. No new token. One `render()` path, as before.

### CSS

Remove `.export-btn` from the D62 small-label selector list (`.field > label, .field > legend, .strip-title, .export-btn`). The shared plate rule (`.export-btn, .settings-toggle, .summary-btn`) stays. The existing `.export-btn` block (index.html ≈ line 443, "Export PDF (SPEC D67, §7d)", after the plate rule, so it wins) is **replaced in place** by the block below. Its `color: var(--text)` line goes (the colour is now `--accent`), and so does any other declaration not listed below. No second `.export-btn` rule is added elsewhere:

```
.export-btn {
  display: inline-flex; align-items: center; gap: 6px;
  min-width: 44px; min-height: 44px; padding: 0 12px;
  border: 1.5px solid var(--accent);          /* was 1px var(--border), from the plate rule */
  border-radius: 6px;
  color: var(--accent);                       /* text and the currentColor icon; was var(--text) */
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  font-size: 14px; font-weight: 700; line-height: normal;
  text-transform: none; letter-spacing: 0;
  white-space: nowrap; flex: none;
  cursor: pointer;
}
@media (hover: hover) {
  .export-btn:hover:not(:active) { box-shadow: var(--plate-shadow), 0 0 0 1px var(--accent); }
}
/* :active keeps the shared plate rule (--plate-pressed, translateY(1px)). The :not(:active) matters: that rule
   comes earlier in the file with the same specificity, so a plain :hover rule would hide the pressed shadow. */

.layout-wide .strip-row {
  grid-template-columns: minmax(0, 1fr) minmax(0, auto) minmax(128px, 1fr);   /* was minmax(72px, 1fr) … minmax(72px, 1fr); a fixed
                                     minimum, so the spanning #exportStatus never changes the tracks */
  column-gap: 12px;
}
.layout-portrait .strip-title { flex-basis: calc(100% - 136px); margin-right: 136px; }  /* was 80px */
```

Markup: `<button type="button" class="export-btn" id="exportPdf">` (no `aria-label`), icon unchanged, `<span>Export PDF</span>`. The font family, weight and size equal what the user saw in the mockup (which kept the group's family and weight and overrode size, case and tracking). Chromium computes the 1.5px border as **1px** at device-pixel ratios 1, 2 and 3, which is what the mockup showed. How WebKit on an iPhone draws it is not known here; the manual check (AC175) looks at it. The reduced-motion rule (`.export-btn:active { transform: none }`, all transitions `0s`) is unchanged.

### States

| State | Border | Text and icon | Fill | Shadow | Transform |
|---|---|---|---|---|---|
| Rest | 1.5px `--accent` | `--accent` | plate gradient | `--plate-shadow` | none |
| Hover (hover devices only) | same | same | same | `--plate-shadow`, `0 0 0 1px --accent` | none |
| Pressed (`:active`) | same | same | same | `--plate-pressed` | `translateY(1px)` (`none` under reduced motion) |
| Keyboard focus | same | same | same | as rest or hover | none; plus the global 3px `--focus` outline, 2px offset |
| Forced colours | system button colour (measured: `CanvasText`-like, `rgb(0,0,0)` / `rgb(255,255,255)`) | system | none (gradient dropped) | none | as above |

Touch devices never get the hover ring (no sticky hover after a tap). The transition list stays `box-shadow .12s, transform .12s`, so the ring fades in over 120ms and is instant under reduced motion.

### Contrast (D91)

| Pair | Light | Dark | Needs |
|---|---|---|---|
| Brass text on `--plate-top` / `--plate-bottom` | 6.82 / **6.16** | **7.16** / 8.22 | 4.5 |
| Border and hover ring against `--surface` (card, panel) | 6.77 | 8.22 | 3 |
| Border against the plate inside it (worst stop) | 6.16 | 7.16 | 3 |
| Pressed: top 1–3px band (plate-top + 12% / 50% black) against brass, not under text | 5.19 | > 7.16 | 3 |
| Focus ring on `--surface` | 6.77 | 8.22 | 3 |

The plate never sits on the header glass or the page grain (it is in the board card or the panel), so those composites don't apply.

### Placement and fit (measured on a scratch copy, test environment, DejaVu Sans Bold)

Re-measured after the critic's review with `minmax(128px, 1fr)` (`scratchpad/v64m/propG.html`, `m6.js`): at every wide size and chip count, showing the status line changes neither the chip rows nor `#strip`'s position (it did with `max-content`: at 768×1024 with 8 chips the chips wrapped to two rows, and with the defaults they moved 28.6px off centre). Button **121.9 × 44px** in every layout (v6.3: 77.7 × 44). One line, `scrollWidth ≤ clientWidth`. Measured with §7g's exact CSS (`scratchpad/v64m/propF.html`, scripts `m.js`–`m5.js` there); hover shows the ring after the transition and pressed shows only the inset shadow, in both themes; with touch emulation `(hover: hover)` is false and a tap leaves no ring.

| Layout | Where | Result |
|---|---|---|
| 1440×900 | strip row, right column, vertically centred on the strip | right edge on the row's right edge; chips centred; ≥ 216px clear of the chips with 8 chips |
| 768×1024 | as wide | defaults: chips centred, 39px clear. 7 chips (Melodic minor) and 8 (Diminished W-H): the v6.3 grid with the wider button **overlapped** the last chip; with D90's grid the chips shift left by **31 / 57px** and stay **18.1px** clear, one row. All identical with the status line shown |
| 700–760 wide (wide layout) | as wide | defaults: one row, 18px clear (shifted 13px at 700). 7 chips: one row from 710px up (shifted 35–60px), two rows at 700. 8 chips: two rows up to 750px, one row at 760 (shifted 61px). v6.3 had one row at 700 (7 chips) and at 750 (8 chips), but there its own button overlapped the last chip by 2.8 and 3.8px; at 710–760 v6.3's chips came within 1–27px of its button. No overlap in v6.4; identical with the status shown |
| 390×844, 360×640 (phone emulation) | absolute, top 10px, right 0, on the title line | title "SCALE NOTES" one line, its text ends 83px (360) left of the button; its box ends 14.1px left of it; chips on the lines below, no overlap; header 63px (defaults) as v6.3 |
| 844×390, 640×360 (panel open) | last in `#controls`, its own grid row, `justify-self: start` | fits, no horizontal overflow; panel layout otherwise unchanged (its bottom already scrolls at 640×360 in v6.3) |

**Status line.** Unchanged CSS, still lines up: wide and portrait, the "PDF ready: Download PDF" text is right-aligned and its right edge equals the button's right edge (measured, 0px); short landscape, it is left-aligned and its left edge equals the button's left edge. It still sits under the button (row 2 of the grid in wide; after the strip in portrait; next grid row in the panel).

**Other fonts.** SF Pro (iPhone), Segoe UI and Roboto are narrower than DejaVu Sans Bold, so the button is expected to be narrower there; the 128px cap and the 136px title clearance leave room in both directions.

### Test sizes

CLAUDE.md's five, each in Light and Dark: 360×640, 390×844 (portrait and 844×390 landscape), 768×1024, 1440×900; plus 640×360 (panel) and 700×900 (narrowest wide).

## 7h. v6.5: breathing room (D92–D100)

**Scope.** CSS spacing, radius and one shadow; one line of the portrait fit in `geometry()` (D94). **Not changed:** colours other than the new `--card-shadow`, the board's drawing and markup rules (its size follows the fit), markers, controls and their sizes (apart from the Settings toggle's side padding, D95), text sizes (apart from the portrait brand, D100), `fitText` and its targets, the fold, D37's latch, the short-landscape bar (44px) and panel (apart from its corner radius), the strip row and Export PDF (§7g), the move logic, the tunings and the PDF (bytes unchanged). One `render()` path, as before. Source: the mockup script `scratchpad/dir/room.js`, option "Soft"; measurements from a scratch copy, `scratchpad/v65m/fin2.html` (scripts `p.js`, `q.js`, `sh.js`, `sb.js`, `sa2.js`, `w.js`, `o3.js`, `m.js` there; `fin.html` is the pre-critic draft, equal to `fin2.html` in portrait and wide), test environment, Chromium, phone emulation for portrait and short landscape.

### Tokens (D93)

In `:root` (spacing: both themes); `--card-shadow` and `--divider` also in `[data-theme="dark"]`.

| Token | Value | Used by |
|---|---|---|
| `--page-x` | `clamp(14px, 4vw, 18px)` (14.4 at 360, 15 at 375, 15.6 at 390, 17.2 at 430, 18 from 450) | body side padding and the full-bleed header's cancelling margins and side padding, portrait and wide |
| `--header-y` | `10px` | header padding top (`calc(var(--header-y) + env(safe-area-inset-top))`, D99) and bottom, portrait and wide |
| `--header-gap` | `12px` | portrait header margin-bottom (was 6px) |
| `--card-radius` | `10px` | `.controls`, `.board-card`, the short-landscape panel (was 4px) |
| `--board-pad-top` | `12px` | portrait board card top padding |
| `--board-pad-portrait` | `var(--board-pad-top) clamp(8px, 3vw, 12px) 6px` | portrait board card (was `4px 8px`) |
| `--fit-room` | `var(--board-pad-top)` (12px) | room the portrait fit leaves below the board (D94); tuned by overriding `--fit-room` itself (a custom property resolves `var()` where it is declared, so overriding `--board-pad-top` on the card alone does not move it) |
| `--board-pad-wide` | `clamp(16px, 2vw, 24px)` | wide board card (was 16px; D97) |
| `--app-max` | `1160px` | `.layout-wide .app` and `.layout-wide .header-inner` max-width (was 1240px) |
| `--short-x` / `--short-y` | `18px` / `6px` | short-landscape body padding from 700px wide, each `max(…, env(safe-area-inset-…))` (was 8px / 8px; D96) |
| `--short-gap` | `4px` | short-landscape bar-to-card gap from 700px wide (header margin-bottom; was 6px) |
| `--board-pad-short` | `2px 10px` | short-landscape board card from 700px wide (was none; D96) |
| `--card-shadow` | light `0 1px 3px rgba(0, 0, 0, .08)`; dark `0 1px 3px rgba(0, 0, 0, .4)` | `.board-card` wherever it is a card (D98) |
| `--divider-x` | `clamp(10px, calc(10px + (100vw - 360px) * 4 / 70), 14px)` (10 at 360, 10.8 at 375, 11.7 at 390, 13 at 412, 14 from 430) | portrait brand padding-right and margin-right, either side of the divider (D100) |
| `--divider` | light `rgba(140, 122, 102, .55)` (`--control-border` at 55%); dark `rgba(143, 122, 98, .5)` (`--control-border` at 50%) | portrait brand's right border (D100); a colour token, so in both `:root` and `[data-theme="dark"]` |

### CSS (replacing values in place; no second rule for the same selector)

```
body { padding: max(12px, env(safe-area-inset-top)) max(var(--page-x), env(safe-area-inset-right))
               max(12px, env(safe-area-inset-bottom)) max(var(--page-x), env(safe-area-inset-left)); }
.layout-portrait .header, .layout-wide .header {
  margin: calc(-1 * max(12px, env(safe-area-inset-top))) calc(-1 * max(var(--page-x), env(safe-area-inset-right)))
          14px calc(-1 * max(var(--page-x), env(safe-area-inset-left)));
  padding: calc(var(--header-y) + env(safe-area-inset-top)) max(var(--page-x), env(safe-area-inset-right))  /* D99 */
           var(--header-y) max(var(--page-x), env(safe-area-inset-left)); }
.layout-portrait .header { margin-bottom: var(--header-gap); }      /* the ONLY rule for this selector and property: delete
                                                                       v6.4's dead 12px (≈ line 240) and edit the 6px (≈ line 625) */
.layout-portrait .settings-toggle { padding: 2px 4px; }              /* D95, was 2px 6px */
.layout-portrait .header-inner { gap: 0; }                           /* D100, was 8px: edit the existing rule */
.layout-portrait .header .brand {                                    /* D100: edit the existing D84 rule (17px; gap 8px stays) */
  font-size: clamp(15px, calc(15px + (100vw - 375px) * 2 / 15), 17px);
  align-self: stretch;                                               /* the line runs the header's content height */
  padding-right: var(--divider-x); margin-right: var(--divider-x);
  border-right: 1px solid var(--divider); }
.controls, .board-card { border-radius: var(--card-radius); }        /* edit the existing rules; the panel is .controls */
.board-card { box-shadow: var(--card-shadow); }                      /* was none */
.layout-portrait .board-card { padding: var(--board-pad-portrait); }   /* --fit-room is read by geometry(), D94 */
.layout-wide .app, .layout-wide .header-inner { max-width: var(--app-max); }   /* .app and .header-inner base rules keep 1240px for nothing else; set the value there */
.layout-wide .board-card { padding: var(--board-pad-wide); }
@media (min-width: 700px) {                                          /* D96: width only, never height */
  .layout-short { padding: max(var(--short-y), env(safe-area-inset-top)) max(var(--short-x), env(safe-area-inset-right))
                           max(var(--short-y), env(safe-area-inset-bottom)) max(var(--short-x), env(safe-area-inset-left)); }
  .layout-short .header { margin-bottom: var(--short-gap); }
  .layout-short .board-card { padding: var(--board-pad-short); background: var(--surface);
                              border: 1px solid var(--border); box-shadow: var(--card-shadow); }
}
```

The v6.4 `.layout-short .board-card { padding: 0; background: none; border: 0; box-shadow: none }`, `.layout-short { padding: 8px … }` and `.layout-short .header { margin-bottom: 6px }` rules stay as the base for short layouts under 700px wide; the media block overrides them (the same selectors with a media condition, not a second unconditional rule). The builder may arrange the selectors differently if the computed values are the same. The short-landscape panel's `top: max(8px, …)`, width and max-height are unchanged; its radius follows `--card-radius`.

### Portrait fit (D94)

In `geometry()`, replacing `const avail = fitHeight() - app.els.header.offsetHeight - 6 - 8 - 4 - 66;`:

```
const cardCS = getComputedStyle(E.boardCard);                 // pinned once in setup(): E.boardCard = document.querySelector('.board-card')
const above = parseFloat(getComputedStyle(E.header).marginBottom) + parseFloat(cardCS.borderTopWidth) + parseFloat(cardCS.paddingTop);
const room = parseFloat(cardCS.getPropertyValue('--fit-room'));   // breathing room kept below the board (D94)
const avail = fitHeight() - E.header.offsetHeight - above - room - 66;
```

`app.fitChrome = [above, room]` is recorded for the tests. Read after `fitText` (as `offsetHeight` already is), so it costs no extra forced layout. The collapsed fold and `.app`'s portrait gap are 0, so nothing else sits between the header and the card.

**Measured (defaults unless noted; `F` = the 15-fret length; gap = visible bottom − board bottom).**

| Viewport | Header v6.4 → v6.5 | m v6.4 → v6.5 | F v6.4 → v6.5 | Spacing | Gap below board | Result |
|---|---|---|---|---|---|---|
| 360×640 | 63 → 67 | 27 → **25** | 466 → 445 | equal | 7 → 12 | fits |
| 375×548 | 63 → 67 | 24 → 24 | 420 → 420 | equal | page scrolls, as in v6.4: the board's bottom is 54px below the fold (v6.4: 36px; +4 header, +6 gap, +8 card top) | fallback |
| 390×664 | 63 → 67 | 28 → **27** | 489 → 467 | equal | 7 → 12 | fits |
| 390×750 | 63 → 67 | 32 → 32 | — | equal | 7 → 12 | fits |
| 390×844 | 63 → 67 | 32 → 32 | 665 → 642 | blend → **equal** (D35: the blend no longer fits at m 32) | 7 → 12 | fits |
| 430×740 | 63 → 67 | 32 → **31** | — | equal | 7 → 12 | fits |
| 390×1200 | 63 → 67 | 32 → 32 | — | blend | — | fits |
| 360×640 stress | 72 → 76 | 26 → 25 | — | equal | 7 → 12 | fits |
| 390×664 stress | 73 → 77 | 27 → 26 | — | equal | 7 → 12 | fits |
| 390×844 stress | 73 → 77 | 32 → 32 | — | equal | 7 → 12 | fits |
| 375×548 stress | 73 → 77 | 24 → 24 | — | equal | page scrolls (64px; v6.4 46px) | fallback |

Labels stay ≥ 12px bold (12px at 360×640 and 390×664, 14px at 390×844); every fret space ≥ m + 4. The 24px floor and the fallback are unchanged. With the card collapsed and the defaults, the gaps around the board at 360×640 are: viewport edge to card 14.4px, card edge to board 11.8px (1px border + 10.8px padding; the fret-number gutter is inside the board), header bottom to card 12px, card top to board 13px, board bottom to visible bottom 12px. **Derived, not hard-coded** (360×640): with the card's top padding forced to 20px, v6.4's constant overruns the screen by 9px; D94 gives `above` 33, m 25 and still leaves 12px below the board. With `--fit-room: 20px`, D94 gives m 25 and leaves 20px. **Side room** (viewport edge to the board's edge, through the card): 21 → 27px at 360, 21 → 30px at 390, 23 → 32px at 430. **The card's bottom edge** is below the fold in portrait, as v6.4's was: the scale strip and Export PDF sit under the board inside the card, one scroll away (D67), so on the first screen the card reads as a frame on three sides with 12px of room under the board.

**D37.** Unchanged: the latch holds `Hv`; the spacing is read on every geometry pass, so a spacing change by a breakpoint re-fits on the next render with no growth of the latched height. The geometry key still decides rebuilds (D24).

### Header (D95)

Six ways of keeping line 1 on one line at 360×640 were measured on the scratch copy (`m.js`); header height with the defaults / stress state:

| Option | Logo from the left edge at 360 | Header 360 | Lines' box 360 | Line 1 at 390 |
|---|---|---|---|---|
| Soft as mocked | 14.4 | **77** / 91 (line 1 wraps) | 149.7 | 15px |
| Header side 12px below 376px | 12 (no extra room at 360) | 67 / 76 | 154.5 | 15px |
| Brand and header gaps 8 → 6px | 14.4 | 67 / 76 | 153.7 | 15.5px |
| Header side 14px + gap 6px | 14 | 67 / 76 | 152.5 | 15px |
| Brand 17 → 16px | 14.4 | 67 / 76 | 155.7 | 15.5px |
| **Toggle padding 6 → 4px (chosen)** | **14.4** | **67 / 76** | **153.7** | **15.5px (= v6.4)** |

**Safe-area top (D99):** with a 47px top inset (computed, not emulated: Chromium's test build cannot set `env()` insets) the header is 47 + 10 + 44 + 10 + 3 = 114px (v6.4 `max(8px, 47px)`: 102px) and the board is fitted to what is left; with no inset (Safari's browser UI) it is 67px.

Measured with the chosen option: logo left and toggle right are both `--page-x` from the viewport edge (14.4 / 15 / 15.6 / 17.2px at 360 / 375 / 390 / 430); the toggle's top is 10px below the header's top; the toggle is 183.7 / 197.5 / 211.3 / 248.1px wide (without the divider; D100's divider and brand sizes make it 182.7 / 194.8 / 194.9 / 227.1, see the next section). Wide: brand left = board card left = 18px at 768, 132.5px at 1440 (header and column share `--app-max`).

### Divider between the brand and the toggle (D100)

Measured on scratch copies of `fin2.html` (the v6.5 draft) with the divider added (`scratchpad/v65m/D0`–`D7`, `E1`–`E4`, `fin3`–`fin5.html`; scripts `dv.js`, `sw.js`; test environment, phone emulation). "Clear" is the room between the brand text's right edge and the line, and between the line and the toggle's plate. Header with the defaults / stress state at 360×640; line 1's size and lines with the defaults.

| Variant | Clear each side at 360 / 390 / 430 | Header 360 | Line 1 at 360 / 375 / 390 | Header 375×548 |
|---|---|---|---|---|
| v6.5 draft (8px gap, no line) | — (8px logo-text to plate) | 67 / 76 | 13 / 14 / 15.5px, 1 line | 67 |
| Mockup: 14px fixed, brand 17px | 14 / 14 / 14 | **77** / 107 (line 1 wraps to 2, stress to 3) | 13px, 2 lines / 2 / 13.5 | **77** |
| `clamp(10px, 3.5vw, 14px)`, brand 17px | 12.6 / 13.7 / 14 | **77** / 91 | 2 lines / 2 lines / 13.5 | **77** |
| same, brand 16px below 390 | 12.6 / 13.7 / 14 | **77** / 91 | 2 lines / 13 / 13.5 | 67 |
| same, brand 15px below 390 | 12.6 / 13.7 / 14 | **77** / 91 | 2 lines / 13.5 / 13.5 | 67 |
| 10 → 14px linear 360–430, brand 16px below 390 | 10 / 11.7 / 14 | **77** / 91 | 2 lines / 13.5 / 14 | 67 |
| 12px fixed, brand 15px below 390 | 12 / 12 / 12 | **77** / 91 | 2 lines / 14 / 14 | 67 |
| 10 → 14px linear, brand 15px below 390 | 10 / 11.7 / 14 | 67 / 76 | 13 / 14 / 14px | 67 |
| 10 → 14px linear, brand 15 → 17px over 360–390 (`fin4`) | 10 / 11.7 / 14 | 67 / 76 | 13 / 13.5 / 14px | 67 |
| **10 → 14px linear, brand 15px to 375 → 17px at 390 (`fin5`, chosen)** | **10 / 11.7 / 14** | **67 / 76** | **13 / 14 / 14px** | **67** |

The line's 1px plus 2 × `--divider-x` (21–29px) replaces the 8px gap, so the toggle loses 13–21px. At 360 the v6.5 draft had 3px to spare (lines' box 153.7 against 150.7 needed), so the room must be smaller there and the brand must give some back: 15px saves 12px of brand text (101.5 → 89.5px). The brand ramp is held at 15px up to 375 wide, so the toggle stays **194.9px from 375 to 390** (`.st-lines` 164.8px) instead of narrowing, and 375-wide phones keep the v6.5 draft's line-1 size.

**Chosen (`fin5.html`), defaults:**

| Width | `--divider-x` = clear left / right of the line | Brand | Toggle | `.st-lines` | Line 1 / line 2 | Header | m (height) | F |
|---|---|---|---|---|---|---|---|---|
| 360 (×640) | 10 / 10 | 15px (89.5px) | 182.7 | 152.7 (≥ 150.7) | 13px 1 line / 14px | 67 | 25 | 445 (unchanged) |
| 375 (×548) | 10.8 / 10.8 | 15px | 194.8 | 164.8 | 14px / 14px | 67 | 24 (scrolls, as D94) | unchanged |
| 390 (×664, ×844) | 11.7 / 11.7 | 17px (101.5px) | 194.9 | 164.9 | 14px / 14px | 67 | 27 / 32 | 467 / 642 (unchanged) |
| 412 (×915) | 13 / 13 | 17px | 212.6 | — | 15.5px / 14px | 67 | 32 | unchanged |
| 430 (×740) | 14 / 14 | 17px | 227.1 | — | 17px / 14px | 67 | 31 | unchanged |

- **Every width from 360 to 699** (1px steps, `sw.js`): header 67px, line 1 on one line, clear room ≥ 10px each side, logo and toggle still `--page-x` from the edges, logo and toggle centred on the same line (y 32).
- **Stress state:** header 76 (360) / 77 (375, 390, 412, 430), line counts and marker sizes exactly as the v6.5 draft's (line 2 at 375×548 stays 14px). The line stretches with the header (52.8px at 360, 54px at 390).
- **8 chips** (Diminished): header 77 at 360 (as the draft: line 1 wraps in both), 67 elsewhere; line 1 is 13.5px at 375 and 390 (draft 14 / 15px), 15px at 412 (draft 16.5px).
- **Line 1 is smaller than in the v6.5 draft at 390–429 wide** (390: 15.5 → 14px; 412: 17 → 15.5px), because the line and its room take 21–27px there. It is never below 13px and `fitText`'s targets are unchanged.
- m and F: **unchanged from the v6.5 draft at every measured size and state** (the header's height is what the fit reads, and it is the same).

**Divider colour.** The line is decorative (it separates two things that are already apart and each has its own visible boundary: the toggle's plate), so WCAG 1.4.11's 3:1 does not apply. `--border` on the header glass measures 1.28:1 (light) and 1.42:1 (dark), which reads as missing at 1px. `--divider` is `--control-border` at reduced alpha: light `rgba(140, 122, 102, .55)` ≈ `#baae9e` on `#f3ede3`, **1.87:1**; dark `rgba(143, 122, 98, .5)` ≈ `#524537` on `#15100c`, **2.04:1**; lighter than the toggle's own border (`--control-border`, ≥ 3:1), so the plate stays the stronger edge. Forced colours: the border becomes `CanvasText`, which is fine. Preview: `scratchpad/v65m/v65-header-divider-preview.png` (crops `hd-crop-*.png`, full pages `hd-full-*.png`; draft vs divider at 360×640 and 390×844, Light and Dark).

### Short landscape (D96)

Measured at Safari-like landscape heights (bars showing) and at the full-screen sizes, phone emulation, defaults. "Page scroll" is `scrollHeight − innerHeight`; "board bottom" is `#boardSvg`'s bottom edge from the viewport's top.

| Viewport | Look | m v6.4 → v6.5 | Page scroll v6.4 / v6.5 | Board scroll | Board bottom v6.4 / v6.5 | Board from the sides |
|---|---|---|---|---|---|---|
| 844×340 | card | 32 → 32 | **16 / 16** (v6.4 already scrolls) | 0 | 348 / 347 | 8 → 29 |
| 844×365 | card | 32 → 32 | 0 / 0 | 0 | 348 / 347 | 8 → 29 |
| 932×380 | card | 32 → 32 | 0 / 0 | 0 | 348 / 347 | 8 → 29 |
| 844×390 | card | 32 → 32 | 0 / 0 | 0 | 348 / 347 | 8 → 29 |
| 812×375 | card | 32 → 32 | 0 / 0 | 0 | 348 / 347 | 8 → 29 |
| 700×340 | card | 32 → 29 | 16 / 16 | 0 | 348 / 347 | 8 → 29 |
| 667×330 | v6.4 (under 700 wide) | 29 → 29 | **26 / 26** (v6.4 already scrolls) | 0 | 348 / 348 | 8 |
| 640×360 | v6.4 (under 700 wide) | 28 → 28 | 0 / 0 | 0 | 348 / 348 | 8 |

From 700px wide: the bar's top is 6px from the viewport's top (was 8), the card's top 4px below the bar (was 6), the board 3px inside the card (1px border + 2px), the card's bottom at 350 (2px below v6.4's board bottom), the card's left edge 18px from the viewport's. Total height is identical to v6.4 (6 + 44 + 4 + 1 + 2 + 290 + 2 + 1 + 6 = 8 + 44 + 6 + 290 + 8 = 356px), so every page-scroll value equals v6.4's. With AC9's 47px side insets at 844×390 and 844×340 the board still fits its width with m 32 and no board scroll (page scroll 0 / 16, as v6.4). **640×360 cannot take the card:** its 15 frets at 34px already use the whole 624px, so it keeps v6.4's layout exactly. The Soft mockup's values (10px body, `6px 10px` card) would have added 18px: 844×365 would scroll 9px and 844×340 34px. The open panel is unchanged at 844×390, 844×340, 932×380 and 640×360 (rect, internal scroll 12 / 62 / 22 / 42px, Export button 17px in, 121.9px wide) except its 10px corners. On the card the landscape fret numbers and pegs sit on `--surface` instead of the page grain: fret numbers 6.36 / 7.24 (were grain worst 5.19 / 5.73).

### Wide (D97)

| Viewport | m v6.4 → v6.5 | Card padding | Chip rows (defaults / 7 / 8 chips / stress) | Export clear of the last chip |
|---|---|---|---|---|
| 1440×900 | 36 → 36 | 24 | 1 / 1 / 1 / 1 (= v6.4) | 246.5 / 194.5 / 168.5 px |
| 1180×820 | 36 → 36 | 23.6 | 1 / 1 / 1 / 1 | ≥ 153 |
| 1024×768 | 36 → 36 | 20.5 | 1 / 1 / 1 / 1 | ≥ 75 |
| 768×1024 | 31 → **30** | 16 | 1 / 1 / 1 / 1 (= v6.4) | 33 / 18.1 / 18.1 / 18.1 |
| 700×900 | 28 → 28 | 16 | 1 / 2 / 2 / 2 (= v6.4) | 18.1 / 37 / 37 / 37 |

At 700×900 the board already scrolled inside its own container in v6.4 (by 19px); now by 31px (AC5 allows it). No page overflow anywhere. Header 67px.

### Strip row and Export PDF

Portrait: the button's right edge stays on the strip row's right edge (now 11.8–13px inside the card's border, was 9px); its top 13px below the row's top; the title's box ends 14.1px left of it; no chip overlaps it; the title is on one line (360, 390, 430 wide; defaults, stress, 8 chips). Wide: D90's grid is unchanged; the status line still moves nothing (AC171's check reruns). Short landscape: in the panel, unchanged.

### Contrast and other modes

No text or control colour changes; every text pair keeps its background (the only move is short-landscape fret numbers from the page onto the card, which raises them). The shadow and the header divider (D100) are decorative. Forced colours drop the shadow; the 1px border stays. Reduced motion: nothing new moves. Safe areas: every new side value is `max(value, env(…))`, so notches and the home bar still win; the header's top is `calc(10px + inset)` (D99). The PDF is untouched (AC164's hashes stand).

### Test sizes

CLAUDE.md's five, each in Light and Dark: 360×640, 390×844 (portrait and 844×390 landscape), 768×1024, 1440×900; plus 375×548, 390×664, 390×750, 430×740 (fit); 844×340, 844×365, 932×380, 667×330, 700×340, 812×375 and 640×360 (D96, Safari-like landscape heights); and 700×900 (narrowest wide).

## 7i. v6.6: the landscape board fits Safari's visible height (D101–D107)

**Scope.** Short landscape only (`innerHeight < 500`, not portrait): one CSS value (D101), the short branch of `geometry()` (D102, D103), the landscape fret-number `y`, the landscape peg sizing (D104) and the `fitShort` state field. **Not changed:** portrait, wide, the summary bar (44px), the panel apart from its `max-height` (D106), the strip row, Export PDF, colours, tokens, the board's drawing rules, `fitHeight()` and the D37 latch apart from the one re-read after a rotation (D105), the move logic, the tunings and the PDF (bytes unchanged). One `render()` path. Measurements from scratch copies, `scratchpad/v66m/` (`base.html` = v6.5 as committed, `v66.html` = the draft fit with `SHORT_S_MIN` switchable; scripts `gen.py`, `meas.js`, `latch.js`, `panel.js`, `same.js`, `prev.js`; results `meas.txt`), Chromium, phone emulation.

### Why it does not fit today

Short landscape from 700px wide stacks: body top 6 + bar 44 + gap 4 + card border and padding 3 + board `6·44 + 26` = 290 + card 3 + body bottom `max(6px, env(safe-area-inset-bottom))`. In Chromium (inset 0) that is **356px**. On an iPhone in landscape the home-indicator inset is 21px, so it is **371px**. Safari in landscape with its bars showing leaves roughly 340–365px (**an estimate**, not measured on a device; every Safari-like height in this section, e.g. 844×340 and 844×330, is a target chosen from that estimate; AC196 records the real value). Below 700 wide (667×330) the base rules give the same 66px of chrome (8 + 44 + 6 + 8), board unchanged.

### CSS (D101)

```
.layout-short { padding: max(8px, env(safe-area-inset-top)) max(8px, env(safe-area-inset-right))
                         8px max(8px, env(safe-area-inset-left)); }                /* was max(8px, env(…-bottom)) */
@media (min-width: 700px) {
  .layout-short { padding: max(var(--short-y), env(safe-area-inset-top)) max(var(--short-x), env(safe-area-inset-right))
                           var(--short-y) max(var(--short-x), env(safe-area-inset-left)); }   /* was max(var(--short-y), env(…-bottom)) */
}
```

Edit the two existing rules; no new rule. A comment says why (D101). The panel keeps `position: fixed` and `top: max(8px, env(safe-area-inset-top))`; its `max-height` (both the `100vh` fallback and the `100dvh` line) becomes

```
max-height: calc(100dvh - max(8px, env(safe-area-inset-top)) - max(8px, env(safe-area-inset-bottom)));
```

so its bottom edge, and every control scrolled inside it, stays above the home-indicator inset (D106). In Chromium (insets 0) it equals the old `calc(100dvh − 16px)`.

**Rotation re-read (D105).** In `setup()`'s resize handler, the width-change branch also starts (restarting if pending) a 400ms timer that sets `app.fitLatch = null` and schedules a render. Height-only changes keep their 350ms debounce and the latch rules.

### Fit (D102–D104)

In the data tables: `const SHORT_S_MIN = 40; // landscape string spacing floor (SPEC D104; 44 if the user keeps 44px pegs)`. In `geometry()`'s short branch, replacing `g.S = short ? 44 : 48` for short (wide keeps 48):

```
const px = v => parseFloat(v) || 0;
const bodyCS = getComputedStyle(document.body), cardCS = getComputedStyle(E.boardCard);
const chrome = px(bodyCS.paddingTop) + px(bodyCS.paddingBottom)
  + E.header.offsetHeight + px(getComputedStyle(E.header).marginBottom)
  + px(cardCS.borderTopWidth) + px(cardCS.borderBottomWidth) + px(cardCS.paddingTop) + px(cardCS.paddingBottom);
const avail = Math.floor(fitHeight()) - chrome;                      // D105: latched visible height
g.S = Math.max(SHORT_S_MIN, Math.min(44, Math.floor((avail - 20) / 6)));
g.R = Math.max(20, Math.min(26, avail - 6 * g.S));                   // fret-number row: trimmed first, 26 → 20
app.fitShort = { chrome, avail, S: g.S, R: g.R };
```

then `g.m = max(28, min(mBase, g.S − 10, floor(g.F / FRETS) − 6))` (short only), `g.height = 6·g.S + g.R`, fret numbers at `y = B + g.R / 2 + 2`, and in `render()` each landscape peg gets `h = min(44, g.S)`, `top = ac − h/2`, `height` and `min-height` = `h` px. Read after `fitText()` (as D94). The geometry key already contains height and S, so a change rebuilds once and an unchanged fit rebuilds nothing. With R 26 and S 44 every value equals v6.5's, so `#boardSvg` is byte-identical wherever v6.5 fitted.

### Measured

Body bottom padding emulated on the scratch copies by a CSS override, since Chromium cannot set `env()` insets: v6.5 with a 21px inset = `max(6, 21)` = 21px. Options a and b no longer read the inset (D101), so their results are the same with and without it. "Scroll" = `scrollHeight − innerHeight` (0 = fits); S string spacing, R fret-number row, m marker, peg = peg height (width 50 throughout). Defaults, Light (Dark identical in geometry).

| Viewport | v6.5 scroll, inset 0 / 21 | **a** (pegs stay 44, `SHORT_S_MIN` 44): scroll · S · R · m | a+ (a, plus D107's trims): scroll | **b** (pegs ≥ 40, `SHORT_S_MIN` 40): scroll · S · R · m · peg | b but honouring the 21px inset: scroll · S |
|---|---|---|---|---|---|
| 844×340 | 16 / **31** | 10 · 44 · 20 · 32 | 2 | **0** · 42 · 22 · 32 · 42 | 1 · 40 |
| 844×330 | 26 / **41** | 20 · 44 · 20 · 32 | 12 | **0** · 40 · 24 · 30 · 40 | 11 · 40 |
| 844×320 | 36 / **51** | 30 · 44 · 20 · 32 | 22 | **6** · 40 · 20 · 30 · 40 | 21 · 40 |
| 932×350 | 6 / **21** | 0 · 44 · 20 · 32 | 0 | **0** · 44 · 20 · 32 · 44 | 0 · 41 |
| 812×330 | 26 / **41** | 20 · 44 · 20 · 32 | 12 | **0** · 40 · 24 · 30 · 40 | 11 · 40 |
| 700×340 | 16 / 31 | 10 · 44 · 20 · 29 | 2 | **0** · 42 · 22 · 29 · 42 | 1 · 40 |
| 667×330 | 26 / 39 | 20 · 44 · 20 · 29 | 12 | **0** · 40 · 24 · 29 · 40 | 9 · 40 |
| 844×365 | 0 / 6 | 0 · 44 · 26 · 32 (= v6.5) | 0 | 0 · 44 · 26 · 32 · 44 (= v6.5) | 0 · 44 |
| 844×390, 932×380, 640×360 | 0 / 0 (640×360: 9) | = v6.5 | = v6.5 | = v6.5 (byte-identical board) | 640×360: 0 · 43 |

- **Option a fits only at 350px of visible height or more** (minimum page 6 + 44 + 4 + 3 + 264 + 20 + 3 + 6 = 350). It cuts today's on-device scroll by 21px (31 → 10 at 844×340) but never removes it below 350.
- **Option b fits at 326px or more** (6 + 44 + 4 + 3 + 240 + 20 + 3 + 6). At 844×320 it scrolls 6px; a 39px floor would fit 320 (S 39, R 20, m 29, pegs 39), not proposed.
- **Labels:** 14px at m 32, 13px at m 29–30 (never below 13). **Gaps:** markers on neighbouring strings ≥ 10px apart (S − m); pegs touch edge to edge at every S, as today.
- **Controls out of the inset (b, fitted):** lowest peg bottom 31 / 33 / 29 / 33px above the viewport bottom at 844×340 / 844×330 / 932×350 / 812×330 (≥ 21). The fret-number row's text ends 9.5–10.5px above the bottom (its text box), so on a real phone the home-indicator pill (about 8–13px up, centred) runs just under or across the lower edge of the middle fret numbers (5–9), as in the preview; harmless, non-interactive.
- **No horizontal overflow, no board scroll** at any size above; m from the width is unchanged (the S − 10 cap only binds at S < 42).
- **Latch (D105, `latch.js`, b at 844):** 340 → 380 → 345 → 390 → 340: same key, no rebuild; → 330: one rebuild (S 40); → 340: no regrow; portrait and back at 365: re-measured, S 44 / R 26.
- **Unchanged (`same.js`, `panel.js`):** `#boardSvg`, peg rects and page scroll identical to v6.5 at 360×640, 390×844, 768×1024, 1440×900, 844×390, 844×365, 932×380 and 640×360; open panel rect and internal scroll identical at 844×340 (62px), 844×330 (72px) and 932×350 (52px).

**Built (§22):** the build reproduces column **b** exactly at every size above, with and without the simulated inset (scroll, S, R, m, peg; lowest peg 31 / 33 / 29 / 33px above the bottom at 844×340 / 844×330 / 932×350 / 812×330, 31 at 700×340, 32 at 667×330), and the open-panel values above.

Preview: `scratchpad/v66m/v66-preview.png` (v6.5 vs a vs b at 844×340 and 844×330, simulated 21px inset shaded with a home-indicator pill, Light; tiles `pv-*.png`).

### Test sizes

CLAUDE.md's five, Light and Dark (360×640, 390×844, 844×390, 768×1024, 1440×900); plus 844×340, 844×330, 844×320, 932×350, 812×330, 700×340, 667×330, 844×365, 932×380 and 640×360, each also with the simulated 21px bottom inset.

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
7. **v5:** fret sweep play-along with an optional metronome click. (M) **Retired in v5.1** (D58).
8. **v6:** "Luthier" chrome: warm paper with a fine grain, brass accent, serif display type, underlined fields and text tabs, and a quiet Export PDF button by the board. (M)
9. **v6.1:** soft depth (domed markers, wells, a brass tab key, raised plates) and text that shrinks, then wraps. (M)
10. **v6.2:** warm brass-gold notes and garnet roots that match the chrome and the neck, on screen and in the PDF. (S)
11. **v6.4:** a brass-outlined "Export PDF" button that reads as a button. (S)
12. **v6.5:** "Soft" breathing room: page margins, a roomier header and the board in a padded, rounded card, with the portrait fit derived from the computed spacing. (S)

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
10. Every select, button and toggle is at least 44×44 CSS px (**v5:** including `#sweepPlay`, `#exportPdf`, the sweep fieldset's buttons and checkbox labels, and `#sweepBpm`). Every `<select>` has a computed font-size of at least 16px. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies. **v6:** `#exportPdf` is checked by the board (or in the panel on short landscape), AC120.
11. Contrast is at least 4.5:1 in Light and Dark for every text pair in the §7 token table: marker labels (mint `#6ee7b7`/`#052e1f` and violet `#7c3aed`/white), fret numbers, control text, and accent buttons (axe-core plus a script over the computed colours). Control borders and the focus ring are at least 3:1 against their background. No `#f4b942`, `#b3261e` or other v2 cream or brown token remains in the CSS or in the logo. **v6:** the token pairs are those of §7c, and the background for header text is the §7c "glass worst" composite. Only `#f4b942` and `#b3261e` stay banned; warm browns and creams are now the Luthier palette (D60). **v6.2 (AC156):** the marker pairs are brass `#e3b55f`/`#2a1d14` (8.60) and garnet `#9e2a3a`/white (7.38), §7e.
12. In every label mode, the root marker is a rounded square with a 2px `#ede9fe` ring, and the other markers are circles. **v6.2 (AC156):** the ring is `#f6dfc0`.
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
33. The fingerboard is rosewood in both themes. The grain is a static pattern (no `feTurbulence` in the DOM). **v6:** the page's paper grain uses `feTurbulence` inside a CSS data URI (D61); that is not in the DOM, so this check is unchanged.

**Theme and persistence**
34. With no saved choice, the theme follows emulated `prefers-color-scheme`. The toggle overrides it and survives a reload.
35. After a reload, the key, scale, tuning (preset or per-string custom), label mode, spelling override and theme are restored. **v4:** the portrait `controlsOpen` setting is restored too (AC65). **v5:** the five sweep settings are restored too; play state is not (AC105). **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
36. With `localStorage` throwing on access: the app loads with the D15 defaults and logs no console errors.

**Process**
37. Before-and-after Playwright screenshots: desktop, phone portrait and phone landscape, each in Light and Dark (`CLAUDE.md`).

**Palette, gloss and glow (v3)**

38. In both themes: non-root marker shapes compute to fill `#6ee7b7` with text `#052e1f`. Root squares compute to `#7c3aed` with `#ffffff` text and a 2px `#ede9fe` stroke. Scale-strip chips and the logo use the same colours. **v6.2 (AC156):** replaced by AC149: notes `#e3b55f` with `#2a1d14` text and a `rgba(42,29,20,.35)` edge; roots `#9e2a3a` with white text and a 2px `#f6dfc0` stroke; chips and logo the same.
39. The computed `:root` token values in Light and Dark equal the §7 token table exactly, and a script recomputes every listed ratio at or above its listed value. `--header-glass` alpha ≥ .80. **v6:** the chrome tokens are checked against §7c instead, with alpha ≥ .92 (AC112). **v6.2 (AC156):** the marker tokens and `--chip-edge` against §7e.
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

83. **Button.** `button#exportPdf` is inside `#controls`, has the visible text "Export PDF" and an `aria-hidden` icon, is ≥ 44px tall, and is reachable by Tab at 1440×900, at 390×844 with the card expanded, and at 844×390 with the panel open. **v6:** replaced by AC120 (visible text "PDF", accessible name "Export PDF", by the board except on short landscape).
84. **Download and name.** At 1440×900, clicking it fires one download (synchronously in the click, no status link) whose `suggestedFilename` is `neckmap-a-minor-pentatonic-standard.pdf`. C#, Natural minor (Aeolian), Drop C# gives `neckmap-c-sharp-natural-minor-aeolian-drop-c-sharp.pdf`. Bb, Major (Ionian), "F# A E G# A E" gives `neckmap-b-flat-major-ionian-f-sharp-a-e-g-sharp-a-e.pdf`. A custom tuning ends in `-custom.pdf`. Eb, Minor pentatonic, Eb Standard gives `neckmap-e-flat-minor-pentatonic-eb-standard.pdf`.
85. **Structure.**
    - The bytes start with `%PDF-1.4\n`, the second line is exactly the 6 bytes `25 E2 E3 CF D3 0A`, everything after it is 7-bit ASCII, and the file ends with `%%EOF\n`.
    - Each xref entry's offset points at `N 0 obj`, `startxref` points at `xref`, and each stream's `/Length` equals its byte count.
    - pypdf opens it with `strict=True` and no warnings; it has exactly 2 pages.
    - With `locale: 'en-US'` (and a bare `en`) every `/MediaBox` is `[0 0 792 612]`; with `de-DE` and `en-GB` it is `[0 0 841.89 595.28]`.
    - The file is ≤ 150 KB.
86. **Fonts.** The only font resources are `/Helvetica` and `/Helvetica-Bold`, `/Type1`, `/WinAnsiEncoding`, with no `/FontDescriptor` or `/FontFile*`. No `/Filter` appears anywhere. **v6 (D68):** the only font resources are exactly `/Helvetica`, `/Helvetica-Bold`, `/Times-Italic` and `/Times-Bold` (as `/F1`–`/F4`), each `/Type1`, `/WinAnsiEncoding`, with no `/FontDescriptor` or `/FontFile*`; **every page's `/Resources` lists all four**; `pdffonts` shows the four, none embedded. Page 1's "Neckmap" is drawn with `/F3` and its key · scale title with `/F4`; page 2's "Neckmap" with `/F3`; no other text uses `/F3` or `/F4`. No `/Filter` appears anywhere.
87. **Text.** `pdftotext` of page 1 contains "Neckmap", "A · Minor pentatonic", "Tuning: Standard — E A D G B E", "Labels: Notes", "SCALE NOTES", "A C D E G", "Made with Neckmap · 18 Dec 2026" and "Page 1 of 2". Page 2 contains "INTERVALS", "POSITIONS", "Position 1" through "Position 5", "frets 4–8" and "Page 2 of 2". The Info `/Title` is written as `<FEFF…>` hex in the raw bytes, pypdf decodes it to "Neckmap · A Minor pentatonic · Standard", and `/CreationDate` starts `D:20261218`.
88. **Board 1 equals the screen.** For the defaults, and again for D, Harmonic minor, Drop D, ♭ spelling, Degrees: page 1's `/NmBoard` holds as many `/NmNote` plus `/NmRoot` sequences as there are `.slot.on` on screen, and as many `/NmRoot` as `.slot.on.root`. The label strings drawn inside them, in board order, equal the slots' `text` contents (with ♭/♯ matched to `/NmFlat` / `/NmSharp` sequences).
89. **Board 2 label mode (D45).** In Notes and Degrees mode, page 2's caption is "INTERVALS" and its minor-pentatonic board contains `/NmFlat` sequences. In Intervals mode, page 1's caption is "INTERVALS" and page 2's is "NOTES".
90. **Positions (D46).**
    - `positionWindows` gives, in Standard tuning: A minor pentatonic 4–8, 7–11, 9–13, 11–15, 2–6; E minor pentatonic 0–3, 2–6, 4–8, 6–10, 9–13; A major 4–8, 6–10, 9–13, 11–15, 1–5; E Phrygian dominant 0–3, 3–7, 4–8, 6–10, 9–13.
    - **Exhaustive (critic, v5):** for all 17 keys × 19 scales × string 6 tuned to each of the 12 pitch classes (the other strings Standard), it returns exactly 5 windows with 5 distinct `lo`, each 4 or 5 frets wide (`hi − lo` = 3 or 4), all within 0–15, and each window's anchor tone is used once.
    - In the PDF, A minor pentatonic Position 1 draws exactly 12 markers: string 6 frets 5, 8; string 5 frets 5, 7; string 4 frets 5, 7; string 3 frets 5, 7; string 2 frets 5, 8; string 1 frets 5, 8; the three roots are `/NmRoot`: string 6 fret 5, string 4 fret 7 and string 1 fret 5 (**v5 build:** corrected; string 4 fret 5 is G). Position 5 (frets 2–6) has no open column; E minor pentatonic Position 1 (frets 0–3) has one.
91. **Deterministic.** `buildPdf` with a fixed state, date and paper returns identical bytes at 390×844 and 1440×900, in Light and Dark, and while a sweep is paused at fret 3 (D56). Two calls in a row are identical. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies.
92. **Looks right (render check).** `pdftoppm -r 100` renders both pages of the default PDF without errors. On page 1: the page corners are white; a pixel at the horizontal centre of the root marker at string 6 fret 5, 5pt below its top edge (clear of the label), is within 10 per channel of `#7c3aed`; the same point on the note marker at string 6 fret 8 is within 10 of `#6ee7b7`; the board face is within 6 of `#f1f5f9`; less than 25% of page 1's pixels are visibly inked (any channel below 230; **v5 build:** the pale board face alone covers about 27% of the page, so plain "non-white" could not hold, D-B28). Rendered at 300 dpi, the ♭ in "♭3" on the chips fits inside the 10.5pt line height and does not overlap the digit. Page 1's lowest non-white pixel above the footer is within 100pt of the footer, and so is page 2's (no large empty band). **v6 (D68), replacing the colour checks above:** the four page corners are within 3 per channel of `#fbf8f2`; the root and note marker points are within 10 of `#7c3aed` and `#6ee7b7` as above (**v6.2:** `#9e2a3a` and `#e3b55f`, AC155); a point on the board face at the centre of fret space 1, midway between strings 3 and 4 (16pt from each string, clear of markers, wires, strings and inlays), is within 6 of `#f3ede3`; the point at x 44 (the open column's centre), midway between strings 3 and 4, is within 6 of `#fbf8f2`. "Visibly inked" now means any channel below **215** (the page fill and the board face are lighter than that in every channel, so they don't count as ink), and less than 25% of page 1's pixels are inked. "Non-white" in the empty-band check means more than 6 per channel away from `#fbf8f2`. The ♭ check at 300 dpi holds as above.
93. **Palette.** Every `rg` / `RG` colour in both content streams is one of the §7a palette colours (the rosewood board colours and the gloss gradients never appear). **v6 (D68):** every `rg` / `RG` colour is one of the §7c "PDF paper" colours, and none of v5's slate and violet chrome colours (`#0f172a`, `#475569`, `#64748b`, `#6d28d9`, `#cbd5e1`, `#f1f5f9`, `#94a3b8`, `#334155`, `#e9eef5`, and `#ffffff` other than root text) appears. **v6.2 (AC156):** the palette is §7c's with §7e's note and root, and none of `#6ee7b7`, `#047857`, `#052e1f`, `#7c3aed` appears in any stream or shading. Each content stream's first drawing operation is a `#fbf8f2` fill of exactly the MediaBox.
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
    - **Widths (critic, v5):** for every string the PDF draws in the default sheet and for all 19 scale names and 41 tuning names, the app's computed width in Helvetica and Helvetica-Bold at 10pt equals reportlab's `pdfmetrics.stringWidth` within 0.01pt (computed in Python and compared with the page's result). **v6:** the same in Times-Italic and Times-Bold, for "Neckmap" and for the key · scale title of all 17 keys × 19 scales; the four width tables equal the arrays generated from `reportlab.pdfbase._fontdata` exactly; `selfTest` (§7c) raises no assertion.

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

**Visual design v6 (Luthier)**

Unless a test says otherwise, v6 tests run in Chromium from the D15 defaults with `localStorage` cleared, in Light and in Dark (set with the theme toggle). "The v5.1 build" is commit `05efa39`.

112. **Tokens.** The computed values of every §7c token on `document.documentElement` equal the table in Light and Dark (colours compared as RGBA; `--chevron` and `--grain` as data URIs whose decoded SVG holds the listed stroke or speck colour). A script recomputes every ratio in the table from the hex values, including the "glass worst" and "grain worst" composites. It composites in floating point (no rounding to 8-bit channels) and compares to 2 decimals; each ratio is at or above its listed value. (Rounding the composite to integer channels first gives values up to 0.02 lower, e.g. muted on the light glass 4.96 and the control rule 3.03. The floors that must hold either way are muted ≥ 4.95 and control rules ≥ 3.0.) `--header-glass` alpha is .92 in both themes. The marker tokens equal §7. **v6.2 (AC156):** the marker tokens and `--chip-edge` equal §7e; every ratio in §7e's tables is recomputed and is at or above its listed value.
     - **Pegs (user: "Stay dark").** In Dark, `--peg-bg` is `#2e231a`, `--peg-bg-hover` `#3a2d22` and `--peg-text` `#efe5d6`; each `select.peg` computes that fill and text colour (and the hover fill under `:hover`). Peg text on the peg is ≥ 12.29:1 and on the hover fill ≥ 10.67:1; light pegs equal the §7c table (14.04 / 10.53). A keyboard-focused peg shows the 3px `--focus` outline at a 2px offset, and the ring is ≥ 3:1 against the card (8.22 dark, 6.77 light) and, in dark, against the peg (7.04). The peg-against-card ratio (1.17 in dark) is recorded, not required (§7c "Pegs").
113. **Grain.**
     - `body`'s computed `background-image` has **two** layers: first a `url("data:image/svg+xml…")` that contains `feTurbulence`, then the `radial-gradient`. `background-color` is `--bg`. `background-attachment` is `scroll` for both layers, and `background-size` is `180px 180px, 100% 900px` (§7c).
     - `document.querySelector('feTurbulence')` is null, and no element or pseudo-element has `position: fixed` with a grain background.
     - Drawing the grain tile onto a canvas (as an `Image` from the data URI) gives a maximum alpha ≤ .05 × 255 + 1 in Light and ≤ .09 × 255 + 1 in Dark, and the alpha is not constant (the grain exists). If the canvas readback is unavailable (a tainted canvas, or the engine can't draw a filtered SVG image), the test may use only the screenshot check below (critic, v6).
     - At 1440×900, the bare page left of the 1240px column (a screenshot of x 16–96, y 200–700) has every pixel within the grain bound: no channel more than 0.05 × 255 + 2 below `--bg` in Light (the glow is lighter than `--bg`), and none more than 0.09 × 255 + 2 above `--bg-glow` in Dark (in dark, the grain's worst case is over the glow), and its pixels are not all equal.
     - Performance (recorded, not pass/fail): scrolling 1000px at 390×844 with the card expanded, in a Chromium trace, shows no repaint of the page background per scroll frame. The builder records what the trace shows in §16.
114. **Type.**
     - Computed `font-family` starts with `"Iowan Old Style"` for `.brand-text`, `.tagline`, `#presetSelect`, `#keySelect`, `#scaleSelect`, `.st-line1`, `#summaryText`, `.panel-head h2` and `.footer`; `font-style` is `italic` for the brand, tagline, panel heading and footer. It does **not** start with a serif for `body`, `select.peg`, the tab spans, `.st-line2`, `#exportPdf` and the board's `<text>` elements.
     - The three selects are 18px; `.st-line1` 17px; the footer 15px.
     - Every `.field > label`, `.field > legend` (not visually hidden), `.strip-title` and `#exportPdf` is 13px, weight ≥ 700, `text-transform: uppercase`, letter-spacing 2.08px (±0.1), colour `--muted`.
     - No `@font-face` rule and no font URL appear in the source.
115. **Fields.** `#presetSelect`, `#keySelect` and `#scaleSelect` compute to: transparent background colour, a background image (the chevron), top/left/right border widths 0, bottom border 1.5px (or 1px where Chromium rounds) `solid` in `--control-border`, `border-radius` 0, `padding-left` 0, height ≥ 44px. Focused with the keyboard, each shows a 3px `--focus` outline. Each `select.peg` still has `border-radius` 10px and a `--peg-bg` fill.
116. **Tabs.** For the Labels, Spelling and Theme groups (Theme in the header at 1440×900, in the card at 390×844, in the bar at 844×390):
     - `.seg-opts` has a transparent background, `border-radius` 0 and the box-shadow `inset 0 -1px 0` `--control-border`.
     - The checked tab's span: transparent background, colour `--text`, box-shadow `inset 0 -3px 0` `--accent`. Each unchecked span: colour `--muted`, no underline.
     - Every tab is ≥ 44×44. Arrow keys move the selection as before; the focused tab shows a 3px `--focus` outline.
     - The underline is ≥ 3:1 against the surface it sits on, in both themes (6.77 / 8.22 on the card; glass worst 5.29 / 7.15 in the header).
117. **Toggle and summary.** At 360×640 and 390×844, `#settingsToggle` is exactly 44px tall, with a transparent background, `backdrop-filter: none`, `border-radius` 0, no top/left/right border and a 1.5px `--control-border` bottom border. At 844×390 and 640×360, `#summaryBtn` matches the same rules and is exactly 44px tall. AC64 and AC66 still pass, and the toggle is ≥ 185px wide at 360×640.
118. **Header.**
     - At 390×844 and 1440×900 the header's computed `border-bottom` is `3px double` in `--border`, `position: sticky`, and AC47–AC49 pass.
     - `header.offsetHeight` is **63** at 360×640, 390×664, 390×750 and 390×844 (as in v5.1), and 63 at 1440×900 and 768×1024.
     - At 844×390 and 640×360 the header is 44px with no bottom border, and AC50 passes.
119. **Cards and chips.** `.controls`, `.board-card` (except on short landscape, where it has no box) and the short-landscape panel have `border-radius` 4px and a 1px `--border` border. `.controls` and `.board-card` have `box-shadow: none`; the open panel has `--shadow`. Every `.chip-dot` has `background-image: none` and `box-shadow: none`; root chips have a 2px `#ede9fe` border and `border-radius` ≤ 25% of their width; other chips are circles. AC38 still passes. **v6.2 (AC156):** the border is `#f6dfc0` and AC149 replaces AC38.
120. **Export button.**
     - Its accessible name is "Export PDF", its visible text "PDF", its icon `aria-hidden`. It is ≥ 44×44 and ≤ 96px wide. Computed: transparent background, border width 0, no box-shadow, 13px upper case, colour `--muted`.
     - At 1440×900, 768×1024, 360×640 and 390×844 (card collapsed and expanded) it is inside `.board-card` and not inside `#controls`; its top is ≥ `#boardWrap`'s bottom; its right edge is within 1px of `.strip-row`'s right edge.
     - At 1440×900 its vertical centre is within 4px of the strip's. At 390×844 its top is within 16px of the strip row's top (3px rule + 10px padding: it sits on the title line).
     - At 768×1024 and 360×640 with Diminished (W-H) (8 chips), its rect overlaps no `.chip` and no `.strip-title`.
     - At 844×390 and 640×360 it is the last control in `#controls`, is not displayed while the panel is closed, and with the panel open it is visible and reached by Tab. After resizing 844×390 → 1440×900 it is back in `.strip-row`, followed by `#exportStatus`, and the theme field is back in the header, with no console error (critic, v6). At 390×844, after resizing to 1440×900 and back, the theme field is the last child of `#controls`. With `#exportPdf` focused at 1440×900, resizing to 844×390 (panel closed) puts focus on `#summaryBtn`. With the "Download PDF" link focused at 1440×900, resizing to 390×844 keeps focus on that link.
     - Tab order at 1440×900: …the selects and tabs in the card, then the pegs, then `#exportPdf`.
121. **PDF in the new look (D68).** AC84–AC97 pass with their v6 notes (AC83 is replaced by AC120; AC86, AC92, AC93 and AC97 as amended). **Deterministic bytes:** `buildPdf(app.state, { date: new Date(2026, 11, 18, 9, 30), paper })` for the defaults gives the same bytes on two calls, at 390×844 and 1440×900, in Light and Dark (AC91); the bytes differ from v5.1's. **Reference hashes:** the builder computes the byte size and SHA-256 of the Letter and A4 files at build time and records them in §16; later builds compare against those values until the PDF is changed on purpose. **v6.2 (AC156):** the v6.1 hashes (§17) no longer apply; v6.2's are recorded in §18. **Fonts:** every page's `/Resources /Font` dictionary holds exactly `/F1`–`/F4` (Helvetica, Helvetica-Bold, Times-Italic, Times-Bold), as AC86. The file is still ≤ 150 KB and two pages with the §7a layout: the same text positions as v5.1 apart from the two font changes on each header (checked with `pdftotext -bbox` against the v5.1 file: every word except "Neckmap", page 1's title and page 2's subtitle, which follows the brand's new width, starts within 0.5pt of its v5.1 position). The AC96 `NotAllowedError` path shows `#exportStatus` with the "Download PDF" link right under the button at 1440×900 and 390×844, and inside the open panel at 844×390; clicking it fires one download.
122. **Board and fit unchanged.**
     - At 1440×900, 768×1024, 390×844 and 844×390 with the defaults, `#boardSvg`'s `outerHTML` equals the v5.1 build's, byte for byte.
     - AC70–AC72 pass with the same values (m 28 at 390×664; 32 at 390×750 and 430×740; 24 and scrolling at 375×548), and m is 27 at 360×640 as in v5.1. AC9 and AC50 pass.
     - AC43 passes, with the theme change now going to the new tokens.
123. **Contrast and axe.**
     - axe-core reports no serious or critical violations at 1440×900, 768×1024, 390×844 (card collapsed and expanded), 844×390 and 640×360 (panel open), Light and Dark.
     - A script walks every visible text node, finds its effective background (the first opaque ancestor background; for text in the sticky header, the §7c "glass worst" composite; for text on the page, the "grain worst" value, which in dark is over `--bg-glow`: text 11.35, muted 5.73, control rule 3.45) and finds ≥ 4.5:1 everywhere (marker labels per AC11).
     - Each select's and toggle's bottom rule, each tab underline and the focus ring are ≥ 3:1 against that same background.
124. **Targets and text size.** AC10 passes at every §7c test size, including the open panel at 640×360 and the moved Export button. Every `<select>` computes ≥ 16px (18px for the three main selects).
125. **Motion.** Under `prefers-reduced-motion: reduce`, the tab spans, selects, toggle and Export button compute `transition-duration: 0s`; AC14 and AC46 pass.
126. **No headline, nothing else changed.** No new heading or text block sits between the header and the board: the only `h1` is the brand and the only `h2` is the panel's "Settings". The DOM order of the controls in `#controls` is unchanged apart from Export PDF leaving it (and, in portrait, the theme field ending it). AC1–AC50 (with the v6 notes on AC10, AC11, AC33, AC39) and AC64–AC97 (with the v6 notes on AC86, AC92, AC93, AC97) pass.
127. **Process.** Before (v5.1 build) and after Playwright screenshots at 360×640, 390×844 (card collapsed and expanded), 844×390 (panel open), 640×360, 768×1024 and 1440×900, Light and Dark, saved as `docs/screenshots/v6-compare-*.png`, plus a close crop of the strip row with the Export button at 1440×900 and 390×844, plus `pdftoppm -r 100` renders of both PDF pages, Letter and A4, before (v5.1) and after, saved as `docs/screenshots/v6-pdf-*.png`.
128. **iPhone check (manual, user).** On a real iPhone in Safari: the brand and select values render in Iowan Old Style; the grain is visible but faint and scrolling stays smooth; the select pickers still open natively; the underlined fields and text tabs are easy to hit; "PDF" under the board (one scroll down in portrait) opens the share sheet, and "Save to Files" works as in AC110; the saved file shows the off-white page, brown text, brass captions and Times-Italic "Neckmap" in Files; in Dark the pegs are dark espresso with light letters and easy to read.

**v6.1: soft depth and text that fits (D69–D75, §7d)**

"The five sizes" below are CLAUDE.md's: 360×640, 390×844, 844×390, 768×1024 and 1440×900, each in Light and Dark. "Stress state": key C#, Melodic minor (ascending), preset Open G sus4 (DGDGCD) (option text "Open G sus4 (DGDGCD) — D G D G C D"; summary "C# · Melodic minor (ascending) · Open G sus4 (DGDGCD)"). "Defaults": Standard, A, Minor pentatonic.

129. **Tokens.** The computed values of every §7d token equal the table in Light and Dark; the marker tokens (`--dome-hi`, `--dome-lo`, `--marker-rim`, `--marker-shadow`) are equal in both. A static check finds no hex or `rgb(a)` literal in the stylesheet outside the token declarations, and none in the marker `<defs>` or slots (their colours come through `var()`).
130. **Marker markup.**
     - `<defs>` holds `radialGradient#dome-c` and `#dome-r` with exactly the §7d attributes and stops (offset, opacity, `stop-color` computing to the token), and `filter#drop` with one `feDropShadow` (`dx 0`, `dy 1.2`, `stdDeviation 1`, `userSpaceOnUse`, region ≤ 3px beyond the marker at the sides and top and ≤ 5px below). No `#gloss-c` or `#gloss-r` exists.
     - Each of the 96 slots: `.mk-c` (computed `filter` `url("#drop")`) holds `.mk-shadow` (computed `display: none`), `.mk-note`, a circle filled `url(#dome-c)` and `.mk-rim` with `r` = half − 1.2; `.mk-r` (the same filter) holds `.mk-root`, a rect filled `url(#dome-r)` and `.mk-ring`, in that order; `.mk-text` is outside both groups.
     - With `marker-lite` added to `<html>`, `.mk-c` and `.mk-r` compute `filter: none` and every visible `.mk-shadow` is displayed; nothing in the SVG is rebuilt (AC43's observer records nothing); AC131 passes unchanged. The shipped build has `MARKER_LITE` as recorded in the build notes.
     - AC38, AC41, AC42 and AC43 (a theme change mutates nothing in the SVG) pass.
131. **Marker label contrast (replaces AC40's method).** For every visible marker at the defaults and the stress state, in every label mode, at 390×844 and 1440×900: take the label's `getBBox()`, sample a 21×11 grid over it, evaluate the marker's dome gradient at each point (objectBoundingBox, linear interpolation between stops, padded beyond the last stop), composite the stop colour at that alpha over the base fill, add the rim where the point is within 0.5px of its radius, and compute contrast with the label colour. Minimum ≥ 4.5 for mint and violet; the root's white alpha over any label is 0; the mint's black alpha ≤ .22. **v6.2 (AC156):** "mint" and "violet" read as the note and root colours of §7e; expected minima: note ≥ 5.29 (bound; about 6.80 as measured in v6.1), root ≥ 7.38, note chip ≥ 5.81 (about 8.60), root chip ≥ 7.38. **Chips too:** for every `.chip-dot`, the same sampling over the label's `Range` box, evaluating the two CSS radial gradients (centre, explicit or farthest-corner size, stops) over the padding box; ≥ 4.5 for note and root chips, and the root chip's white alpha over its label is 0.
132. **Chrome, computed.** In both themes:
     - Each `.sel`: background colour `--well-bg`, the chevron image, `box-shadow` `--well-shadow`, radius `6px 6px 2px 2px`, bottom border 1.5px (or 1px) `--control-border`, no other border, height ≥ 44px.
     - Each `.seg-opts`: background `--tray-bg`, radius 8px, `box-shadow` `--tray-shadow`, padding 0 (D-B52). The checked span: colour `--on-accent`, `background-image` the three-stop gradient (`--key-top` 0%, `--accent` 55%, `--key-bottom` 100%), `box-shadow` `--key-shadow`, radius 6px. Unchecked spans: transparent, `--muted`, no box-shadow.
     - `#exportPdf`, `#settingsToggle` (portrait), `#summaryBtn` (short): 1px `--border` border, the `--plate-top` → `--plate-bottom` gradient, `box-shadow` `--plate-shadow`, colour `--text`, radius 6 / 8 / 8px. While pressed (Playwright `mouse.down`), `box-shadow` is `--plate-pressed`.
     - `select.peg`: `background-image` `--peg-sheen`, `box-shadow` `--peg-shadow`, radius 10px, `--peg-bg`.
     - `.chip-dot`: two radial gradients over the base colour as §7d and `box-shadow` `--chip-shadow`; root chips keep the 2px `--root-ring` border and radius ≤ 25%.
     - `.controls` and `.board-card` still have `box-shadow: none` (cards stay flat).
133. **Chrome contrast at the worst point.** For text on a gradient (tab key, plates, pegs, wells, chips as AC131), a script takes the text's line box, evaluates the background (gradient stops from the tokens, plus any inset shadow modelled as its colour at full alpha over its offset + blur band) at the top and bottom rows of the line box and at the gradient's extremes that the line box covers, and finds ≥ 4.5:1 for each. Expected minima: key 5.08 (light) / 5.44 (dark); plates 14.04 / 12.48; pegs 10.76 / 9.33 (hover 7.99 / 8.06); wells 14.45 / 13.70; tray `--muted` 6.01 / 6.96 on the card, 5.45 / 6.59 over glass worst. The well rule ≥ 3:1 against the well; the key at each of its three stops ≥ 3:1 against the tray over the card and over glass worst (lowest expected 4.34); the focus ring ≥ 3:1 against the tray. AC123's walk and axe pass.
134. **Motion.** Under `prefers-reduced-motion: reduce`, plates, tab spans, pegs and `.sel` compute `transition-duration: 0s`, and a pressed plate computes `transform: none`. Without it, a pressed plate computes `translateY(1px)`. AC14 passes.
135. **No ellipsis.** At the five sizes (portrait also with the card expanded; short with the panel open), no element in the document computes `text-overflow: ellipsis`, and the string `ellipsis` does not appear in `index.html`.
136. **Nothing overflows.** At the five sizes, both themes, for the defaults and the stress state (also with ♭ spelling and a custom tuning showing "Custom"): every fit target, every tab span, `#exportPdf`, every peg and every `.field > label` has `scrollWidth ≤ clientWidth` and `scrollHeight ≤ clientHeight + 1`, and its text is not clipped by any ancestor (its `Range.getBoundingClientRect()` lies inside each `overflow: hidden` ancestor's box).
137. **Shrink, then wrap.** For each displayed fit target, at the five sizes, defaults and stress state:
     - computed `font-size` is between 13px and its §7d max, in 0.5px steps;
     - if it is on one line and below max, it fits on one line and is within 1px of the largest 0.5px step that fits (the same text at size + 1.5px `nowrap` overflows, measured with a `Range` on a hidden clone of the same width); the routine does not step up (§7d);
     - it is on two or more lines (line count from `Range.getClientRects()` tops) only when its size is 13px and its text at 14px `nowrap` overflows (a target goes to the 13px wrap straight from at most 1px above its largest fitting size, §7d step 6, so a text that fits on one line at 14px never wraps);
     - it is on at most two lines at the five sizes;
     - at 1440×900 with the defaults every target is at its max size and on one line; at 360×640 portrait with the defaults `#stLine1` is on one line;
     - at 360×640 with the stress state, `#presetVal` shows the full text "Open G sus4 (DGDGCD) — D G D G C D" (its `textContent` equals the option text) and the screenshot shows no "…".
138. **Select overlays.**
     - Each of `#presetSelect`, `#keySelect`, `#scaleSelect` is inside a `.sel` with one `.sel-val[aria-hidden="true"]` before it; its computed `font-size` is 18px (≥ 16px), `color` and `-webkit-text-fill-color` are transparent; its rect equals the `.sel` rect (±1px); `document.elementFromPoint` at the `.sel` centre and at 4px inside each corner returns the select.
     - After each change by keyboard (focus, Arrow Down) and by `selectOption`, the `.sel-val` text equals `select.selectedOptions[0].textContent`, and the app state changes as before (AC1–AC50 behaviour).
     - Its `border-radius` equals `.sel`'s (`6px 6px 2px 2px`). Focused with the keyboard, it shows the 3px `--focus` outline around the whole field.
     - With `forcedColors: 'active'` emulated, each `.sel-val` computes `display: none` and the select's text colour is not transparent. The label `for` still names the select; axe finds no violation; each select's accessible name is unchanged.
139. **Fit and the board.**
     - At 360×640 and 390×844 (portrait, card collapsed) with the defaults, `header.offsetHeight` is 63 and AC70–AC72 give their v6 values.
     - At 360×640 with the stress state, if `#stLine1` wraps, the header grows by its extra line (≤ 18px), `#settingsToggle` is ≥ 44px and fully shows both lines, and the board still fits the visible height (AC70's check with the measured header) or uses the 24px floor and scrolls (D34).
     - Stability: after a change, within 500ms the app performs at most two `render()` calls (a counter hook), the second does zero fit writes (`app.fitStats`), and the board's geometry key and every target's inline style are the same after the second as after the first.
     - Switching back to the defaults restores the 63px header and the v6 board size.
140. **Fit routine.** `fitText` makes at most 5 layout reads per call (`app.fitStats.reads ≤ 5`) whatever the number of targets; a call with nothing changed makes 1 read and 0 writes. Two `render()` calls in a row give identical inline `font-size` and `white-space` on every target. A width change of the viewport (e.g. 390 → 360) re-fits; a height-only change does not touch the targets. Resizing a single target's parent box (e.g. opening the short-landscape panel) re-fits that target; the observer schedules no render when no observed width changed.
141. **PDF structure.**
     - pypdf opens it with `strict=True` and no warnings; two pages; AC85's byte checks hold; the trailer is `/Size 16`; Info is object 11.
     - Every page's `/Resources` has `/Font` (AC86) and `/XObject << /MkN 14 0 R /MkR 15 0 R >>`. Each is a Form XObject with `/BBox [-1 -1 1 1]` whose `/Resources /Shading /Sh` is a `/ShadingType 3` dictionary with the §7d `/Coords`, `/Extend [true true]`, a `/FunctionType 3` function with the §7d `/Bounds` and three `/FunctionType 2` functions whose `/C0`/`/C1` are the §7d INK colours (**v6.2:** §7e's).
     - No `/Filter`, `/ExtGState`, `/SMask`, `/ca`, `/CA` or `/Group` appears anywhere.
     - Every `/NmNote` sequence holds exactly one `/MkN Do` and one `S` with `#047857` (**v6.2:** `#7a4e12`, `0.48 0.31 0.07 RG`); every `/NmRoot` exactly one `/MkR Do`; no `rg` in them other than the label colour. AC88's counts and AC93's palette check pass (the content streams' `rg`/`RG` colours are unchanged apart from the marker fills that moved into the shadings).
142. **PDF determinism and size.** `buildPdf(app.state, { date: new Date(2026, 11, 18, 9, 30), paper })` gives identical bytes on two calls, at 390×844 and 1440×900, Light and Dark. Defaults: Letter ≤ **103,045** bytes, A4 ≤ **107,458** bytes (v6 + 25%); the bytes differ from v6's. Diminished (W-H) is ≤ 150 KB and AC94 (≤ 150ms) holds. The builder records the new sizes and SHA-256 hashes in the build notes.
143. **PDF looks and prints right.**
     - `pdftoppm -r 100` renders both pages without errors. AC92 holds, except that the note-marker probe moves to the point 0.75 × radius right of centre on the marker's horizontal centre line (clear of the label), which is within 10 per channel of `#6ee7b7` (**v6.2:** `#e3b55f`); the root probe stays as AC92 (**v6.2:** within 10 of `#9e2a3a`).
     - A pixel at 0.5 × radius left and 0.5 × radius above centre of the note marker at string 6 fret 8 is lighter than its right-edge probe in every channel (the highlight shows).
     - **Luma check (static):** for every `/C0` and `/C1` colour in the two shadings, luma = .299R + .587G + .114B (0–255); the lightest root colour is at least 20 levels darker than the darkest note colour (expected 122 against 148; **v6.2:** 105.2 against 144.1).
     - Rendered with `pdftoppm -gray -r 100`, every root probe is at least 40 grey levels darker than every note probe on page 1, and the lightest pixel inside any root marker (outside its label) is at least 20 levels darker than the darkest pixel inside any note marker (outside its label and edge stroke).
     - Label clearance (§7d) holds for every root label on both pages for the defaults and for Diminished (W-H) in Notes and Intervals; the script parses each `/NmRoot` sequence's `cm` and label `Tm` and uses the width tables.
     - `pdftotext -bbox` of both pages matches v6's word for word, every word within 0.5pt.
144. **Regression.** All existing suites pass: v2 (`ac.js`), v3–v6 (`ac3`–`ac6`) and the axe runs, with these amendments only: AC40 → AC131; AC123/AC125: checked-tab text is tested against the three key stops, `.sel-val` replaces the transparent select text, the field rule is read from `.sel`, tab-underline and toggle/summary bottom-rule checks are retired (D69), and a hover check is added (the checked tab keeps `--on-accent` on hover); AC82: line 2 shrinks instead of ellipsizing, stays on one line for that tuning, and the toggle's height is unchanged; AC114's serif check moves from the three selects to `.sel-val`, and its size check for those, `.st-line1` and the summary becomes AC137's range; AC115 → AC132 (wells); AC116 → AC132 (tray and key; arrow keys, 44×44 and focus as before); AC117: the toggle and summary are plates, ≥ 44px tall (exactly 44 at the defaults), toggle ≥ 185px wide at 360×640; AC118: 63px at the defaults; AC119's chip part → AC132; AC120: background, border, shadow and colour per AC132 (place, size ≤ 96px wide, order and focus as before); AC121: new reference hashes; AC122: `#layer-board`'s `outerHTML` equals v6's (only `<defs>` and the slots change); AC92 note probe per AC143. **v6.2 (AC156):** AC122's comparison becomes `#boardSvg` against v6.1 (AC150).
145. **Process.** Before (v6) and after Playwright screenshots at the five sizes (portrait also expanded, short with the panel open), Light and Dark, as `docs/screenshots/v6.1-compare-*.png`; close crops of markers (mint and root, both label modes), a tab group, a field and the plates at 1440×900 and 390×844; the stress state at 360×640 and 844×390; `pdftoppm -r 100` renders of both PDF pages, colour and `-gray`, before and after, as `docs/screenshots/v6.1-pdf-*.png`.
146. **iPhone check (manual, user).** In Safari: tapping each field opens the native picker with no page zoom; long values shrink, then wrap, with no "…"; the markers and chips look domed but labels are crisp; changing key or scale animates smoothly with the drop shadow (if not, the builder sets `MARKER_LITE`, §7d); the brass selected tab and the plates read as buttons; pressing a plate gives a visible press; the shaded PDF looks right in Files and prints acceptably in greyscale. **Root edges in the PDF:** roots are drawn by a shading clipped to the rounded square with no stroke, and some viewers do not anti-alias clip edges, so they can look slightly jagged on screen at low zoom (print is unaffected). Check them in Files and Preview at 100%. If they are visibly jagged, the builder adds a 0.5pt stroke of the same path in `root` `#7c3aed` (already a palette colour) after the form, and records it in the build notes. **v6.2 (AC156):** the stroke colour would be `#9e2a3a`.
147. **Header heights as v6.** With the defaults, both themes: `header.offsetHeight` is 63 at 360×640, 390×844, 768×1024 and 1440×900, and 44 at 844×390 and 640×360 (AC118's values). Each `.seg-opts` computes `padding: 0`, and every tab span is exactly 44px tall, in the wide header, the portrait card and the short bar.

**v6.2: warm marker colours (D76–D81, §7e)**

Unless a test says otherwise, v6.2 tests run in Chromium from `file://` with `localStorage` cleared, at the five sizes (360×640, 390×844, 844×390, 768×1024, 1440×900), in Light and Dark. "Defaults" and "stress state" are as in the v6.1 ACs. "The v6.1 build" is commit `d6865d0` (`git show d6865d0:index.html`); its baselines are captured before any edit (AC150).

148. **Tokens and leftovers.**
     - The computed values of `--note-bg`, `--note-text`, `--note-ring`, `--root-bg`, `--root-text`, `--root-ring` and `--root-glow` on `document.documentElement` equal §7e in Light and in Dark (compared as RGBA), and are equal between the two themes. `--chip-edge` is `#7a4e12` in both themes, and the `[data-theme="dark"]` block declares no `--chip-edge`. The ten neutral §7d marker tokens listed in §7e are unchanged from v6.1.
     - A case-insensitive static search of `index.html` finds none of `#6ee7b7`, `#052e1f`, `#7c3aed`, `#ede9fe`, `#a78bfa`, `#047857`, `#aff2d7`, `#7ae9bd`, `#56b48f`, `#9058f0`, `#5d2cb2`, `rgba(5,46,31` (with or without spaces), and no match of the regular expression `\b(mint|violet|aurora)\b` (case-insensitive, word boundaries, so words that merely contain those letters don't count).
     - AC129's static check still passes: no colour literal in the stylesheet outside the token blocks.
149. **Computed marker colours (replaces AC38).** In both themes, at the defaults and the stress state:
     - every displayed non-root `.mk-note` computes `fill` `rgb(227, 181, 95)` and `stroke` `rgba(42, 29, 20, 0.35)` at 1px; its `.mk-text` fill is `rgb(42, 29, 20)`;
     - every displayed root `.mk-root` computes `fill` `rgb(158, 42, 58)`; its `.mk-ring` computes `stroke` `rgb(246, 223, 192)` at 2px and is painted after the `.mk-root`; its `.mk-text` fill is white;
     - `#glow`'s `feFlood` computes `flood-color` `rgb(224, 122, 122)` with `flood-opacity` .6;
     - every `.chip-dot` has base colour `--note-bg` (`--root-bg` for `.chip.root`), text colour `--note-text` (`--root-text`), a 1px `--chip-edge` border on note chips and a 2px `#f6dfc0` border on root chips;
     - the header logo's circle computes `fill` `rgb(227, 181, 95)` and its small rect `fill` `rgb(158, 42, 58)` and `stroke` `rgb(246, 223, 192)`, read through `var()` (its `style` attribute names the tokens; no `fill`/`stroke` hex on those two elements). The logo's wood, nut, wires and strings keep their v6 attributes.
     - AC12 (shapes, as amended) and AC41 (glow geometry, ring painted after the glow) pass.
150. **Board markup unchanged.** At 1440×900, 768×1024, 390×844 and 844×390, defaults and stress state, Light: `#boardSvg`'s `outerHTML` equals the v6.1 build's, byte for byte (marker colours live only in CSS). **Baseline:** the v6.1 build is `git show d6865d0:index.html`; before editing `index.html` the builder saves that file to the scratchpad and captures from it the `#boardSvg` `outerHTML` at these sizes and states, and the v6.1 PDFs for AC155. A theme change Light → Dark records zero mutations in the SVG (AC43), and AC70–AC72 and AC139 give their v6.1 values.
151. **Label contrast (AC131 rerun).** AC131's sampling, with the v6.2 colours, at the defaults and the stress state in all three label modes at 390×844 and 1440×900, and over every `.chip-dot`: every marker and chip label is ≥ 4.5:1. Expected minima (§7e): note markers ≥ 5.29 (bound; about 6.80 in practice), root markers ≥ 7.38, note chips ≥ 5.81 (about 8.60), root chips ≥ 7.38. The white alpha over any root label (marker or chip) is 0; the black alpha over any note label is ≤ .22 (markers) and ≤ .18 (chips). The build notes record the measured minima.
152. **Shapes against their backgrounds.** A script recomputes every row of §7e's "Shapes" table from the hex values (composites in floating point) and finds each at or above its listed value; in particular:
     - the root ring `#f6dfc0` is ≥ 3:1 against every wood colour, the open-column composites included (expected ≥ 5.76), and the note fill is ≥ 3:1 against the same set (expected ≥ 3.91);
     - in Light the note chip's edge is ≥ 3:1 against `--surface` (6.77); in Dark the edge (2.49) is recorded as decorative, the note chip's fill at its darkest point next to the border (brass + 18% black) is ≥ 3:1 against `--surface` (6.35), and the root chip's ring is ≥ 3:1 against it (13.82);
     - in the PDF the note edge `#7a4e12` is ≥ 3:1 against the face and the page (6.16 / 6.77), and the root fill is ≥ 3:1 against both (6.34 / 6.96).
     - The root fill against the wood (1.01–2.17) is recorded, not required (D80). In the rendered board at 390×844 and 1440×900, in every slot `.mk-ring` is the last shape element in `.mk-r` and `.mk-r` is followed only by `.mk-text` in its `.mk` (so nothing but the label paints over the ring); every displayed root's `.mk-ring` computes `stroke-width` 2px, `stroke-opacity` 1 and `stroke` `rgb(246, 223, 192)`, and no `.mk-ring` carries a `filter`.
153. **Root vs note without hue.** The contrast between `--note-bg` and `--root-bg` is ≥ 3:1 (expected 3.88), and ≥ 3:1 after each of the Machado (2009) full-severity protanopia, deuteranopia and tritanopia matrices (expected 4.58, 3.55, 3.84). A `pdftoppm -gray` render of page 1 shows roots darker than notes as in AC143. Shapes per AC12.
154. **Inlays stay inlays.** A script computes CIEDE2000 between `--note-bg` and each pearl stop (`#fffdf6`, `#e7dfcf`, `#b9ae9a`) composited at .92 over each wood colour of §7e (open-column composites included), and between `INK.note` and `INK.inlay` `#d3c4ad`: every value is ≥ 15 (expected ≥ 16.7 on screen, 15.2 in the PDF). On the rendered boards at 1440×900, 390×844 and 844×390, every inlay circle's radius is less than the marker radius − 2px, and no inlay centre lies on a string line. The before/after crop (AC157) shows frets 3–12 with markers next to inlays and over wound strings.
155. **PDF in brass and garnet.**
     - The `INK` values are §7e's. Every `rg`/`RG` colour in both content streams is a §7c "PDF paper" colour with §7e's note and root; none of `#6ee7b7`, `#047857`, `#052e1f`, `#7c3aed` (nor the five v6.1 stops) appears anywhere in the file, as `pdfRgb` numbers.
     - Objects 12 and 13 hold exactly §7e's stops in `/C0`/`/C1` (through `pdfNum`), with §7d's `/Coords`, `/Bounds`, `/Extend` and function types unchanged. Every `/NmNote` sequence has one `/MkN Do` and one `0.48 0.31 0.07 RG … S`; every `/NmRoot` has one `/MkR Do`; the label colours are `#2a1d14` (notes) and white (roots).
     - **Luma rule (static):** over every `/C0` and `/C1` in the two shadings, the lightest root colour is ≥ 20 luma levels (.299R + .587G + .114B, 0–255) darker than the darkest note colour (expected 105.2 against 144.1).
     - **Rendered:** AC92 and AC143 pass with the v6.2 probe colours (root probe within 10 per channel of `#9e2a3a`, note probe of `#e3b55f`); the highlight probe is lighter than the edge probe in every channel; with `pdftoppm -gray -r 100`, every root probe is ≥ 40 levels darker than every note probe, and the lightest root pixel (outside its label) is ≥ 20 levels darker than the darkest note pixel (outside its label and edge).
     - Label clearance (§7d) holds for every root label on both pages for the defaults and Diminished (W-H) in Notes and Intervals (expected smallest 0.368, unchanged).
     - `pdftotext -bbox` of both pages matches v6.1's word for word, every word within 0.5pt. **Baseline:** Letter and A4 files for the defaults and Diminished (W-H) built with `buildPdf` from `git show d6865d0:index.html` (the fixed date above), captured before any edit; their sizes and hashes must equal §17's. Structure as AC141 (trailer `/Size 16`, no `/Filter`, `/ExtGState`, `/SMask`, `/ca`, `/CA`, `/Group`).
     - **Determinism and size:** identical bytes on two calls, at 390×844 and 1440×900, Light and Dark; the bytes differ from v6.1's; defaults Letter ≤ 103,045 and A4 ≤ 107,458 bytes; Diminished (W-H) ≤ 150 KB; AC94 holds. The builder records the new sizes and SHA-256 hashes in §18 (they replace §17's as AC121's reference).
156. **Amended ACs (listed here so the suites can be updated in one place).** These ACs named the old colours; each keeps its method and takes the §7e values, as noted in place:
     - **AC11:** the marker text pairs are brass/`#2a1d14` and garnet/white.
     - **AC12:** ring `#f6dfc0`.
     - **AC38:** replaced by AC149.
     - **AC39 / AC112:** the marker tokens and `--chip-edge` are checked against §7e.
     - **AC92:** root and note probes `#9e2a3a` and `#e3b55f` (the AC143 note-probe position stays).
     - **AC93:** the old marker colours join the banned list.
     - **AC119:** root-chip border `#f6dfc0` (its other chip checks were already moved to AC132).
     - **AC121:** the reference hashes become §18's.
     - **AC122 (as amended by AC144):** the comparison is `#boardSvg` against v6.1 (AC150).
     - **AC131:** values as AC151.
     - **AC141:** note edge `#7a4e12`; shading colours per §7e.
     - **AC142:** new sizes and hashes; caps unchanged.
     - **AC143:** probe colours and luma expectations per AC155.
     - **AC146:** the optional anti-aliasing stroke is in `#9e2a3a`.
     - Not amended, because they do not name marker colours: AC40 (already retired), AC129, AC130, AC132–AC140, AC147.
157. **Regression and process.**
     - All existing suites pass with only the AC156 amendments: v2 (`ac.js`), v3–v6 (`ac3`–`ac6`), v6.1 (`ac61.js`, `hov61.js`) and the axe runs (`axe5.js`, `axe6.js`, including forced colours). They live in `/tmp/claude-0/s/924926543015/scratchpad/`. **Builder work, before running them** (keep the v6.1 copies as `*.v61.js`):
       - `ac.js` (AC11, AC12): marker text pairs brass/`#2a1d14` and garnet/white; ring `#f6dfc0`.
       - `ac3.js` (AC38, AC39): AC38 → AC149's colours; AC39's marker tokens and `--chip-edge` from §7e (no dark chip-edge override).
       - `ac5.js` (AC92, AC93): probe colours `#9e2a3a` / `#e3b55f`; the old marker colours join AC93's banned list; the new palette.
       - `ac6.js` (AC112, AC119, AC121, AC122): §7e marker tokens; root-chip border `#f6dfc0`; reference hashes from §18; `#boardSvg` compared with the `d6865d0` baseline.
       - `ac61.js` (AC131, AC141, AC142, AC143): expected minima per AC151; note edge `0.48 0.31 0.07 RG`; §7e shading stops; new size and hash records; probe colours and luma 105.2 vs 144.1.
       - `hov61.js`, `axe5.js`, `axe6.js`: no colour assertions expected; run as they are, and fix only if one names an old colour.
       - A new `ac62.js` for AC148–AC155.
       - If any suite is missing, the builder rebuilds the checks it needs from the ACs as written, and says so in §18. AC35's known `file://` reload flake (§16) is rerun, not ignored. No console errors; no network requests.
     - axe-core reports no serious or critical violations at the five sizes, Light and Dark (card collapsed and expanded in portrait, panel open in short landscape).
     - **Screenshots.** Before (the v6.1 build) and after Playwright screenshots at the five sizes, Light and Dark (portrait also with the card expanded, short landscape with the panel open), as `docs/screenshots/v6.2-compare-*.png`; close crops at 1440×900 and 390×844 of (a) frets 0–12 at the defaults, so roots in the open column, inlays and wound strings sit next to markers, (b) the scale-strip chips in Light and Dark, and (c) the header logo; `pdftoppm -r 100` renders of both PDF pages, colour and `-gray`, before and after, as `docs/screenshots/v6.2-pdf-*.png`; `docs/sample-export.pdf` regenerated. In the Dark screenshots the brass notes and chips sit close to the dark accent `#d9a84e` (selected tab key, links, focus ring); that is intended (D76), not a defect.
158. **iPhone check (manual, user).** In Safari, Light and Dark: brass notes and garnet roots read clearly on the rosewood, including roots on open strings (the light ring shows the square); brass dots are not confused with the pearl inlays at frets 3–12; chips look right on the light and dark cards; the header logo shows the new colours; the saved PDF in Files shows brass and garnet markers, and a greyscale print shows roots clearly darker than notes.

**v6.3: the app is named Stringshift (D82–D86, §7f)**

Unless a test says otherwise, v6.3 tests run in Chromium from `file://` with `localStorage` cleared, at the five sizes, in Light and Dark; portrait sizes use phone emulation (`isMobile`, `hasTouch`; D-B51). "Defaults" and "stress state" are as in the v6.1 ACs. "The v6.2 build" is commit `b514be1` (`git show b514be1:index.html`); the builder saves it to the scratchpad and captures its baselines before any edit (AC162, AC164).

159. **Name everywhere, nothing left over.**
     - `document.title` is "Stringshift"; the meta description is "Stringshift: guitar scales in any tuning, readable in any orientation."; the only `h1` has `textContent.trim()` "Stringshift" and accessible name "Stringshift"; `.tagline` reads "Scales in any tuning".
     - In the page, `APP_NAME === 'Stringshift'` and `STORAGE_KEY === 'stringshift.v1'`.
     - A case-insensitive static search of `index.html` finds "neckmap" exactly once, and that match is the `'neckmap.v1'` string literal inside the pre-paint `<script>` in `<head>`. Every match of `/stringshift/i` is exactly "Stringshift" or "stringshift.v1" (no "StringShift", "STRINGSHIFT" or "String Shift"). A search of the repository outside `.git`, `SPEC.md` and `docs/screenshots/` finds no "neckmap" (this covers `docs/sample-export.pdf`).
     - `selfTest()` raises no assertion, and its messages start "Stringshift:". It asserts that `APP_NAME` matches `/^[\x20-\x7e]+$/` and contains no `(`, `)` or `\` (checked by temporarily stubbing a bad name in a test copy: the assert fires).
160. **Storage migration (D83).** Each case seeds storage with an init script before the first load, then loads once and inspects `localStorage` and the app; "saved state" is key D, Dorian, Drop D, Intervals, ♭ spelling, theme Dark, `controlsOpen: true`.
     - Only `neckmap.v1` = the saved state: the app shows it (key, scale, preset, labels, spelling, portrait card open at 390×844); `data-theme` is `dark` when `<body>` is first parsed (an init-script `MutationObserver` sees it set before `body` exists); afterwards `neckmap.v1` is absent and `stringshift.v1` parses to the saved state. A reload changes nothing.
     - Only `neckmap.v1` corrupt, once each with `{not json`, `"x"`, `[]`, `null`, and `{"key":"Q","scale":"dorian","theme":"blue"}`: no console error; the first four give the D15 defaults and the system theme; the last gives Dorian with every other field at its default; afterwards only `stringshift.v1` exists and it parses to the state shown.
     - Both keys (old = saved state, new = defaults with key E): the app shows key E; `neckmap.v1` is removed.
     - Both keys with different themes (old = saved state with theme Dark, new = defaults with theme Light): `data-theme` is `light` when `<body>` is first parsed (the init-script observer never sees `dark`), the app's theme is Light, the Light tab is selected, and `neckmap.v1` is removed. The old theme never paints.
     - Only `stringshift.v1`: a spy on `Storage.prototype.setItem` and `removeItem` installed before load records no call with `neckmap.v1` and no `removeItem` at all.
     - `localStorage` access throwing: defaults, no console error (AC36). `setItem` throwing (stubbed) with only `neckmap.v1` set: defaults, no console error, and `neckmap.v1` still holds its value.
     - Over a session of changes (key, scale, tuning, labels, spelling, theme, fold), the spy records `setItem` only with `stringshift.v1`. AC35 (reload restores the settings) passes on the new key.
161. **Brand fits (D84).** At the defaults and the stress state, both themes:
     - The `.brand` computes 17px at 360×640, 375×548, 390×664 and 390×844; 20px at 844×390 and 640×360; 24px at 768×1024 and 1440×900; bold italic serif (AC114's font checks) at all of them.
     - At every size, the brand text is on one line (`Range.getClientRects()` gives one line box), its `Range` box lies inside the header row and the viewport, `.brand` has `scrollWidth ≤ clientWidth`, and it is the full word "Stringshift" (no ellipsis, AC135).
     - Portrait: `header.offsetHeight` and the board's marker size equal the v6.2 build's in each case (expected: 63px and m 27 at 360×640, 63 and 32 at 390×844, 63 and 28 at 390×664, 63 and 24 at 375×548 with the defaults; 72 and 26 at 360×640, 73 and 32 at 390×844, 73 and 27 at 390×664 with the stress state). `#settingsToggle` is ≥ 185px wide at 360×640, and `#stLine1` is on one line there with the defaults. AC117, AC118, AC139 and AC147 pass.
     - Short landscape: the bar is exactly 44px (AC50, AC147), the theme toggle and summary button lie inside the viewport, no horizontal overflow, and the summary follows AC137.
     - Wide: the header is 63px; the tagline is 16px on one line with the defaults at 768×1024 and 1440×900 (AC137).
162. **Board and fit unchanged.** At 1440×900, 768×1024, 390×844, 360×640 and 844×390, defaults and stress state, Light: `#boardSvg`'s `outerHTML` equals the v6.2 build's, byte for byte. AC70–AC72 give their v6.2 values, and a theme change makes no SVG mutation (AC43).
163. **PDF names (D85).**
     - `pdftotext` of page 1 contains "Stringshift" and "Made with Stringshift · 18 Dec 2026"; page 2 contains "Stringshift" and "Made with Stringshift · 18 Dec 2026". No byte sequence matching `/neckmap/i` appears anywhere in the file (raw bytes, and the decoded `/Title`).
     - The raw Info has `/Title <FEFF…>`, which pypdf decodes to "Stringshift · A Minor pentatonic · Standard", and `/Creator (Stringshift) /Producer (Stringshift)`.
     - AC86 holds: page 1's "Stringshift" uses `/F3`, page 2's "Stringshift" uses `/F3`, and no other text uses `/F3`.
     - Downloads are named as AC84 with the prefix `stringshift-`: `stringshift-a-minor-pentatonic-standard.pdf`, `stringshift-c-sharp-natural-minor-aeolian-drop-c-sharp.pdf`, `stringshift-b-flat-major-ionian-f-sharp-a-e-g-sharp-a-e.pdf`, `stringshift-e-flat-minor-pentatonic-eb-standard.pdf`, and a custom tuning ends in `-custom.pdf`. The iPhone share path (AC96) shares a `File` with the same name.
     - Over all 17 keys × 19 scales × 41 presets, `pdfFileName` starts `stringshift-`, ends `.pdf`, and is ≤ 124 characters, and none is cut by the 120 cap (expected longest 83). Over the same set plus "Custom", page 2's subtitle ends at x ≤ W by `textWidth` (expected ≤ 366).
     - `textWidth(APP_NAME, 'F3', 10)` is 41.68 within 0.01, equal to reportlab's `stringWidth('Stringshift', 'Times-Italic', 10)`; AC97's width checks run with "Stringshift" in place of "Neckmap".
164. **PDF layout and bytes.**
     - **Baseline:** Letter and A4 files for the defaults and for Diminished (W-H) in Notes and in Intervals, built with `buildPdf` from the v6.2 build (fixed date), captured before any edit; the defaults' sizes and hashes equal §18's.
     - `pdftotext -bbox` of every page matches the baseline word for word, except that each "Neckmap" word reads "Stringshift". Every word starts within 0.5pt of its baseline position, except: page 2's subtitle words start 5.81pt (±0.5) to the right; the footer words after the brand ("·", the day, month and year) start 1.78pt (±0.5) to the right; the brand words' right edges follow their new widths. "Page n of 2" does not move.
     - Structure as AC141 (two pages, trailer `/Size 16`, Info object 11, no `/Filter`, `/ExtGState`, `/SMask`, `/ca`, `/CA` or `/Group`); AC93's palette and AC155's marker checks pass unchanged.
     - **Determinism and size:** identical bytes on two calls, at 390×844 and 1440×900, Light and Dark; the bytes differ from v6.2's; defaults Letter ≤ 103,045 and A4 ≤ 107,458 bytes; Diminished (W-H) ≤ 150 KB; AC94 holds. The builder records the new sizes and SHA-256 hashes in §19; they replace §18's as the reference for AC121 and AC142. `docs/sample-export.pdf` is regenerated and its SHA-256 equals the recorded Letter defaults hash.
165. **Amended ACs (listed here so the suites can be updated in one place).** Each keeps its method; "Neckmap" reads "Stringshift" and `neckmap.v1` reads `stringshift.v1`:
     - **AC1:** the `<title>` is "Stringshift".
     - **AC35, AC36, AC65 (`controlsOpen` sanitize), AC81, AC95:** they read or seed storage under `stringshift.v1`.
     - **AC84:** the file names of AC163.
     - **AC86:** the two `/F3` words are "Stringshift".
     - **AC87:** page 1 contains "Stringshift" and "Made with Stringshift · 18 Dec 2026"; `/Title` decodes to "Stringshift · A Minor pentatonic · Standard".
     - **AC97:** the Times-Italic width check uses "Stringshift"; the WinAnsi word list has the new footer.
     - **AC121:** the `pdftotext -bbox` comparison with v5.1 exempts the brand word (now "Stringshift") as before, and allows the footer words after the brand +1.78pt and page 2's subtitle its existing exemption; reference hashes from §19.
     - **AC126:** the only `h1` is "Stringshift".
     - **AC142:** reference sizes and hashes from §19; caps unchanged.
     - **AC143 and AC155:** their `pdftotext -bbox` comparisons (with v6 and v6.1) take AC164's exceptions (brand text, page 2 subtitle +5.81pt, footer words after the brand +1.78pt); AC155's hash record moves to §19.
     - **AC128, AC146, AC158 (manual):** "Neckmap" in the saved file reads "Stringshift".
     - Not amended: retired ACs (AC40, AC98–AC111) and every AC that names neither the app nor the storage key.
166. **Regression and process.**
     - All existing suites pass with only the AC165 amendments: `ac.js`, `ac3`–`ac6`, `ac61.js`, `hov61.js`, `ac62.js`, `axe5.js`, `axe6.js` (including forced colours), in `/tmp/claude-0/s/924926543015/scratchpad/`. **Builder work, before running them** (keep the v6.2 copies as `*.v62.js`):
       - `ac.js` (AC1): title "Stringshift".
       - `ac4.js` (AC65, the `controlsOpen` sanitize check): storage key `stringshift.v1`.
       - `ac5.js` (AC81, AC84, AC86, AC87, AC95, AC97): storage key, file names, `/F3` words, page text, `/Title`, the Times-Italic width word.
       - `ac6.js` (AC121, AC126): brand word and footer shift in the bbox exemptions; reference hashes from §19; `h1` "Stringshift".
       - `ac61.js` (AC142, AC143): §19 hashes; bbox exceptions per AC164.
       - `ac62.js` (AC155): bbox exceptions per AC164; §19 hashes. Its AC150 baseline stays v6.1 for the board markup (unchanged, AC162).
       - `ac3.js`, `hov61.js`, `axe5.js`, `axe6.js`: no name or key expected; run as they are, and fix only a stray `neckmap.v1`.
       - A new `ac63.js` for AC159–AC164, plus no console errors and no network requests.
       - If any suite is missing, the builder rebuilds the checks it needs from the ACs as written and says so in §19. AC35's and AC65's known headless timing flakes (§16, §18) are rerun, not ignored.
     - axe-core reports no serious or critical violations at the five sizes, Light and Dark (card collapsed and expanded in portrait, panel open in short landscape).
     - **Screenshots.** Before (the v6.2 build) and after Playwright screenshots at the five sizes, Light and Dark (portrait also with the card expanded, short landscape with the panel open), as `docs/screenshots/v6.3-compare-*.png`; close crops of the header at 360×640, 390×844, 844×390, 640×360 and 1440×900 (defaults and stress state at 360×640 and 640×360); `pdftoppm -r 100` renders of both PDF pages before and after, as `docs/screenshots/v6.3-pdf-*.png`; `docs/sample-export.pdf` regenerated.
     - **iPhone check (manual, user).** In Safari: the header reads "Stringshift" in Iowan Old Style on one line in portrait and landscape; in portrait at the defaults the Settings toggle's line 1 ("A · Minor pentatonic") is on one line; with settings saved by the v6.2 build at the same address, opening v6.3 keeps them (including the theme, with no light flash in Dark); the exported file is named `stringshift-….pdf` and shows "Stringshift" in Files.

**v6.4: Export PDF reads as a button (D87–D91, §7g)**

Unless a test says otherwise, v6.4 tests run in Chromium from `file://` with `localStorage` cleared, at the five sizes plus 640×360 and 700×900, in Light and Dark; portrait sizes use phone emulation (`isMobile`, `hasTouch`; D-B51); short landscape with the panel open. "Defaults" and "stress state" are as in the v6.1 ACs; "8 chips" is Diminished (W-H), "7 chips" Melodic minor (ascending). "The v6.3 build" is commit `4c03398` (`git show 4c03398:index.html`); the builder saves it to the scratchpad and captures its baselines before any edit (AC171, AC173).

167. **Look and name.**
     - `#exportPdf` has no `aria-label` attribute; its accessible name (Playwright `getByRole('button', { name: 'Export PDF', exact: true })` finds exactly one element, and it is `#exportPdf`) equals its visible `textContent.trim()`, "Export PDF"; the `<svg>` is `aria-hidden="true"`; no `title`. A static search of `index.html` finds no `aria-label="Export PDF"`.
     - Computed, both themes: `border-*-style` solid on all four sides, `border-*-width` 1.5px or 1px (Chromium rounds), `border-*-color` = `--accent`; `color` = `--accent`; the icon's path computes `stroke` = `--accent`; `background-image` the `--plate-top` → `--plate-bottom` gradient; `box-shadow` `--plate-shadow`; `border-radius` 6px; `font-size` 14px; `font-weight` ≥ 700; `text-transform` none; `letter-spacing` `normal` or 0px; `white-space` nowrap; the family does not start with a serif.
     - `#settingsToggle` and `#summaryBtn` compute exactly as in the v6.3 build (1px `--border` border, `--text`), and `.field > label`, `.field > legend` and `.strip-title` still compute AC114's 13px upper-case style.
168. **States.**
     - Hover (1440×900, `mouse.move` onto the button, both themes; read after 200ms, once the 120ms transition has ended): `box-shadow` is `--plate-shadow` followed by `0 0 0 1px` `--accent`; the button's rect, border and colour equal the rest state.
     - Pressed (`mouse.down` while hovering, read after 200ms): `box-shadow` is `--plate-pressed` (no ring), `transform` `translateY(1px)`, border still `--accent` at the rest width. Under `prefers-reduced-motion: reduce`: `transform` none and `transition-duration` 0s (AC134).
     - Touch (390×844, phone emulation): `matchMedia('(hover: hover)').matches` is false, and after a tap on the button (download caught) its `box-shadow` is `--plate-shadow` with no ring.
     - Keyboard focus (Tab to it): outline 3px solid `--focus`, offset 2px.
169. **Forced colours.** With `forcedColors: 'active'` at 1440×900 and 844×390 (panel open), Light and Dark: the border is solid, ≥ 1px and its colour differs from the computed background colour behind the button; the text colour is not transparent; the focus outline is solid; axe-core reports no serious or critical violations.
170. **Contrast.** A script recomputes every row of §7g's contrast table from the tokens and finds each at or above its listed value. AC133's method over the button's text line box gives ≥ 6.16 (Light) and ≥ 7.16 (Dark); the border against `--surface` is ≥ 3:1 (6.77 / 8.22). AC123's walk and axe pass.
171. **Placement and fit.** At 1440×900, 768×1024, 700×900, 390×844 (card collapsed and expanded), 360×640, 844×390 and 640×360, defaults, stress state and 8 chips (also 7 chips at 768×1024), both themes:
     - the button is ≥ 44px tall, 44px ≤ width ≤ **128px**, its text on one line (`Range.getClientRects()`), `scrollWidth ≤ clientWidth`; no horizontal overflow (AC5);
     - **wide:** inside `.board-card`, not in `#controls`, top ≥ `#boardWrap`'s bottom, right edge within 1px of `.strip-row`'s; at 1440×900 its vertical centre within 4px of the strip's; every `.chip` and `.strip-title` box that shares its vertical span ends ≥ 11px left of the button (12px column gap, less subpixel rounding); the number of chip rows equals the v6.3 build's at the same size and state, except at 700×900 with 7 chips, which is two rows (v6.3: one row overlapping its button, §7g); **with the status shown** (AC172's stub) at 768×1024 with 8 chips, 7 chips and the defaults, and at 1440×900 and 700×900 with 8 chips, the chip row count and `#strip`'s rect (±0.5px) equal the same state with the status empty; with the defaults at 1440×900 and 768×1024 `#strip`'s centre is the strip row's centre (±1px), as in v6.3;
     - **portrait:** top within 16px of the strip row's top; `.strip-title`'s box ends ≥ 8px left of the button; the title text is on one line; no `.chip` overlaps the button; `header.offsetHeight` and the marker size equal the v6.3 build's (AC161's values);
     - **short landscape:** the last control in `#controls`, not displayed while the panel is closed, visible and reached by Tab with it open; the bar is 44px (AC50).
172. **Status line.** With `share` rejecting `NotAllowedError` (AC96's stub; at 1440×900 and 390×844 the download path is stubbed the same way so the link shows) the "Download PDF" link appears: at 1440×900, 768×1024 and 390×844 the status text's `Range` right edge is within 1px of the button's right edge and its top ≥ the button's bottom; at 844×390 (panel open) its left edge is within 1px of the button's left edge, below it. With the status shown at 768×1024 and 8 chips, the chips stay on one row and in the place they had with the status empty (AC171). Clicking the link fires one download (AC121).
173. **Nothing else changed.**
     - `#boardSvg`'s `outerHTML` equals the v6.3 build's at 1440×900, 768×1024, 390×844, 360×640 and 844×390, defaults and stress, Light; a theme change makes no SVG mutation (AC43); AC70–AC72 give their v6.3 values.
     - The PDF is unchanged: the defaults' Letter and A4 bytes equal §19's sizes and SHA-256 hashes, and the file names are AC163's.
     - AC120's remaining checks pass: the moves between layouts, focus across a move, the theme field's place, Tab order at 1440×900 (…pegs, then `#exportPdf`), AC95 (export leaves focus on `#exportPdf`).
     - The DOM order and the ids of `#stripRow`'s children are unchanged; the only markup change in `<body>` is the button's `aria-label` removed and its span text.
174. **Amended ACs (listed here so the suites can be updated in one place).** Each keeps its method:
     - **AC114:** `#exportPdf` leaves the small-label check (13px, upper case, 2.08px tracking, `--muted`); it is checked by AC167 instead. Its "not serif" check stays.
     - **AC120:** visible text "Export PDF" and no `aria-label` (name from content, AC167); width ≤ **128px** (was 96); the computed-style part per AC167 (as AC144 already moved it to AC132); its no-overlap check (chips and `.strip-title`) runs at 768×1024 with 7 and 8 chips too. Place, order, moves and focus as written.
     - **AC132:** for `#exportPdf` only, the border is 1.5px (or 1px) `--accent` and the colour `--accent`; gradient, shadow, radius and the pressed shadow as written. `#settingsToggle` and `#summaryBtn` unchanged.
     - **AC133:** the plate minima for `#exportPdf` become 6.16 (Light) / 7.16 (Dark); the toggle and summary plates keep 14.04 / 12.48.
     - **AC128, AC146 (manual):** the button under the board reads "Export PDF".
     - Not amended: AC10 (still ≥ 44×44), AC117 (toggle and summary only), AC121 (status under the button: AC172 adds the alignment), AC125 and AC134 (motion), AC136 (the button must not overflow; it doesn't), AC83 (retired; its "Export PDF" text happens to match again, but it stays retired) and every AC that doesn't name the Export button.
175. **Regression and process.**
     - All existing suites pass with only the AC174 amendments: `ac.js`, `ac3`–`ac6`, `ac61.js`, `hov61.js`, `ac62.js`, `ac63.js`, `axe5.js`, `axe6.js` (including forced colours), in `/tmp/claude-0/s/924926543015/scratchpad/`. **Builder work, before running them** (keep the v6.3 copies as `*.v63.js`): `ac6.js` (AC114, AC120 as amended); `ac61.js` (AC132, AC133 as amended); the rest run as they are and are fixed only if one names the old label "PDF" or the `aria-label`. A new `ac64.js` covers AC167–AC173, plus no console errors and no network requests. If a suite is missing, the builder rebuilds the checks it needs from the ACs as written and says so in §20. AC35's and AC65's known headless timing flakes are rerun, not ignored.
     - axe-core reports no serious or critical violations at the five sizes, Light and Dark (card collapsed and expanded in portrait, panel open in short landscape).
     - **Screenshots.** Before (the v6.3 build) and after Playwright screenshots at the five sizes, Light and Dark (portrait also with the card expanded, short landscape with the panel open), as `docs/screenshots/v6.4-compare-*.png`; close crops at 2× of the strip row at 1440×900, 768×1024 (8 chips), 390×844 and 360×640, and of the button in the open panel at 844×390 and 640×360, Light and Dark; crops of the rest, hover, pressed and keyboard-focus states at 1440×900, Light and Dark, and of the forced-colours rendering. `docs/sample-export.pdf` is not regenerated (the PDF is unchanged; AC173 checks its hash).
     - **iPhone check (manual, user).** In Safari, Light and Dark: the button under the board reads "Export PDF" on one line in brass, looks pressable, shows no hover ring after a tap, gives a visible press, and still opens the share sheet; the "Scale notes" title beside it in portrait is clear of it; the brass border looks even and clearly visible at the phone's 3× density (Chromium computes it as 1px; WebKit's drawing is unverified).

**v6.5: breathing room (D92–D100, §7h)**

Unless a test says otherwise, v6.5 tests run in Chromium from `file://` with `localStorage` cleared, at §7h's test sizes, in Light and Dark; portrait sizes and short landscape use phone emulation (`isMobile`, `hasTouch`; D-B51); portrait with the card collapsed. "Defaults", "stress state" (C# Melodic minor (ascending), Open G sus4), "7 chips" and "8 chips" are as in the v6.4 ACs. "The v6.4 build" is commit `b154644` (`git show b154644:index.html`); the builder saves it to the scratchpad and captures its baselines before any edit (AC179, AC182, AC184). Lengths are CSS px, ±0.5 unless stated.

176. **Tokens.**
     - `getComputedStyle(document.documentElement)` gives `--page-x`, `--header-y`, `--header-gap`, `--card-radius`, `--board-pad-top`, `--board-pad-portrait`, `--fit-room`, `--board-pad-wide`, `--app-max`, `--short-x`, `--short-y`, `--short-gap`, `--board-pad-short`, `--divider-x` with §7h's values (resolved), the same in Light and Dark; `--card-shadow` and `--divider` are §7h's light values under Light and their dark values under Dark.
     - A static check of the `<style>`: `--card-shadow` and `--divider` are declared in both `:root` and `[data-theme="dark"]`; no `rgb(`, `rgba(`, `#hex` or `hsl(` literal appears outside the two token blocks (AC11's rule, rerun); none of the new spacing values is written as a literal in a layout rule (each rule uses the token).
     - **One rule per property** (CSSOM walk over `document.styleSheets`, media rules included with their condition): exactly one style rule whose selector is `.layout-portrait .header` sets `margin-bottom`, and its value is `var(--header-gap)`; no other unconditional rule sets `margin-bottom` on a selector matching only the portrait header; the header's computed `margin-bottom` in portrait is 12px. The same walk finds one unconditional rule each for `.layout-portrait .board-card` padding and `.layout-wide .board-card` padding, `.layout-portrait .header-inner` gap, and `.layout-portrait .header .brand` font-size and border-right (D100).
177. **Portrait room.** At 360×640, 375×548, 390×664, 390×844 and 430×740, defaults, Light and Dark:
     - the brand's logo `svg` left edge and the Settings toggle's right edge (from the viewport's right) both equal `--page-x` resolved (14.4 / 15 / 15.6 / 15.6 / 17.2); the board card's left and right edges equal it too;
     - the toggle's top is 10px below the header's top; the header's computed `padding-top` is `calc(10px + env(safe-area-inset-top))` as authored (static check) and 10px resolved; `header.offsetHeight` is **67**; the toggle is ≥ 44px tall and its computed padding is `2px 4px`;
     - the board card's top is 12px below the header's bottom; `#boardSvg`'s top is 13px below the card's top (1px border + 12px); its left is 1px + `clamp(8px, 3vw, 12px)` inside the card; the card computes `border-radius` 10px and `box-shadow` `--card-shadow`;
     - no horizontal overflow (AC5).
178. **Portrait fit (D94).** Collapsed, both themes:
     - Defaults: (header, m) = (67, 25) at 360×640, (67, 24, page scrolls, equal spacing, every fret space 28 ±1) at 375×548, (67, 27) at 390×664, (67, 32) at 390×750, (67, 32, equal) at 390×844, (67, 31) at 430×740, (67, 32, blend) at 390×1200. Stress state: (76, 25) at 360×640, (77, 24, page scrolls) at 375×548, (77, 26) at 390×664, (77, 32) at 390×844.
     - Wherever it fits (every case above except 375×548): `scrollY` 0, `#boardWrap`'s bottom ≤ `innerHeight − 12` and > `innerHeight − 12 − 17` (the fit leaves the 12px room, and not more than one marker step plus the 16px per-step rounding), the fret-15 slots fully in the viewport, every fret space ≥ m + 4, labels ≥ 12px bold, and m equals `mEq` from D94's formula with the measured header (AC72's method).
     - `app.fitChrome` is `[25, 12]` in portrait. A static check finds `E.boardCard` assigned once in `setup()` and no `querySelector('.board-card')` inside `geometry()`.
     - **Derived, not hard-coded** (each in a fresh page at 360×640, then `app.fitLatch = null; render()`): a style tag `.layout-portrait .board-card { padding-top: 20px }` gives `app.fitChrome` `[33, 12]`, m 25 and a 12px gap below the board; `:root { --fit-room: 20px }` gives `[25, 20]`, m 25 and a 20px gap; a header `margin-bottom` of 20px gives `above` 33 and the board's top fully visible.
     - **D37:** AC70's latch checks rerun: shrinking `visualViewport` height re-fits, growing it by < 150px does not; a `<select>` with focus or a zoom ≠ 1 blocks the shrink.
179. **Header text (D95, D100).** Both themes, collapsed:
     - Defaults, `#stLine1` / `#stLine2` font size and line count: 13px 1 / 14px 1 at 360×640; 14 1 / 14 1 at 375×548, 390×664 and 390×844; 15.5 1 / 14 1 at 412×915; 17 1 / 14 1 at 430×740. At 360×640 `.st-lines` is ≥ 151px wide (152.7 measured).
     - Stress state: header 76 at 360×640 and 77 at 375×548, 390×664, 390×844 and 430×740; line 1 on 2 lines at 13px everywhere; line 2 13px at 360, 14px elsewhere.
     - 8 chips (Diminished): header 77 at 360×640 (line 1 wraps, as in v6.4), 67 at the other four sizes with line 1 on one line (13.5px at 375×548 and 390×664, 15px at 412×915).
     - Every size and state: line 1 ≥ 13px and line 2 ≥ 13px (`fitText`'s minimum, AC137); the brand on one line (AC161 as amended in AC185).
180. **Short landscape (D96).** Phone emulation, defaults and stress state, both themes.
     - **Safari-like heights.** At 844×340, 844×365, 932×380, 700×340, 812×375 and 844×390 (card) and at 667×330 and 640×360 (no card): `document.documentElement.scrollHeight − innerHeight` equals the v6.4 build's at the same size and state (expected with the defaults: 16, 0, 0, 16, 0, 0, 26, 0), and `#boardSvg`'s bottom is ≤ the v6.4 build's + 0.5; `#boardWrap` never scrolls sideways; m is 32 everywhere from 812 wide, 29 at 700×340 and 667×330, 28 at 640×360.
     - **With the card** (≥ 700px wide): the body computes padding 6px top and bottom and 18px left and right; `.header` margin-bottom 4px; the bar is 44px with its top 6px from the viewport's; `.board-card` computes padding `2px 10px`, a 1px solid `--border` border, background `--surface`, radius 10px and `--card-shadow`; its left edge is 18px from the viewport's; `#boardSvg` is 29px from each side and 3px below the card's top.
     - **Without it** (< 700px wide): body padding 8px, header margin-bottom 6px, `.board-card` padding 0 with no border, background or shadow, and `#boardSvg`'s `outerHTML` equals the v6.4 build's (defaults and stress) at 640×360 and 667×330.
     - AC9's 47px side-inset check passes at 844×390 (no scroll, m 32) and at 844×340 (no board scroll; page scroll 16, as v6.4).
     - Panel open at 844×390, 844×340, 932×380 and 640×360: the panel's rect, its `scrollHeight − clientHeight` and `#exportPdf`'s offset and width equal the v6.4 build's; its `border-radius` is 10px; AC171's short-landscape checks pass.
181. **Wide (D97).** Both themes:
     - `.app` and `.header-inner` compute `max-width: 1160px`; at 1440×900 the board card is 1160px wide and centred (left 132.5), and the brand's left equals the card's left; the body's side padding is 18px at 768 and 1440; the header is 67px.
     - `.board-card` padding: 16px at 700×900 and 768×1024, 24px at 1440×900 (and `2vw` between, e.g. 20.48px at 1024×768); radius 10px; `--card-shadow`.
     - m: 36 at 1440×900 and 1024×768, 30 at 768×1024, 28 at 700×900. No page overflow (AC5).
     - Chip rows equal the v6.4 build's at 700×900, 768×1024 and 1440×900 for the defaults, 7 chips, 8 chips and the stress state; every chip sharing the button's vertical span ends ≥ 11px left of it; AC171's "status shown" invariance passes.
182. **Rebuild discipline and stability.** AC43 (theme change: no SVG mutation), AC75 (no rebuild on key, scale, tuning, label, spelling or fold changes) and AC139's stability check (≤ 2 renders, second with zero fit writes) pass at 390×844 and 360×640. Opening and closing the portrait card keeps `#layer-board` and the geometry key (D36). The header's `ResizeObserver` and `--header-h` follow the 67px header (`scroll-padding-top` ≥ 67 + 8).
183. **Strip row and Export PDF.** Portrait at 360×640, 390×844 and 430×740 (collapsed and expanded; defaults, stress, 8 chips): `#exportPdf`'s right edge is within 1px of `.strip-row`'s; its top within 16px of the row's top; `.strip-title`'s box ends ≥ 8px left of it and is on one line; no `.chip` overlaps it. AC172's status-line alignment passes at 1440×900, 768×1024, 390×844 and 844×390 (panel). AC167, AC168 and AC170 pass unchanged.
184. **Nothing else changed.**
     - Every colour token other than the new `--card-shadow` and `--divider`, every `.field`, tab, peg, select and plate computed style (other than the toggle's side padding) equals the v6.4 build's; `fitText`'s targets keep their max and min (AC137).
     - The PDF: the defaults' Letter and A4 bytes equal §19's sizes and SHA-256 hashes; file names as AC163.
     - The only script change is in `geometry()`'s portrait branch (and the `E.boardCard` reference in `setup()`); the pre-paint script is byte-identical to the v6.4 build's.
     - axe-core: no serious or critical violations at the five sizes plus 844×340 and 640×360, Light and Dark (portrait collapsed and expanded, short landscape with the panel open), and with `forcedColors: 'active'` at 1440×900 and 390×844. AC123's text walk passes (short-landscape fret numbers now on `--surface`).
     - Reduced motion: no new transition or animation (AC14).
185. **Amended ACs, per suite** (the builder makes exactly these edits before running the suites; v6.4 copies kept as `*.v64.js`; every other check runs as it is):
     - **`ac4.js`** — AC70: expected m `390x664` 28 → **27**, `430x740` 32 → **31** (`390x750` stays 32); the "board bottom ≤ `innerHeight`" check becomes "≤ `innerHeight − 12` (±1)". The latch check's `m664 === 28` and `mFocused === 28` (≈ line 128–129) become **27**. AC72: unchanged (equal spacing at the four sizes, blend at 390×1200 with m 32). AC71 unchanged.
     - **`ac6.js`** — AC117: the "toggle ≥ 185px at 360×640" check becomes "`.st-lines` ≥ 151px and `#stLine1` on one line with the defaults". AC118 (≈ line 241): portrait and wide `r.h === 63` → **67**; short stays 44. AC119 (≈ lines 249, 257): card and panel `borderRadius === '4px'` → **'10px'**; `.controls` keeps `boxShadow === 'none'`; `.board-card` expects `--card-shadow` (resolved per theme) instead of `none`, except on short landscape under 700px wide (no box). AC122 (≈ lines 362–369): drop the `#boardSvg` comparison with v6.1 and replace the fit values with AC178's (m 27 at 390×664, 31 at 430×740, 25 at 360×640; 24 and scrolling at 375×548).
     - **`ac61.js`** — AC139 (≈ lines 398–418): `hh === 63` → **67**, and the stress bound `s.hh − 63 ≤ 18` → `s.hh − 67 ≤ 18`; the geometry key is compared with the same run's defaults key (taken before the stress change), not with the v6 baseline `k6.key`. AC147 (≈ line 609): `wantH` 63 → **67** for portrait and wide; 44 for short.
     - **`ac62.js`** — AC150 (≈ line 143): the `#boardSvg` `outerHTML` comparison with the v6.1 baseline runs only at 640×360 (it is no longer equal at the other sizes, because the board's geometry changed on purpose); the colour checks of AC150 stay.
     - **`ac63.js`** — AC161 (≈ line 159): the `sizes` table's portrait brand sizes become **15** at 360×640 and 375×548 and stay 17 at 390×664 and 390×844 (D100); the portrait comparison with the v6.2 baseline (`v2.header`, `v2.m`, ≈ line 181) is dropped, `expect` covers it. AC161 (≈ line 160): `expect` becomes `{ '360x640-def': [67, 25], '390x844-def': [67, 32], '390x664-def': [67, 27], '375x548-def': [67, 24], '360x640-stress': [76, 25], '390x844-stress': [77, 32], '390x664-stress': [77, 26] }`; the toggle-width check (`toggleW < 185`) becomes AC117's new one; the wide header (≈ line 186) 63 → **67**. AC162 (≈ line 200): the `#boardSvg` comparison with v6.2 runs only at 640×360.
     - **`ac64.js`** — AC171 portrait: header and m from AC178 (the `base64` portrait baselines no longer apply). AC173 (≈ line 233): the `#boardSvg` comparison with v6.3 runs only at 640×360; its call into `ac4.js` (≈ line 255) uses the amended `ac4.js`.
     - **`ac.js`, `ac3.js`, `ac5.js`, `hov61.js`, `axe5.js`, `axe6.js`**: no change expected (AC5, AC9, AC47–AC50 and the PDF checks hold as written); fixed only if one turns out to hard-code 63px, 4px radius, a v6.4 marker size or the 6/8/4 fit constants, and that is recorded in the build notes.
     - In SPEC terms: AC70, AC117, AC118, AC119, AC122, AC139, AC147, AC150, AC161 (brand sizes per D100, header and m per AC178), AC162, AC171 and AC173 are amended as above; D84's "17px at every portrait width" is superseded by D100; AC71, AC72, AC5, AC9, AC10, AC50, AC120 and AC167–AC172 (apart from AC171's portrait values) are not.
186. **Regression and process.**
     - All existing suites pass with only the AC185 amendments: `ac.js`, `ac3`–`ac6`, `ac61.js`, `hov61.js`, `ac62.js`, `ac63.js`, `ac64.js`, `axe5.js`, `axe6.js` (including forced colours), in `/tmp/claude-0/s/924926543015/scratchpad/`. **Builder work, before running them** (keep the v6.4 copies as `*.v64.js`): `ac4.js` (AC70, AC72), `ac6.js` (AC117–AC119), `ac61.js` (AC139, AC147), `ac63.js` (AC161, AC162), `ac64.js` (AC171, AC173) take the AC185 values; the rest run as they are and are fixed only if one hard-codes 63px, 4px radius, a v6.4 marker size or the 6/8/4 fit constants. A new `ac65.js` covers AC176–AC184 and AC187, plus no console errors and no network requests. If a suite is missing, the builder rebuilds the checks it needs from the ACs as written and says so in the build notes. AC35's and AC65's known headless timing flakes are rerun, not ignored.
     - **Screenshots.** Before (the v6.4 build) and after Playwright screenshots at the five sizes, Light and Dark (portrait also with the card expanded, short landscape with the panel open), as `docs/screenshots/v6.5-compare-*.png`; also 844×340, 932×380 and 640×360 (D96: card at Safari-like heights, and the no-card look), 360×640 and 390×844 in the stress state, and 2× crops of the portrait header at 360×640 and 390×844 (D100: the divider and its room; defaults and stress state) and of the board card's corners at 390×844 and 1440×900 (Light and Dark, to judge the radius and the dark shadow). `docs/sample-export.pdf` is not regenerated (AC184 checks its hash).
     - **iPhone check (manual, user).** In Safari, portrait and landscape, Light and Dark: margins visible round the logo, the Settings toggle and the board; on a 390-wide or larger iPhone, all 15 frets on screen in portrait without scrolling with the bars expanded; **on an iPhone SE / 8 (375×548 visible with the bars) the page still scrolls in portrait to reach the last frets, exactly as in v6.4** (by about 18px more); the toggle's first line on one line at the defaults in Iowan Old Style; the line between the name and the toggle visible but quiet in Light and Dark, with clear room on both sides; in landscape with the bars showing, the board in its card with room at the sides and no more scrolling than v6.4 (none on a 390-tall iPhone unless v6.4 scrolled too); the notch and home bar still clear of the board; the card's shadow faint but present in Dark; added to the Home Screen, the header's content sits 10px below the status bar.

187. **Header divider (D100).** Portrait, phone emulation, Light and Dark, collapsed:
     - **Every width from 360 to 699** (1px steps at height `max(740, w + 60)`), defaults: `header.offsetHeight` is 67 and `#stLine1` is on one line; the clear room from the brand text's right edge (`Range` box of `.brand-text`) to the divider, and from the divider to `#settingsToggle`'s left edge, are each equal to `--divider-x` resolved (±0.5) and ≥ 10px.
     - At 360×640, 375×548, 390×664, 412×915 and 430×740: the clear room each side is 10 / 10.8 / 11.7 / 13 / 14px; the brand computes `font-size` 15 / 15 / 17 / 17 / 17px; `#settingsToggle` is 182.7 / 194.8 / 194.9 / 212.6 / 227.1px wide (±0.5, test environment fonts); logo left and toggle right stay `--page-x` from the viewport's edges (AC177).
     - `.brand` computes `border-right: 1px solid` with `border-right-color` equal to `--divider` resolved; its height equals `.header-inner`'s content height (44px at the defaults, 52.8–54px in the stress state); `.header-inner` computes `column-gap` 0; the logo's and the toggle's vertical centres are equal (±0.5).
     - Wide (768×1024, 1440×900) and short landscape (844×390, 640×360): `.brand` has no right border, padding-right 0 and margin-right 0; its font size is 24px / 20px; `.header-inner`'s gap is as in the v6.4 build.
     - Marker size m and the fret length are as AC178 at every size and state there (the divider changes only the header's inside).
     - Forced colours (`forcedColors: 'active'`, 390×844): the divider is still drawn: `.brand`'s computed `border-right-color` equals its computed `color` (CanvasText), and axe-core reports no serious or critical violation.
     - **Classic-scrollbar limit (D100), recorded, not a failure:** one non-emulated run (no `isMobile`, desktop Chromium) at 390×664, defaults: expected `header.offsetHeight` **77**, `#stLine1` 13px on 2 lines, m 26, no horizontal overflow; the result is logged in the build notes.

**v6.6: the landscape board fits Safari's visible height (D101–D107, §7i)**

Unless a test says otherwise, v6.6 tests run in Chromium from `file://`, `localStorage` cleared, phone emulation (`isMobile`, `hasTouch`), defaults, Light and Dark, at §7i's test sizes. "The v6.5 build" is the commit before the v6.6 build (`git show <v6.5 commit>:index.html`), saved to the scratchpad and rendered live beside the new build. "Simulated inset" = a CSS override that gives `.layout-short` the bottom padding the authored rule would compute with a 21px `env(safe-area-inset-bottom)` (v6.5: 21px; v6.6: unchanged, since D101 does not read it). S, R come from `app.fitShort`; m from `.mk-note`'s `r`; peg sizes from `getBoundingClientRect()`. Values below assume option b (`SHORT_S_MIN` 40); if the user picks a, the bracketed values apply.

188. **Fits.** `scrollHeight − innerHeight ≤ 0` at 844×340, 844×330, 932×350, 812×330, 700×340, 667×330, 844×365, 844×390, 932×380 and 640×360, with and without the simulated inset [a: only at 932×350, 844×365, 844×390, 932×380, 640×360; elsewhere scroll ≤ §7i's "a" column]. At 844×320: scroll 6 ±1 [a: 30], S = `SHORT_S_MIN`. No horizontal overflow (`scrollWidth − innerWidth ≤ 0`), no scroll inside `#boardWrap`, at every size.
189. **Sizes.** (S, R, m, peg height) = (42, 22, 32, 42) at 844×340; (42, 22, 29, 42) at 700×340; (40, 24, 30, 40) at 844×330 and 812×330; (40, 24, 29, 40) at 667×330; (44, 20, 32, 44) at 932×350; (44, 26, 32, 44) at 844×365 and up [a: S 44, peg 44 everywhere, R per §7i]. Always: 20 ≤ R ≤ 26, `SHORT_S_MIN` ≤ S ≤ 44, `S − m ≥ 10`, m ≥ 28, marker label ≥ 13px, fret numbers 14px, peg height = `min(44, S)`, peg width 50, pegs centred on their strings (|peg centre − string y| ≤ 0.5) and not overlapping.
190. **Only as much as needed.** Stepping the visible height at 844 wide from 300 to 400 in 1px steps (fresh page each step, so the latch does not hold), with `avail` from `app.fitShort`: S never decreases as the height grows; the board height `6·S + R` never decreases; `6·S + R ≤ avail` whenever S > `SHORT_S_MIN`; and S = 44, R = 26 once `avail ≥ 290`. (R alone is not monotonic: avail 265 gives S 40, R 25; avail 266 gives S 41, R 20.) `app.fitShort.chrome` equals the sum of the computed paddings, borders, bar height and margin (re-added in the test) and is 66 at 844×340, with or without the simulated inset.
191. **Safe area (D101).** CSSOM check: the two `.layout-short` padding rules have a bottom value of `8px` and `var(--short-y)`, with no `env(safe-area-inset-bottom)`; top, left and right keep their `max(…, env(…))`. With the simulated inset, at every fitted size, the lowest peg's bottom is ≥ 21px above the viewport bottom, and no focusable element's box enters the bottom 21px, **with the panel closed and with it open** (open: for each focusable element in `#controls`, after `scrollIntoView({block: 'nearest'})` inside the panel, its box ends ≥ 21px above the viewport bottom; the panel's bottom edge is ≥ 21px above it; the simulated inset here also sets `--sim-inset` used in place of `env(safe-area-inset-bottom)` in the panel's `max-height` on the scratch copy). With insets 0 the panel's rect equals v6.5's. AC9's 47px side insets at 844×340 and 844×330: still no board scroll, page scroll 0.
192. **Latch (D105).** At 844×340: resize to 380, 345, 390, 340 (waiting 600ms each): `app.boardKey` unchanged, no `#boardSvg` rebuild. Resize to 330: exactly one rebuild, S 40. Back to 340: no rebuild. Rotate (390×844 then 844×365): S 44, R 26. **Rotation settle (automated approximation):** 3 times, 390×844 → 844×300 → (60ms) 844×365, wait 900ms: each time S 44, R 26, page scroll 0; then 844×400 → 370 → 365 does not rebuild. With a peg focused, a shrink to 330 does not rebuild until blur.
193. **Unchanged elsewhere.** `#boardSvg`'s markup (its `innerHTML`, compared as a string), peg rects and page scroll equal the v6.5 build's at 360×640, 390×844, 768×1024, 1440×900, 844×390, 844×365, 932×380 and 640×360 (Light and Dark). Open panel rect, internal scroll and Export button position equal v6.5's (Chromium, insets 0) at 844×340, 844×330, 932×350 and 640×360. PDF bytes equal AC164's hashes. Script diff limited to `SHORT_S_MIN`, `geometry()`'s short branch, the fret-number `y`, the landscape peg line in `render()`, the 400ms rotation re-read in the resize handler and the `fitShort: null` state field; the CSS diff limited to the two `.layout-short` bottom paddings and the panel's `max-height`.
194. **Accessibility.** axe-core (no serious or critical) at 844×340 and 844×330, Light and Dark, panel closed and open; forced colours at 844×330. Every peg ≥ 40×50 [a: 44×50] and ≥ 24×24 (WCAG 2.5.8); every other control in the bar ≥ 44×44 as before.
195. **Regression.** All suites in `/tmp/claude-0/s/924926543015/scratchpad/` pass: `ac.js`, `ac3.js`–`ac6.js`, `ac61.js`–`ac65.js`, `hov61.js`, `axe5.js`, `axe6.js`. Only checks that hard-code short-landscape page scroll at < 356px heights (`ac65.js` AC180's 844×340, 700×340, 667×330 values) or a 44px landscape peg at those heights are amended to AC188/AC189's values (v6.5 copies kept as `*.v65.js`). A new `ac66.js` covers AC188–AC194, plus no console errors and no network requests. AC35's/AC65's/AC160's known load-race flakes are rerun, not ignored.
196. **Screenshots and the iPhone.** Before (v6.5) and after Playwright screenshots at CLAUDE.md's five sizes, Light and Dark, and at 844×340, 844×330, 844×320, 932×350 and 812×330 with the simulated inset (with the home-indicator strip shaded, as in the preview), as `docs/screenshots/v6.6-compare-*.png`. **Manual (user), iPhone Safari, landscape, bars showing:** all 15 frets and all six strings visible without scrolling; the page does not scroll; showing or hiding the bars does not make the board jump; pegs open their pickers with a normal tap; the fret numbers are readable above the home indicator; **rotate portrait ↔ landscape 3 times: each time the landscape board is full size for the screen (not undersized, no gap below it that a reload would fill)**; with the panel open, its last control (Export PDF) scrolls fully above the home indicator. The builder records `innerHeight`, `visualViewport.height` and `env(safe-area-inset-bottom)` from the device if the user can share them (e.g. via a temporary readout), else notes them as not verified.
197. **SPEC.** Build notes in a new §22; §7i's tables updated with the built values; the chosen option recorded in D104 and §11.

## 11. Open Questions

**v6.6: answered.** The user chose **(b) "Down to 40px"** (`SHORT_S_MIN = 40`, D104); the spec was approved and built (§22).

**Q-v6.6 (answered: b). In landscape, may the string pegs (the tuning buttons left of the board) get slightly shorter when that is the only way to fit the board on the screen?** Both options first stop reserving the strip by the home indicator (only fret numbers sit near it) and shrink the fret-number row; they differ only in what happens after. See `scratchpad/v66m/v66-preview.png`.
- **(b) Yes, down to 40px tall, landscape only, only when needed (recommended).** The board fits with Safari's bars showing on every measured iPhone size: 844×340 (strings 42px apart, markers unchanged at 32px with 14px labels, pegs 42px), 844×330 and 812×330 (strings 40px, markers 30px, **note labels drop from 14px to 13px**, pegs 40px), 932×350 (unchanged pegs). **844×320 still scrolls 6px** with option (b): below ~326px of visible height the page scrolls rather than shrinking the pegs further. (The phone heights are estimates of Safari with its bars showing, not measured on a device.) Pegs stay 50px wide; 40px is well above the 24px WCAG AA minimum (2.5.8) but below our own 44px rule (CLAUDE.md; WCAG AAA 2.5.5), so this is an exception you would be approving.
- **(a) No, pegs stay 44px.** The board keeps its size; the page still scrolls a little on most iPhones in landscape: 10px at 844×340, 20px at 844×330 and 812×330 (today 31 / 41px on a real phone). Fits only from 350px of visible height (e.g. 932×350). Taking back some of v6.5's breathing room as well would still leave 2px / 12px.

**v6.6: decided in this draft, not asked** (tell us if any is wrong):
- **The home-indicator strip is not kept empty in landscape (D101):** the card's bottom edge and the lower part of the fret numbers may sit near or under the indicator; no button or peg does. Keeping the strip empty would make the fit impossible at 844×340 even with 40px pegs.
- **Once shrunk, the board stays at the smaller size until you rotate** (D105, the portrait rule): Safari's bars hiding again does not regrow it, so it never jumps while you scroll or tap.
- **Fret numbers stay 14px;** only the row they sit in narrows (26 → 20px at most).
- **The open settings panel stops short of the home indicator** (critic, v6.6): it scrolls inside, as now, but its bottom edge no longer runs under the indicator.
- **After you rotate, the board re-checks the screen once** (about half a second later), so a half-finished rotation can't leave it too small.

**v6.5: no blocking questions.** The user chose "Soft" and "Keep 15 frets on screen" (D92), and "A · Divider" for the header (D100). The critic's review is applied (D96, D99, D94's `--fit-room`, AC176's single-rule check, AC185's per-suite list).

**v6.5: what the user should know** (stated plainly, also in AC186's iPhone check):
- **iPhone SE / 8 in portrait still scrolls**, exactly as in v6.4: with Safari's bars showing (375×548) the 15 frets don't fit even at the 24px minimum marker, so the page scrolls to the last frets, now by about 18px more (54px instead of 36px). Every 390-wide or larger iPhone fits all 15 frets on one screen.
- **In portrait the card's bottom edge is below the fold**, as before: the scale notes and Export PDF sit under the board inside the card, one scroll away. On the first screen the card frames the board on three sides, with 12px of room under the board.
- **Side room in portrait** (screen edge to the board) grows from about 21px to 27–32px (27 at 360 wide, 30 at 390, 32 at 430).
- **Landscape on an iPhone:** the board gets its card and 29px of room at each side (was 8px) from 700px wide, and the page is exactly as tall as in v6.4, so it scrolls no more than before: not at all with 356px of visible height or more (e.g. 844×365 on a 390-tall iPhone with the bars showing); 16px at 844×340, exactly as v6.4 (D96).

**v6.5: found while building** (§21):
- **On desktop the tuning value is half a size smaller (18 → 17.5px)** because the narrower 1160px column leaves its box 6px short for "Standard — E A D G B E" (D-B72). Accept, or give the tuning column a little more width (a controls-grid change outside §7h).
- **Desktop windows under ~430px wide with classic scrollbars** (D100's limit) can now rebuild the board on a scale change, because the header's height changes with the toggle's wrapping (D-B70). Phones are not affected.

**v6.5: decided in this draft, not asked** (tell us if any is wrong):
- **The divider's room scales with the screen (D100):** 10px either side of the line on a 360-wide phone, about 12px at 390, 14px (the mockup's) from 430. The mockup's 14px at every width would wrap "A · Minor pentatonic" onto two lines at 360 and 375 wide and make the header 10px taller.
- **On phones up to 375px wide the name is 15px instead of 17px** (rising to 17px at 390 and above), so the toggle keeps the width it needs. The name stays whole, bold italic, never hidden.
- **The scale name in the toggle is a step or two smaller on 390–429-wide phones** (390: 15.5 → 14px; 412: 17 → 15.5px) because the line and its room take that width. Never below 13px; the board is unaffected.
- **The line is a little darker than the other hairlines** (`--control-border` at 50–55% instead of `--border`), because at `--border`'s strength a lone 1px line almost disappears, most of all in Dark. It stays lighter than the toggle's own edge.
- **Desktop browsers with classic scrollbars, in a narrow window (under ~430px wide), show the toggle's first line on two lines and a 77px header** (the clamps read the window's width including the scrollbar). Phones aren't affected. A container-query version that avoids this was measured and kept as an option (D100).
- **Only portrait gets the divider.** Desktop and landscape keep their header as it is (their names and controls are far apart already).
- **The header is 4px taller (63 → 67px)**, because Soft's header has 10px above and below the toggle instead of 8px, as in the mockup. Keeping 8px would keep 63px and cost the board nothing at the measured sizes (the markers are the same either way), but the logo and toggle would get room only at the sides. Under a status bar (Home Screen web app) the 10px is added below it (D99).
- **To keep "A · Minor pentatonic" on one line at 360px wide, the Settings toggle's text moves 2px closer to its own border** (side padding 6 → 4px, D95), rather than narrowing the page margin round the header, shrinking the brand, or tightening the logo and brand gaps. Five alternatives were measured (§7h).
- **Landscape trades a little vertical room for side room (D96):** the bar sits 6px from the top (was 8) and 4px above the card (was 6), and the card has only 2px inside it above and below the board, so the card costs no height. The mockup's 10px / 6px would have made a 390-tall iPhone scroll in landscape.
- **Landscape phones under 700px wide keep today's edge-to-edge board** (640×360, iPhone SE's 667×375): the 15 frets need every pixel of width there.
- **Tablets get a little less card padding than desktop** (16px at 768, rising to 24px at 1200+, D97), so a 768px tablet loses 1px of marker size instead of 2 and the 8-note scales keep one row of chips.
- **All cards get 10px corners**, the settings card and the landscape panel included, not only the board card as in the mockup (D93).
- **The board card's faint shadow is on in every layout that has the card, and a little stronger in Dark** (the mockup's value is invisible on the dark page, D98).
- **At 390×844 the frets become evenly spaced** (D35): with 23px less height the slightly realistic spacing no longer fits at the full 32px marker size, and a full-size marker wins over realism, as decided in v4. Phones with about 860px of visible height or more (measured: blend at 390×860, equal at 390×856) still get it.
- **Markers in portrait shrink by 1–2px at most:** 27 → 25 at 360×640, 28 → 27 at 390×664, 32 → 31 at 430×740; unchanged at 390×844 and 390×750 (§7h).

**v6.4: no blocking questions.** The user chose "A · Brass outline" and the label "Export PDF" (D87).

**v6.4: decided in this draft, not asked** (tell us if any is wrong):
- **Hover adds a thin brass ring** (the outline looks 2.5px thick) on mouse and trackpad devices only (D89). The mockup showed no hover; v6.1's plates had none. The alternative was no hover at all.
- **The label is bold (700) at 14px**, as in the mockup (which kept the earlier label's weight).
- **`aria-label` is removed** so the accessible name is the visible "Export PDF" (D88).
- **On a 768px tablet with 7–8 scale notes the chips shift left** (by 31 / 57px) to keep at least 12px from the wider button (18px measured), rather than wrapping to a second row or overlapping it (D90). With 5–6 notes, and at every wider size, they stay centred. The "PDF ready" line never moves them. At the narrowest wide width (700px), 7 notes now take two rows; in v6.3 they ran into the button.
- **The Settings toggle and the short-landscape summary button keep their plain plates**; only Export gets the brass outline, so it is the one control by the board that reads as an action.
- Chromium draws the 1.5px border as 1px at 1×, 2× and 3×, as in the mockup the user approved. How it looks on an iPhone is left to the manual check (AC175).

**v6.3: no blocking questions.** The user named the app (D82).

**v6.3: outside the app, the user's call:** whether the repository and its folder (`guitar-scales`) are renamed, and any hosting, domain or store listing. None of it affects the build. **No trademark or domain check** has been done for "Stringshift" (as for "Neckmap", D16).

**v6.3: decided in this draft, not asked** (tell us if any is wrong):
- **Portrait brand 17px, not 20px (D84).** At 20px the longer word costs the Settings toggle 15.6px at 360 wide: the summary's first line wraps, the header grows from 63 to 73px and the markers shrink from 27 to 26px. 17px keeps every v6.2 portrait measurement. The alternatives were keeping 20px and accepting the taller header, or hiding the word below some width as v5 once did (D50), which would hide the new name on phones. Wide (24px) and short landscape (20px) keep their sizes.
- **One portrait size, not two.** The alternative was 17px below about 385px wide and 20px above (390px phones have room for 20px). One size is simpler: no breakpoint, one set of measurements, and the same brand on every phone.
- **Settings carry over (D83).** `neckmap.v1` is copied to `stringshift.v1` once, in the pre-paint script, and then deleted; a corrupt old value behaves as it did before (defaults for what is invalid). Starting everyone fresh was the alternative.
- **The PDF file name says `stringshift-…`**, and the Info `/Creator` and `/Producer` say "Stringshift" (D85).
- **History stays as written (D86):** earlier decisions, ACs and build notes keep "Neckmap"; old screenshots are not redone.
- **The tagline stays "Scales in any tuning"** and the logo artwork is unchanged.

**v6.2: no open questions.** The user chose "A · Brass & Garnet" from the mockup (D76).

**v6.2: decided in this draft, not asked** (tell us if any is wrong):
- **Roots rely on their ring against the wood (D80):** garnet alone is 1.01–2.17:1 against the rosewood (violet was 1.31–2.81, over the same five wood colours); the `#f6dfc0` ring is ≥ 5.76:1 and stays required. Roots in the open-string column are the weakest case and get their own screenshot crop (AC157).
- **The PDF glint stays at 15% white (D79)**, weaker than the screen's, so roots still print clearly darker than notes in greyscale (38 levels).
- **The root glint keeps its v6.1 size** although garnet would allow a larger one (§7e).
- **The header logo reads the marker tokens (D78)**; its slate nut, wires and strings (`#e2e8f0`, `#94a3b8`, `#cbd5e1`, from v3) are left as they are. Warming them to bone and nickel would be a small follow-up if wanted.
- **Wound strings are the closest colour to brass (ΔE00 9.2, D81)**: accepted because they are thin lines under the markers and each marker has a dark edge and a shadow; the crop in AC157 checks it.
- The PDF note edge reuses the caption brass `#7a4e12`, and the note label reuses the text brown `#2a1d14`, so no new PDF colours are added (D79).

**Out of scope for v6.2: the app's name.** The user has asked for new name ideas, and that is a separate thread; no name has been picked yet. v6.2 keeps "Neckmap" everywhere it appears today: `<title>`, the header, the storage key `neckmap.v1` (D16, D17), the PDF brand, `/Title`, `/Creator` and file names (§7a). A rename will get its own spec change, which must also decide whether saved settings under `neckmap.v1` carry over.

**v6.1: open question** (the proposed answer stands unless the user objects):
1. **Root sheen (D70).** The mockup's soft sheen on root squares would put about 26% white under the label (3.5:1, below AA). Proposed: keep the violet and shrink the sheen to a small glint in the top-left corner, with the edge shade giving the dome. The alternative is a darker violet for roots (`#6d28d9`-ish) so a larger sheen fits, which changes the root colour everywhere (AC38).

**v6.1: decided in this draft, not asked** (tell us if any is wrong): the 13px minimum for the shrinking text, phones included (the user chose "shrink … to a readable minimum, about 13px"; the selects themselves stay 18px, so iOS never zooms on focus, and the field labels were already 13px); no padding on the tab tray, so header heights stay as v6; the PDF's root glint is weaker than the screen's so roots stay darker than notes in greyscale (§7d); a `MARKER_LITE` switch falls back to v6's static marker shadow if the drop filter is slow on iPhone; in forced-colours mode the selects show their own text; the light brass key is lightened 12% at the top, not 22%, for AA (D71); the short-landscape summary button becomes a plate like the Settings toggle, though the mockup didn't show it (§7d); the tagline shrinks and wraps like the other targets rather than hiding; plate and tray edges are decorative (identified by their text, as the v6 text tabs were), while the field wells keep a 3:1 bottom rule; the PDF uses opaque shadings (no transparency) and no drop shadow; the PDF header logo stays flat; cards, header and panel stay flat.

**v6: no open questions.** Resolved by the user:
1. **PDF look (D68): "Match the new look."** The PDF moves to the parchment-and-brass look: warm off-white page `#fbf8f2`, brown text, brass captions, a light warm board face, mint notes and violet roots, Times-Italic brand and Times-Bold title, Helvetica labels. Same two pages and layout. New palette and font checks (AC86, AC92, AC93, AC97); the bytes are deterministic and their hashes are recorded in §16 at build time (AC121).
2. **Phone Export placement (D67): "Below the board."** In portrait the quiet PDF button stays at the right of the scale-notes row under the board, one scroll away; nothing moves into the header.
3. **Dark-mode pegs (§7c "Pegs"): "Stay dark."** Dark pegs stay dark with light letters, in warm espresso: `--peg-bg` `#2e231a`, `--peg-bg-hover` `#3a2d22`, `--peg-text` `#efe5d6` (12.29:1). Light pegs unchanged.

**v6: decided in this draft, not asked** (tell us if any is wrong): the paper grain shows on the page only, not on cards, so card text sits on a flat colour with exact contrast (D61); no headline (user); mockup A (user); Export PDF as a small button by the board (user); field labels at 13px rather than the mockup's 12px (D62); header glass at .92 rather than .86 (D60); the pegs keep a filled pill (D63); the header logo keeps its colours (§7c); in the PDF, Times-Bold rather than Times-Roman for the title, and no Times-Roman at all (§7c "PDF paper"); the dark peg fill is 1.17:1 against the card, accepted because the peg's letter (12.29:1) identifies it (§7c "Pegs").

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
- **D-B16. Theme tokens only.** The glow flood, chip glow and marker shadow use tokens (`--root-glow`, `--marker-shadow`, `--board-shadow`). The logo's nut and strings moved from cream to slate tones. The tagline uses `--text` (at 85% opacity) so it holds contrast over the glass. **v6:** the chip glow goes (D65); the tagline is `--muted` serif italic, 4.97:1 at worst over the .92 glass (§7c). The peg border is transparent, since the dark peg fill is itself the boundary.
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
- **D-B26 (Theme field order in portrait).** D32 put the theme field last in the card; D48 puts Export PDF last. In portrait the theme field is now inserted before the Fret sweep fieldset, so the order is …Spelling, Theme, Fret sweep, Export PDF. **v5.1:** the fret sweep is removed (D58); its part of this note no longer applies. **v6:** Export PDF leaves the card (D67), so the theme field is last again.
- **D-B27 (caption spacing).** PDF captions use character spacing **0.6**, not 0.8: at 0.8 `pdftotext` splits the words ("S CA L E NOTES", "P O S IT IONS"), failing AC87. The summary line uses 2pt word spacing (`Tw`), because poppler merges single-letter words at normal spacing ("ACDEG"), even in reportlab's output.
- **D-B28 (AC92 "non-white").** The specified board face alone covers about 27% of page 1, so "less than 25% non-white" is read as "visibly inked": any channel below 230. Measured: 29% of pixels differ from pure white, under 25% are inked.
- **D-B29 (♭/♯ extraction).** Poppler applies `/ActualText` only to text drawn inside the span, so each vector glyph also draws an invisible stand-in character (render mode 3, `Tz`-scaled to the glyph's advance). `pdftotext` now reads "1 ♭3 4 5 ♭7".
- **D-B30 (click timing).** The first click of the next step lies on the already-fixed boundary, so the 25ms tick schedules it ahead like any other beat (otherwise it would be up to one tick late). Clicks scheduled for the future are stopped on Pause, Stop and a direction change. Play schedules its first click before rendering. Measured with the stub: every click within 1ms of its ideal time.
- **D-B31 (sweep render).** `render('sweep')` reuses the last geometry (`app.geo`), so a step can never rebuild the board or apply a pending height change before the D37 debounce. If the layout changed, it falls through to a full render.
- **D-B32 (header bar).** In short landscape only the summary button shrinks (`flex: 1 1 0`); brand, transport and theme toggle are `flex: none`. Without it the theme toggle was pushed 8px off-screen at 640×360 while playing.
- **D-B33 (Export button style).** Full card width, outlined in `--accent` with accent text (fills on hover) rather than a solid accent bar, which dominated the wide card. **v6:** superseded by D67; the user still found it too dominant.
- **Spec corrections found while testing:**
  - AC90 says Position 1's roots are at fret 5 on strings 6, 4 and 1. String 4 fret 5 is G; the root on string 4 is **fret 7**. The PDF draws roots at s6 f5, s4 f7, s1 f5, and the test checks that.
  - AC98 asks the short bar's summary to ellipsize at 844×390. With the sweep stopped, "A · Melodic minor (ascending) · Open G sus4 (DGDGCD)" fits there, so nothing is cut. The test accepts "fits, or is truncated with an ellipsis"; it does truncate at 640×360 and at 844×390 while playing.
  - AC105 "typing abc": Chrome's number input won't accept letters, so the test commits an empty value, which is what the field holds then. It restores the previous value.
  - AC99–AC102 "revealed = 0–15": frets 4, 6 and 11 hold no notes in A minor pentatonic, so the tests compare with the frets that hold notes, plus `sweepFret()` where those sets coincide.
- **Reviewer fixes (after the v5 build):**
  - **D-B34.** The click resumes the AudioContext whenever it isn't `running`; iOS reports `interrupted` after a lock, a call or an app switch, and the click would otherwise stay silent until reload.
  - **D-B35.** When the context is not yet running, the count-in starts 350ms ahead instead of 100ms, and the click scheduler waits for the clock to run, so the first count-in beat isn't late or bunched.
  - **D-B36.** A synchronous throw from `navigator.share` now falls back to the "Download PDF" link, like a rejection does.
  - **D-B37.** The Export button's hover fill applies only on devices that hover, so it doesn't stick after a tap on iPhone. **v6:** the hover is a colour change, still only under `(hover: hover)`.
  - **D-B38.** The paper-size check stops at locale extensions, so `de-u-ca-gregory` isn't read as Canada.
  - **D-B39.** A repeated live-region message gets a trailing no-break space so screen readers read it again. The empty export status stays rendered (visually hidden), so its announcement isn't dropped. Space with a link focused follows the link instead of toggling the sweep.
  - **Not changed:** catching up after a long timer stall still plays every step (D51 says "never skips a step"); the BPM keypad on iPhone has no Return key, so a typed tempo commits on blur; `.hint` stays 14px as the spec sets it.
- **Not verified:** WebKit and a real iPhone (AC110). Add to the iPhone checklist: lock the phone, unlock, press Play, and the click is audible: the share sheet and "Save to Files", the silent switch and mixing with other audio, locking the phone. Chromium has no `navigator.share` for files here, so the phone paths are stubbed (AC96). The reviewer pass is still to run.

### v5.1: fret sweep removed (D58)

- Removed as listed in D58. `index.html` shrank from about 2,370 to about 1,950 lines.
- **Tests (Chromium):** v2 34/34, v3 14/14 (AC42 now checks that no sweep layer, band or veiled class exists), v4 14/14, v5 AC77–AC97 plus the no-console-errors check 22/22 (AC91 and AC95 lost their sweep steps; AC98–AC108 are retired). axe-core finds no violations at 1440×900, 390×844 (card collapsed and expanded), 844×390 and 640×360, light and dark.
- **Screenshots:** `docs/screenshots/v5.1-compare-phone.png` and `v5.1-compare-landscape-desktop.png` (with the sweep vs. without).
- The iPhone checklist keeps only the PDF items: the share sheet, Save to Files and the download.

## 16. Build notes (v6)

Built by the single builder (the `reviewer` subagent pass is still to run). `index.html` gets the §7c restyle (tokens, grain, serif type, underlined fields, text tabs, flat cards and chips, double rules, the quiet PDF button by the board) and the D68 PDF (paper palette, Times headings, 11 objects). The board SVG, its geometry and the fit are untouched: `#boardSvg`'s `outerHTML` equals v5.1's byte for byte at 1440×900, 768×1024, 390×844 and 844×390 (AC122).

**Tests (Chromium, `file://`).** v2 suite 34/34, v3 14/14, v4 14/14, v5 21/21 (AC77–AC97 without AC83, which AC120 replaces, plus the no-console-errors check), v6 16/16 (AC112–AC126 plus a no-console-errors check). axe-core: no violations in 14 runs (1440×900, 768×1024, 390×844 collapsed and expanded, 360×640, 844×390 and 640×360 with the panel open; Light and Dark), and in the v5 axe runs (1440×900, 390×844 collapsed and expanded, 844×390, 640×360). No network requests. AC127: screenshots below. AC128 (real iPhone) is the user's.

**Suites changed only where a v6 note changes an AC:**
- AC4 (v2 suite): the static "no `feTurbulence`" grep skips the two `--grain` token lines (AC33's v6 note); the DOM check is unchanged.
- AC39 (v3 suite): the §7c token values, glass alpha ≥ .92, the chip edge checked against `--surface`.
- v5 suite: page streams are objects 8 and 10 and Info is 11 (§7a v6 objects); AC86 checks the four fonts, every page's `/Resources`, `pdffonts` (none embedded) and that only the brand and the page-1 title use `/F3`/`/F4`; AC92's v6 colour, corner, face, open-column and "inked < 215" checks; AC93's v6 palette, no v5 chrome colour, white only inside `/NmRoot`, and the page fill as the first operation; AC97's Times widths for "Neckmap" and all 323 titles, the four tables equal to reportlab's, `selfTest` silent; AC90's nut colour now `INK.nut`; AC95 focuses the button before it records `scrollY` (the button is under the board now, so focusing it scrolls it into view; export itself still changes nothing); AC83 is skipped as replaced.

**Decisions made while building:**
- **D-B40 (grain tile).** The tile keeps `feTurbulence` (`fractalNoise`, `baseFrequency .85`, 2 octaves, 180px, stitched) but maps the noise into alpha with an `feComponentTransfer` table (`0 0 0 a a`) after the colour matrix, so specks reach the cap without exceeding it. With a plain linear matrix the noise never got near the cap (max alpha 8/255 in Light) and the grain was invisible. Measured max alpha: 12/255 Light (cap 13.75), 22/255 Dark (cap 23.95).
- **D-B41 (portrait strip title).** The title keeps 80px clear at its right with `margin-right: 80px` and `flex-basis: calc(100% − 80px)` instead of `padding-right: 80px`. With padding, the title's box ran under the PDF button, and AC120's "overlaps no `.strip-title`" failed. It looks the same.
- **D-B42 (focus after an Export move).** `render()` notes whether `#exportPdf` or the "Download PDF" link had focus before a layout move. After the body class changes, it focuses that element if it has client rects, or else `#summaryBtn`.
- **D-B43 (panel heading).** `.panel-head h2` gets the serif style in every layout (it is only displayed in short landscape), so AC114's computed check holds everywhere.
- **D-B44 (small extras, within §7c).** The chevron stroke is 1.6px (was 2) to suit the thinner rules. The controls grid column gap is 22px (18px in portrait), so the underlined fields read as separate lines. The panel heading row has a 3px double rule under it, matching the header and the strip row. The peg pill fades its fill on hover over 150ms (0s under reduced motion).
- **D-B45 (Export status in portrait).** §7c puts the status after the strip, right-aligned. AC121 asks for the link "right under the button". In portrait the button sits on the title line, so the link appears below the chips, right-aligned under the button's column. The test accepts that in portrait.

**Spec arithmetic and test notes:**
- §7c's dark "grain worst" ratios are about 0.02 high. Over `--bg-glow` with a .09 white speck, the hex values give text 11.33 (listed 11.35), muted 5.72 (5.73), the control rule 3.45 and accent 6.50, in floating point. AC112 allows 0.025 of rounding slack against the listed values and enforces the hard floors (4.5 text, 3.0 rules) exactly. Every other listed ratio holds at 2 decimals.
- AC113's screenshot strip is x 16–88, not 16–96. With Chromium's 15px scrollbar gutter, the 1240px column, and with it the card's 1px edge, starts at x 92.5.
- AC117's "≥ 185px at 360×640" is met with phone emulation (overlay scrollbars): the toggle is **186px**. In desktop Chromium, where a classic 15px scrollbar gutter is reserved, it is **171px**: DejaVu Serif Bold "Neckmap" at 20px is 104px wide. On iPhone, Iowan Old Style is narrower, so the toggle will be wider. The toggle is exactly 44px tall at both widths (AC117).
- AC121's word-position check exempts the page-1 title by its band (yMin 60–85pt), because pdftotext splits it into words.
- **Rendered serif here:** **DejaVu Serif** (Linux test environment; Iowan, Palatino, Georgia and Noto Serif are not installed). No DejaVu Serif Italic or Bold Italic is installed, so the italic brand, tagline, footer and panel heading are Chromium's synthetic oblique of DejaVu Serif (Bold). Screenshots therefore don't show the iPhone's Iowan Old Style (AC128).
- **AC113 scroll trace (recorded):** a 1000px scroll (20 × 50px wheel steps) at 390×844 with the card expanded gives 48 `Paint` records, 47 `RasterTask`s and 29 frames in v6, against 28, 152 and 22 in v5.1. Dropping v3's `background-attachment: fixed` cut raster work by about two thirds. The remaining paints are whole-document display-list records (layer 0), mostly the sticky blurred header as content passes under it; the trace does not single out the page background as being repainted per frame.

**PDF reference values (AC121)**, defaults (Standard, A, Minor pentatonic, Notes, Auto), `date: new Date(2026, 11, 18, 9, 30)`:
- Letter: **82,436 bytes**, SHA-256 `827e03a0adf0f6322e68a0645cc0b15aa5d554eee316b1a1fce3dfdd7cdc70f9` (= `docs/sample-export.pdf`).
- A4: **85,967 bytes**, SHA-256 `7cd3781c0af25ebaa9a6cc2f2514a9f79e15571f9fb34d9057a5f869b988f279`.
- v5.1 Letter for comparison: 82,012 bytes, `e4a6e0bc…5266dd` (differs, as required). The bytes are identical at 390×844 and 1440×900, in Light and Dark, and across two calls.
- `TIMES_ITALIC_WIDTHS` and `TIMES_BOLD_WIDTHS` were generated by a script from `reportlab.pdfbase._fontdata.widthsByFontGlyph` (reportlab 5.0.1) over WinAnsi codes 32–126, 0x96, 0x97 and 0xB7, and pasted into the data tables. The same script reproduced the two existing Helvetica tables exactly. `textWidth('Neckmap', 'F3', 10)` = 37.21 and `textWidth('A · Minor pentatonic', 'F4', 10)` = 89.44.

**Files.** Before/after (v5.1 vs v6, Light and Dark):
- `docs/screenshots/v6-compare-desktop-1440x900.png`
- `docs/screenshots/v6-compare-tablet-768x1024.png`
- `docs/screenshots/v6-compare-phone-portrait-390x844.png`
- `docs/screenshots/v6-compare-phone-portrait-390x844-expanded.png`
- `docs/screenshots/v6-compare-phone-portrait-360x640.png`
- `docs/screenshots/v6-compare-phone-landscape-844x390-panel.png`
- `docs/screenshots/v6-compare-phone-landscape-640x360.png`
- Strip-row crops: `v6-compare-strip-1440.png` and `v6-compare-strip-390.png`.

PDF:
- `docs/sample-export.pdf` (Letter).
- `docs/screenshots/v6-pdf-page1.png` and `v6-pdf-page2.png` (Letter, 100 dpi), and `v6-pdf-a4-page1.png` and `v6-pdf-a4-page2.png`.
- Before/after: `v6-pdf-compare-page1.png` and `v6-pdf-compare-page2.png`.

**Not verified here:**
- WebKit and a real iPhone (AC128): Iowan Old Style, the grain's look and scroll smoothness, native pickers, the share sheet, and Save to Files.
- The `@supports not (backdrop-filter)` fallback path is only checked statically (AC49).
- The reviewer pass has not run yet.

### v6 reviewer fixes

- **D-B46.** `option` and `optgroup` take `--surface` and `--text`, so the open dropdown list stays readable on desktop in dark mode. The underlined selects have a transparent background, which some desktop browsers copy into the popup. Phones use the native picker.
- **D-B47.** The short-landscape summary button is a flex row: the text truncates and the ▾ chevron never gets cut off.
- **D-B48.** Below 375px wide, line 1 of the portrait Settings toggle is 16px so that "A · Minor pentatonic" fits at 360.
- **D-B49.** A tab group's legend gets a 4px bottom margin; a legend isn't a flex item, so the field gap didn't reach it.
- **D-B50.** The peg hover fill only applies on devices that hover, so it doesn't stick after a tap on iPhone.
- **Not changed (reviewer, low):**
  - In portrait, the fallback "Download PDF" link appears below the chips (D-B45).
  - The short-landscape panel scrolls to reach Export at 640×360.
  - In portrait, the peg focus ring may be clipped at the top, as before v6.
  - Grain and scroll smoothness on a real iPhone are not verified (AC128).
- **Test note.** AC35 (reload restores the settings) fails about 1 run in 20 in headless Chromium on `file://`, for v5.1 as well. Storage holds the new values, but a reload a few milliseconds after the last write sometimes reads the store before the write lands. It is a test-timing artifact, not an app bug. After the fixes: v2 34/34 (four reruns clean), v3 14/14, v4 14/14, v5 21/21, v6 16/16.

## 17. Build notes (v6.1)

Built by the single builder from the approved §7d (Q1, the root glint, stands as specified). Reviewed afterwards; see "v6.1 reviewer fixes". `index.html` gets the §7d tokens, the dome/drop-shadow/rim markers, the `.sel` wells with overlay values, the tray and brass key, the plates, the peg bevel, the domed chips, `fitText()` with its `ResizeObserver`, and the shaded PDF markers (objects 12–15). `#layer-board` is byte-identical to v6's at 1440×900, 768×1024, 390×844 and 844×390 (AC122 as amended).

**Tests (Chromium, `file://`).** v2 suite 34/34, v3 13/13 (AC40 retired, see below), v4 14/14, v5 21/21, v6 16/16, v6.1 (`ac61.js`) 17/17 (AC129–AC143, AC147 and a no-console-errors check). axe-core: 14/14 runs clean in `axe6.js`, 8/8 in `axe5.js`; AC138 adds a clean run with forced colours. No network requests. AC35 did not flake in this run. AC146 (iPhone) is the user's.

**Suites changed only where AC144 amends an AC** (the v6 copies are kept as `ac3.v6.js`, `ac5.v6.js`, `ac6.v6.js`):
- AC40 (v3 suite): retired with a SKIP line; AC131 replaces it.
- AC82 (v5): line 2 must not ellipsize, stays on one line at 13–14px, toggle height unchanged; run with phone emulation (D-B51).
- AC92 (v5): the note probe moves to 0.75 × radius right of centre (AC143).
- AC114 (v6): serif check on `#presetVal`/`#keyVal`/`#scaleVal`; the selects stay 18px; fit-target sizes use AC137's range; the Export label is `--text`.
- AC115/AC116/AC119/AC120 (v6): the underline, transparent and flat checks are retired in favour of AC132; focus rings, 44×44, arrow keys, placement and order are kept.
- AC117/AC118/AC122 (v6): plates instead of underlined fields; 360-wide checks run with phone emulation (D-B51); AC122 compares `#layer-board` with v6.
- AC123/AC125 (v6), changed because D69 supersedes them: text on the checked tab is checked against the key's three stops, the field rule is read from `.sel`, plate edges are decorative (as §7d says), and the transition check reads `.sel`.

**Decisions made while building:**
- **D-B51 (Settings toggle padding, 360 wide).** In this environment's DejaVu Serif Bold, "A · Minor pentatonic" is 150.7px wide at 13px. With §7d's `padding: 2px 10px` and 8px gap, line 1 had 140px at 360×640 (overlay scrollbars), so it wrapped and the header became 73px, which breaks AC137, AC139 and AC147. The portrait toggle uses **`padding: 2px 6px` and `gap: 4px`**, which leaves 152px, so line 1 fits on one line at 13px and the header stays 63. With a classic 15px desktop scrollbar gutter at 360 (not a real phone) the box is 137px, line 1 still wraps and the header is 73px. So the 360-wide checks run with phone emulation, as AC117 already did in v6. Iowan Old Style on iPhone is narrower than DejaVu, so there is more room there.
- **D-B52 (tray padding).** AC132 says `.seg-opts` padding 2px, but §7d and AC147 say 0. The build uses **0**, and ac61 tests 0.
- **D-B53 (root-chip glint).** §7d's `circle 4px at 30% 12%` ends at y 8.1px. The label's Range box in a root chip starts at **y 7.5px**: §7d's 8.5px was the note chip's (36px box) value and the middle-50% band, not the line box. AC131 measured 4% white over the label, with the label at 5.32:1. The build uses **`circle 3px at 30% 9%`**, which ends at y 6.1px, so there is 0 white over the label and it stays 5.70:1.
- **D-B54 (forced colours).** In forced-colours mode the brass key's gradient is dropped, and v6's underline was a box-shadow, so the selected tab was invisible, as it already was in v6. axe also flagged the checked tab and the pegs. Under `@media (forced-colors: active)` the checked tab is now `Highlight`/`HighlightText` and the pegs `Canvas`/`CanvasText`, with `forced-color-adjust: none`. axe is clean with forced colours.
- **D-B55 (small things).** The short-landscape Export plate loses v6's −6px left margin, which aligned the borderless text, so the plate lines up with the fields. Plates have no hover change (§7d gives none); v6's bottom-rule hover on the toggle and summary went with the rule. `option`/`optgroup` set `-webkit-text-fill-color: var(--text)` so the open list doesn't inherit the select's transparent fill. Position-box roots in the PDF now go through `c.marker()` (one `/MkR` form, as AC141 requires); the label positions are unchanged. `app.renders` counts `render()` calls (test hook).
- **Drop-filter region.** It is 3px beyond the shape, as AC130 requires, while the root glow reaches 4px. At 3px the glow's tail is about 4% of its peak, so the clipping can't be seen.

**Measured values:**
- Marker labels (AC131, 582 labels, defaults and stress, three label modes, 390 and 1440): mint ≥ **7.63** (black alpha ≤ .111), root ≥ **5.70** (white alpha 0). Chips: note ≥ **9.72**, root ≥ **5.70** (white 0).
- Chrome (AC133), light / dark, at the text's line box: key **5.86 / 7.14** (gradient extremes 5.09 / 5.43; §7d lists 5.08, a rounding difference); plates 14.16 / 12.59 (extremes 14.04 / 12.48); pegs 10.76 / 9.33 (hover 7.99 / 8.06); wells 14.45 / 13.70; tray muted 6.01 and 5.45 glass / 6.96 and 6.59; well rule 3.65 / 4.17; key against the tray, lowest **4.35** / 4.86; focus ring against the tray 5.80 / 7.48.
- Fit: `fitText` reads at most 3 times in practice (cap 5). An unchanged render does 1 read and 0 writes. A change gives at most 2 renders, and the second writes nothing. Stress state: `#presetVal` is 13px on two lines at 1440 (250px field), 13px on one line at 360 phone, 14.5px at 390 phone; the header is 72px at 360 and 73px at 390 (line 1 wraps), and the board refits (m 26 at 360, 32 at 390). At the defaults the header is 63px everywhere in portrait and wide, and 44px in the short bar.
- **PDF (AC142)**, defaults, `date: new Date(2026, 11, 18, 9, 30)`:
  - Letter: **80,740 bytes** (cap 103,045; v6 82,436), SHA-256 `8eb0c99c8d34d36f6a4374095a30d65aaa9762c54d06e652a0783f423ee5f308` (= `docs/sample-export.pdf`, regenerated).
  - A4: **83,785 bytes** (cap 107,458), SHA-256 `13d7cb321c5807f7dbce4091f7900ce4e7ff3fdf31a57c9f2012870daa5b59dc`.
  - Diminished (W-H) Letter: 114,564 bytes. The build takes 5.6ms.
  - The bytes are identical at 390 and 1440, in Light and Dark, across two calls, and differ from v6's. The files got smaller: a form call is shorter than the path it replaces.
- PDF print: the greyscale root probes are 98 and the note probes 190–191. The lightest root pixel (outside the label) is 120 and the darkest note pixel 165. Static luma: roots ≤ 122, notes ≥ 148. The highlight shows (148,237,201 against the edge probe's 112,232,184). The smallest root-label clearance is **0.368** (position boxes); the board's is 0.39 and the chips' 0.446; the legend square has no label. `pdftotext -bbox` matches v6: 314 words, all within 0.5pt.
- Root edges in the PDF have no stroke. Whether they look jagged in Files or Preview is left to AC146.

**Performance and MARKER_LITE (AC145 trace, recorded).** Eight key changes at 390×844 in headless Chromium (software raster):

| Build | Paint | RasterTask |
|---|---|---|
| v6 | 200 events, ≈108ms | ≈290ms |
| v6.1 | ≈207 events, ≈125ms | **≈1,150ms** |
| v6.1 with `marker-lite` | ≈125ms | ≈320ms |

So the `feDropShadow` roughly quadruples raster work during the 180ms marker animations (about 140ms of raster-thread time per change, off the main thread). Main-thread paint and layout are about unchanged. **`MARKER_LITE` stays `false`**, as §7d specifies, because software raster in headless Chromium is not representative of an iPhone. If AC146 shows any stutter on key or scale changes, set `MARKER_LITE = true`: that is the one-line fallback, it costs v6's raster, and it keeps the domes and rims.

**Files.**
- Before/after (v6 vs v6.1, Light and Dark): `docs/screenshots/v6.1-compare-phone-portrait-360x640(-expanded).png`, `…-390x844(-expanded).png`, `…-phone-landscape-844x390-panel.png`, `…-tablet-768x1024.png`, `…-desktop-1440x900.png`.
- Stress state: `v6.1-compare-stress-360x640.png` and `…-844x390.png`.
- Close crops (markers in Notes and Intervals, tabs, field, plates): `v6.1-compare-crops-1440.png` and `…-390.png`.
- PDF: `v6.1-pdf-page1/2.png` and `v6.1-pdf-gray-page1/2.png`.
- Scripts in the session scratchpad: `ac61.js`, `shots61.js`, `trace61.js`.

**Not verified here:** WebKit and a real iPhone (AC146): Iowan Old Style widths, picker zoom, drop-shadow smoothness, how the PDF's clip edges look in Files. Windows High Contrast was only emulated (`forcedColors`).

### v6.1 reviewer fixes
- **D-B56 (checked tab on hover).** The tab hover rule had the same specificity as the checked rule and came later, so a hovered checked tab showed `--text` on the brass key (about 1.4–3.1:1). The hover rule now targets `input:not(:checked) + span` only; the checked tab keeps `--on-accent`. A check was added in `hov61.js` (passes in both themes).
- **Spec sync.** §7d now records the build values: toggle padding `2px 6px` with a 4px gap (D-B51), the root-chip glint `circle 3px at 30% 9%` (D-B53), tray padding 0 (D-B52). AC144 now lists the AC123/AC125 amendments.
- **Known, left as is.** A desktop browser 360px wide with a classic 15px scrollbar wraps the Settings toggle's line 1 (header 73px); phones use overlay scrollbars and fit. The marker drop shadow costs about 4× the raster time of v6 in headless Chromium; `MARKER_LITE` stays false until the iPhone check. The reviewer's alternative (a static radial-gradient shadow disc in place of `feDropShadow`) is recorded as the next option if the iPhone shows jank.

## 18. Build notes (v6.2)

Built by the single builder from the approved §7e. Reviewed: no code findings (see "v6.2 reviewer fixes").

**What changed in `index.html`** (17 lines modified and 1 deleted; nothing else):
- `:root` marker tokens per §7e: `--note-bg #e3b55f`, `--note-text #2a1d14`, `--note-ring rgba(42, 29, 20, .35)`, `--root-bg #9e2a3a`, `--root-ring #f6dfc0`, `--root-glow #e07a7a` (`--root-text` unchanged); `--chip-edge #7a4e12` with the comment "brass alone is 1.79:1 on the card"; the block comment now reads `Board colours ("Brass & Garnet", SPEC D76)`.
- `[data-theme="dark"]`: its `--chip-edge` line is deleted (dark inherits `#7a4e12`, D77).
- Header logo (D78): the dot is `style="fill: var(--note-bg)"`, the small square `style="fill: var(--root-bg); stroke: var(--root-ring)"`; no `fill`/`stroke` attributes on those two. Wood, nut, wires and strings unchanged.
- `INK` (D79): `note #e3b55f`, `noteEdge #7a4e12`, `noteText #2a1d14`, `root #9e2a3a`, `noteHi #f0d6a7`, `noteMid #e5bb6c`, `noteShade #b18d4a`, `rootSpot #ad4a58`, `rootShade #76202c`. `PDF_SHADINGS` and every drawing routine are untouched.
- Comments: `noteShape`, `marker` and `pdfLogo` say brass/garnet; the INK shading comment cites D79.
- Static search (AC148): none of the old hex values, no `rgba(5, 46, 31`, and no whole-word "mint", "violet" or "Aurora" remain.

**Baselines (AC150, AC155), captured before any edit** from `git show d6865d0:index.html` (saved as `scratchpad/v61/index.html`, script `base62.js`): `#boardSvg` `outerHTML` at 1440×900, 768×1024, 390×844, 844×390, defaults and stress, Light; PDFs (defaults, Diminished W-H in Notes and in Intervals; Letter and A4). The v6.1 defaults equal §17's (Letter 80,740 / `8eb0c99c…`, A4 83,785 / `13d7cb32…`).

**Tests (Chromium, `file://`).** v2 `ac.js` 34/34, v3 `ac3.js` 13/13 (AC40 SKIP, retired), v4 `ac4.js` 14/14, v5 `ac5.js` 21/21, v6 `ac6.js` 16/16, v6.1 `ac61.js` 17/17, `hov61.js` pass (both themes), new `ac62.js` 9/9 (AC148–AC155 plus no console errors and no network requests). axe-core: `axe6.js` 14/14 and `axe5.js` 8/8 runs with no violations; the forced-colours axe run (AC138, in `ac61.js`) is clean. AC35 did not flake this run.

**Suite amendments (AC156; the v6.1 copies are kept as `*.v61.js`):**
- `ac.js`: no change was needed. AC11 and AC12 read the colours from the computed tokens, not from literals, so they test the new pairs as written.
- `ac3.js`: AC38 expects AC149's colours, and reads the logo's dot and square through computed `fill` (D78). AC39's marker tokens and `--chip-edge` follow §7e in both themes.
- `ac5.js`: AC92's probes are `#9e2a3a` / `#e3b55f`. In AC93, the old marker colours and v6.1's five stops are banned in the streams and in the shading `/C0`/`/C1` arrays.
- `ac6.js`: the marker tokens and `--chip-edge` follow §7e, and the chip-edge ratio row expects 6.77. AC119's root-chip border is `#f6dfc0`. AC121 pins the §18 hashes below. AC122 compares `#boardSvg` with v6.1.
- `ac61.js`: AC131 has AC151's minima plus the note-chip black-alpha bound (≤ .18). AC132's root-chip border is `#f6dfc0`. AC142 pins the §18 hashes and checks that the bytes differ from v6.1 too. AC141 and AC143 read `INK`, so they needed no literal changes.
- `hov61.js`, `axe5.js`, `axe6.js`: unchanged; none of them names a colour.

**Decisions made while building:**
- **D-B57 (ac62 delegates some checks).** AC151 reruns `ac61.js` AC131. AC153's greyscale render and AC155's rendered probes, forms, edges and clearance run `ac61.js` AC141/AC143 and `ac5.js` AC92/AC93 as child processes and parse their results, so no check is duplicated. AC155's NmNote check counts 39 brass edge strokes on page 1: one per board note (38) plus the legend's circle, which uses the same note shape inside `/NmLegend`.
- **D-B58 (two figures differ slightly from §7e, all floors met).**
  - Inlays: ΔE00 between brass and pearl `#b9ae9a` at .92 over the open column is 16.84 (§7e: 16.9, a rounding difference). Under the light grain stroke (`open+grain`, which AC154 also includes) it is **16.7**, the minimum. AC154 needs ≥ 15.
  - The static luma of the shading stops, computed from the 2-decimal `pdfNum` values in the file, is notes ≥ 143.4 and roots ≤ 105.4 (§7e, from the hex: 144.1 / 105.2). The gap is 38 levels; the rule needs 20.
- **D-B59 (inlay count).** AC154's rendered check finds 7 inlay circles (frets 3, 5, 7, 9, 15, and two at 12) at all three sizes, as the board has always drawn them.

**Measured values:**
- Marker labels (AC151, 582 labels, defaults and stress, three label modes, 390 and 1440):
  - note ≥ **6.80** (black alpha ≤ .111);
  - root ≥ **7.38** (white alpha 0);
  - note chips ≥ **8.60** (black alpha 0);
  - root chips ≥ **7.38** (white alpha 0).
- Shapes (AC152): every row of §7e's table matches to 2 decimals.
  - Root ring against the wood: ≥ **5.76**.
  - Note fill against the wood: ≥ **3.92** (§7e 3.91; 4.59 on the open column).
  - Root fill against the wood: 2.17 / 1.79 / 1.56 / 1.18 / 1.01 (recorded, D80).
  - Chips and PDF: light chip edge 6.77; dark chip fill at its darkest 6.35; dark root-chip ring 13.82; PDF edge 6.16 / 6.77; PDF root 6.34 / 6.96.
  - In every slot the ring is the last shape in `.mk-r`, 2px, opaque, with no filter.
- Root vs note (AC153): 3.88. Machado full severity: protanopia 4.58, deuteranopia 3.55, tritanopia 3.84 (CIEDE2000 47.1 / 35.1 / 38.3). Luma 185.0 against 78.5.
- Inlays (AC154):
  - ΔE00 to brass: screen ≥ 16.7; plain pearl stops 25.9 / 19.9 / 16.5; PDF inlay 15.2; wound string 9.2 (recorded).
  - Inlay radius is at most 9 against marker radii of 16–18.
  - No inlay centre lies on a string.
- Board (AC150): `#boardSvg` is byte-identical to v6.1 in all 8 cases. A theme change makes 0 mutations. Geometry (m, header height, board key) equals v6.1 at 390×664, 390×750, 430×740, 375×548, 360×640, 390×844, 844×390, and in the stress state at 360, 390 and 1440.
- **PDF (AC155, AC142; replaces §17's reference)**, `date: new Date(2026, 11, 18, 9, 30)`:
  - Defaults, Letter: **80,739 bytes**, SHA-256 `2eea613374a1db400e26f94fa5fe1597603a9e4b7e9a8b5501d353b54756e197` (= `docs/sample-export.pdf`, regenerated).
  - Defaults, A4: **83,784 bytes**, SHA-256 `f92b47969cdd1aa0ddf330c792007d0c4c0e6316172781fe3569a7b3ba6b3bf3`.
  - Diminished (W-H): Letter 114,563 bytes, A4 118,191. In Intervals: Letter 130,699, A4 134,352. All ≤ 150 KB.
  - Each file is 1 byte smaller than v6.1's, only because the colour number strings are shorter. The bytes are identical on two calls at 390 and 1440, in Light and Dark.
  - `pdftotext -bbox` matches v6.1 word for word in all six files: 2,268 words, all within 0.5pt.
  - Greyscale: the root probes are 78 and the note probes 185–186. The lightest root pixel (outside its label) is 104 and the darkest note pixel 160.
  - The smallest root-label clearance is **0.368** (position boxes), unchanged.

**Files.**
- Before/after (v6.1 vs v6.2, Light and Dark), in `docs/screenshots/`:
  - `v6.2-compare-phone-portrait-360x640(-expanded).png` and `…-390x844(-expanded).png`;
  - `v6.2-compare-phone-landscape-844x390(-panel).png`;
  - `v6.2-compare-tablet-768x1024.png`, `v6.2-compare-desktop-1440x900.png`;
  - stress state: `v6.2-compare-stress-360x640.png`, `…-844x390.png`.
- Close crops at 2×, 1440 and 390: `v6.2-compare-crop-frets0-12-*.png` (roots in the open column, inlays, wound strings), `…-crop-chips-*.png`, `…-crop-logo-*.png`.
- PDF: `v6.2-pdf-page1/2.png`, `v6.2-pdf-gray-page1/2.png`.
- Scripts in the session scratchpad: `base62.js`, `ac62.js`, `shots62.js`, `pdf62.js`.

**Not verified here:** a real iPhone and WebKit (AC158): how brass and garnet look on the device, roots on open strings, the saved PDF in Files and a greyscale print. Windows High Contrast was only emulated.

### v6.2 reviewer fixes
- The reviewer found no code defects; the change is colour values and comments only.
- Spec sync: the inlay ΔE00 floor in D81, §7e and AC154 now says 16.7 (the measured minimum, under the light grain stroke); the §18 change count is corrected; D79 states that §7e's stop values are normative (the `rootShade` half-way rounding).
- Recorded for a later recolour, not done now: derive the PDF shading stops from `INK.note`/`INK.root` with a small pure `mix()` helper instead of hand-written hex, so a recolour touches two values. That would change `rootShade` to `#77202c` and the PDF hashes.
- Test note: in the final run AC65 (ac4, portrait card collapse) failed once and then passed three reruns in a row; it is timing-sensitive in headless Chromium, like AC35. All other suites passed on the first run.

## 19. Build notes (v6.3)

Built by the single builder from the approved §7f. Reviewed; see "v6.3 reviewer fixes".

**What changed in `index.html`** (the rename only; nothing else):
- `<meta name="description">`, `<title>` and the header's `.brand-text` read "Stringshift" (static literals, D82).
- Pre-paint script: the D83 migration as sketched in §7f (`KEY`/`OLD_KEY`, copy the raw string only when the new key is missing, remove the old key only after the copy or when the new key exists, then read the theme from `cur`), inside the existing `try`; the comment calls `OLD_KEY` "the pre-v6.3 key". `'neckmap.v1'` is the file's only "neckmap".
- Constants: `STORAGE_KEY = 'stringshift.v1'` and `APP_NAME = 'Stringshift'` beside it. `APP_NAME` feeds the PDF brand on both pages, page 2's subtitle x, the footer, `/Title`, `/Creator`, `/Producer`, the file-name prefix (`pdfSlug(APP_NAME)`; the doc comment reads `<slug(APP_NAME)>-…`), the `selfTest` WinAnsi word, its Times-Italic width check (41.68) and every `console.assert` message prefix.
- `selfTest` gains a first assert: `APP_NAME` matches `/^[\x20-\x7e]+$/` and contains no `(`, `)` or `\`.
- CSS: `.layout-portrait .header .brand` is 17px (was 20px, D84), with a comment citing D84. Wide (24px) and short landscape (20px) unchanged.
- Static search (AC159): "neckmap" once (the legacy key in the pre-paint script); all 8 `/string\s*shift/i` matches are "Stringshift" or "stringshift.v1".

**Elsewhere:** `docs/sample-export.pdf` regenerated (Letter, defaults, fixed date; SHA-256 = the Letter defaults hash below). A repository search outside `.git`, `SPEC.md` and `docs/screenshots/` finds "neckmap" only in `index.html`. `CLAUDE.md` and `.claude/agents/reviewer.md` unchanged (they name no app).

**Baselines (AC161, AC162, AC164), captured before any edit** from `git show b514be1:index.html` (saved as `scratchpad/v62b/index.html`, script `base63.js`, output `scratchpad/base63/`): `#boardSvg` `outerHTML` and header measurements at 1440×900, 768×1024, 390×844, 360×640, 844×390, 640×360, 375×548 and 390×664, defaults and stress, Light and Dark; PDFs (defaults, Diminished W-H in Notes and in Intervals; Letter and A4). The v6.2 defaults equal §18's (Letter 80,739 / `2eea6133…`, A4 83,784 / `f92b4796…`).

**Tests (Chromium, `file://`).** v2 `ac.js` 34/34, v3 `ac3.js` 13/13 (AC40 SKIP, retired), v4 `ac4.js` 14/14, v5 `ac5.js` 21/21, v6 `ac6.js` 16/16, v6.1 `ac61.js` 17/17 (including the forced-colours axe run, AC138), `hov61.js` pass (both themes), v6.2 `ac62.js` 9/9, new `ac63.js` 7/7 (AC159–AC164 plus no console errors and no network requests). axe-core: `axe6.js` 14/14 and `axe5.js` 8/8 runs with no violations. AC35 and AC65 did not flake this run.

**Suite amendments (AC165; the v6.2 copies are kept as `*.v62.js`):**
- `ac.js` (AC1): title "Stringshift". AC35/AC36 needed no change (they read `app.state` and stub storage, not a key).
- `ac4.js` (AC65): storage key `stringshift.v1`.
- `ac5.js` (AC81, AC84, AC86, AC87, AC95, AC97 and the retired sweep checks): key `stringshift.v1`, file names `stringshift-…`, `/F3` words, page text, `/Title` and the Times-Italic word read "Stringshift".
- `ac6.js` (AC121, AC126): §19 hashes; the footer words after the brand may start +1.78pt in the v5.1 bbox comparison (the right-aligned "Page n of 2" may not); `h1` "Stringshift".
- `ac61.js` (AC142, AC143): §19 hashes, and the bytes must also differ from v6.2; AC143's bbox comparison with v6 uses AC164's exceptions.
- `ac62.js` (AC155): bbox comparison with v6.1 uses AC164's exceptions; AC150 still compares the board with v6.1 (unchanged, AC162).
- `ac3.js`, `hov61.js`, `axe5.js`, `axe6.js`: unchanged (no name or key in them).
- The shared comparison is `scratchpad/bbox63.js` (see D-B62).

**Decisions made while building:**
- **D-B60 (selfTest count).** `selfTest` has 8 asserts, all with the `` `${APP_NAME}: …` `` prefix; AC159's static check counts them. The bad-name check runs three test copies (`Bad(Name)`, a backslash, `Strïngshift`); the ASCII assert fires once in each.
- **D-B61 (375×548 line 1 grows half a step).** D84 says the toggle's text sizes equal v6.2's at 375×548. With the defaults, `#stLine1` goes from 14px to **14.5px** there, because the toggle is 2.2px wider (203.5px vs 201.3px). Header (63px) and marker size (24px) are unchanged, which is what AC161 tests; the change is only a gain. Everywhere else the portrait toggle text is as v6.2. As §7f predicted, the short-landscape summary drops one step at 640×360 with the defaults (16 → 15px) and at 844×390 in the stress state (15 → 14.5px); the bar stays 44px.
- **D-B62 (bbox matching by position).** AC164's "word for word" comparison matches each baseline word to an unused new word with the expected text and position (`bbox63.js`), not by index. Reason: in one file (Diminished W-H, Intervals, A4) `pdftotext` lists some page-2 interval labels in a different order after the subtitle grows, although every word is at its old position. All 2,268 words in the six files match: the brand words start where they did, page 2's subtitle words start **+5.81pt**, the footer words after the brand **+1.78pt**, and every other word lies within 0.5pt on all four edges. A negative control (v6.2 Letter against v6.2 A4) fails as it should.
- **D-B63 (migration test harness).** AC160 seeds storage with an init script guarded by a `sessionStorage` flag (so a reload does not reseed), spies on `Storage.prototype.setItem`/`removeItem` for `localStorage` only, and records `data-theme` with a `MutationObserver` when `<body>` is first parsed. An extra case with a dark system scheme (old key Dark, new key Light) confirms the old theme never paints.

**Measured values:**
- Header (AC161), both themes, defaults and stress. Brand 17px at 360×640, 375×548, 390×664 and 390×844; 20px at 844×390 and 640×360; 24px at 768×1024 and 1440×900. Always one line box, inside the row and the viewport, no overflow. Portrait header and marker size equal v6.2 everywhere (63/27, 63/32, 63/28, 63/24 with the defaults; 72/26, 73/32, 73/27, 73/24 in the stress state). The Settings toggle is 188.5px at 360 (v6.2: 186.3), and line 1 stays on one line at the defaults. Wide header 63px; tagline 16px on one line at 768 and 1440.
- Board (AC162): `#boardSvg` is byte-identical to v6.2 in all 10 cases. A theme change makes 0 SVG mutations. Geometry (board key, m, header height, equal/blend positions, scroll height) equals v6.2 in 13 cases, including 390×1200, 640×360 and 768×1024.
- PDF names (AC163): longest file name 83 characters (`stringshift-c-sharp-melodic-minor-ascending-f-sharp-f-sharp-f-sharp-f-sharp-e-b.pdf`) over 13,243 combinations; none cut. Page 2's subtitle ends by x **361.3** at most (§7f estimated about 366; W is 720 on Letter). `textWidth(APP_NAME, 'F3', 10)` 41.68 = reportlab.
- **PDF (AC164; replaces §18's reference)**, `date: new Date(2026, 11, 18, 9, 30)`:
  - Defaults, Letter: **80,779 bytes**, SHA-256 `f577d90b163665e8041dac3d2d4e93eebb98954edecbd827d860f5c0e327e301` (= `docs/sample-export.pdf`).
  - Defaults, A4: **83,824 bytes**, SHA-256 `400e11046facec0bd14e0779fbbe0a64ba67a5fe14167b5fa2bc38b911b37768`.
  - Diminished (W-H): Letter 114,603, A4 118,231. In Intervals: Letter 130,739, A4 134,392. All ≤ 150 KB.
  - Each file is exactly 40 bytes larger than v6.2's. The bytes are identical on two calls at 390 and 1440, in Light and Dark. Structure as AC141 (two pages, `/Size 16`, Info object 11, no filter or transparency).

**Files.**
- Before/after (v6.2 vs v6.3, Light and Dark), in `docs/screenshots/`:
  - `v6.3-compare-phone-portrait-360x640(-expanded).png` and `…-390x844(-expanded).png`;
  - `v6.3-compare-phone-landscape-844x390(-panel).png`;
  - `v6.3-compare-tablet-768x1024.png`, `v6.3-compare-desktop-1440x900.png`;
  - stress state: `v6.3-compare-stress-360x640.png`, `…-844x390.png`;
  - header crops at 2×: `v6.3-compare-header-360x640.png`, `…-390x844.png`, `…-844x390.png`, `…-640x360.png`, `…-1440x900.png` (defaults and stress at 360×640 and 640×360).
- PDF: `v6.3-pdf-page1.png`, `v6.3-pdf-page2.png` (`pdftoppm -r 100`, before and after).
- Scripts in the session scratchpad: `base63.js`, `bbox63.js`, `ac63.js`, `shots63.js`, `runall63.sh`.

**Not verified here:** a real iPhone and WebKit (AC166's manual check). Not checked: whether "Stringshift" in Iowan Old Style keeps line 1 on one line in portrait; whether settings saved by the v6.2 build at the same address carry over in Safari with no light flash; the `stringshift-….pdf` name in Files. Windows High Contrast was only emulated.

### v6.3 reviewer fixes
- **D-B64 (theme flash if only `removeItem` throws).** The pre-paint script now reads the theme before removing `neckmap.v1`, and the removal has its own `try`, as does the JSON parse. A storage that refuses only the removal keeps the saved theme on first paint (checked with `rm63.js`: old key Dark, system Light, `removeItem` throwing → Dark at first parse and in the app). The old key then stays until a later load can remove it.
- **D-B65 (static name check).** `selfTest` gains one assert: `document.title`, the meta description and `.brand-text` must contain `APP_NAME`. That makes 9 asserts (D-B60 said 8). The bad-name check in `ac63.js` filters by message, so it is unaffected.
- **Spec sync.** D84's "toggle text sizes equal v6.2's" holds except at 375×548 with the defaults, where line 1 gains half a step (14 → 14.5px; D-B61). AC159's "no neckmap outside SPEC.md and docs/screenshots/" excepts the single `'neckmap.v1'` in `index.html`'s migration.
- **Left as is.** The PDF's internal marked-content tags (`/NmRoot`, `/NmNote`, `/NmBoard`, `/NmBox`, `/NmLegend`, `/NmFlat`, `/NmSharp`) keep their old "Nm" initials. Readers never see them, and renaming them would change every hash and test for no visible gain.
- **Recorded alternative, not adopted.** The reviewer suggested copying to the new key without ever removing the old one, so going back to a v6.2 copy keeps its settings. D83 removes it; changing that is the user's call.
- All suites passed again after these fixes (ac 34, ac3 13, ac4 14, ac5 21, ac6 16, ac61 17, ac62 9, ac63 7, hov61, axe5 8 runs, axe6 14 runs). The PDF output is unchanged, since `selfTest` writes nothing to it.

## 20. Build notes (v6.4)

Built by the single builder from the approved §7g. Reviewed; see "v6.4 reviewer fixes".

**What changed in `index.html`** (CSS and the button's markup only; no JS change):
- `.export-btn` removed from the D62 small-label selector list (its comment now says the button left the group in v6.4). The shared plate rule (`.export-btn, .settings-toggle, .summary-btn`) and its `:active` rule are untouched.
- The existing `.export-btn` block ("Export PDF (SPEC D67, §7d)") is **replaced in place** by §7g's block, followed directly by the `@media (hover: hover) { .export-btn:hover:not(:active) { … } }` ring. No other `.export-btn` rule was added; `.export-btn svg`, the layout placement rules and the reduced-motion rule are unchanged.
- `.layout-wide .strip-row`: `grid-template-columns: minmax(0, 1fr) minmax(0, auto) minmax(128px, 1fr); column-gap: 12px` (edited in the existing rule, with a comment citing D90).
- `.layout-portrait .strip-title`: `flex-basis: calc(100% - 136px); margin-right: 136px` (was 80px; edited in place).
- Markup: `<button type="button" class="export-btn" id="exportPdf">` (no `aria-label`), span text "Export PDF". The icon is unchanged.
- The CSS section comment "STRIP ROW: scale notes + the quiet Export button" now names the v6.4 button.

**Baselines (AC167, AC171, AC173), captured before any edit** from `git show 4c03398:index.html` (`scratchpad/v63b/index.html`, script `base64.js`, output `scratchpad/base64/`): `#boardSvg` `outerHTML`; header height, marker size, chip rows and `#strip`'s rect at 1440×900, 768×1024, 700/710/750/760×900, 390×844, 360×640, 844×390, 640×360, 375×548 and 390×664 (defaults, stress, 8 chips, 7 chips; Light and Dark); the Settings toggle's and summary button's computed plate styles; PDFs. The v6.3 defaults equal §19's (Letter 80,779 / `f577d90b…`, A4 83,824 / `400e1104…`).

**Tests (Chromium, `file://`).** v2 `ac.js` 34/34, v3 `ac3.js` 13/13 (AC40 SKIP, retired), v4 `ac4.js` 14/14, v5 `ac5.js` 21/21, v6 `ac6.js` 16/16, v6.1 `ac61.js` 17/17 (including the forced-colours axe run), `hov61.js` pass (both themes), v6.2 `ac62.js` 9/9, v6.3 `ac63.js` 7/7, new `ac64.js` 9/9 (AC167–AC173 plus no console errors and no network requests). axe-core: `axe6.js` 14/14 and `axe5.js` 8/8 runs with no violations; the forced-colours axe runs in `ac64.js` (AC169) report none. AC35 and AC65 did not flake this run.

**Suite amendments (AC174; the v6.3 copies are kept as `ac6.v63.js`, `ac61.v63.js`):**
- `ac6.js` AC114: `#exportPdf` leaves the small-label check; its "not serif" check stays. AC120: no `aria-label`, text "Export PDF", width ≤ 128, 14px, `text-transform: none`, border 1px or 1.5px, colour `--accent`; the no-overlap check also runs at 768×1024 with 7 chips (it already ran with 8).
- `ac61.js` AC132: for `#exportPdf` only, border 1px/1.5px `--accent` and colour `--accent`; toggle and summary as before. AC133: the toggle plate keeps 14.04 / 12.48; `#exportPdf`'s brass text line box is a hard check ≥ 6.16 / 7.16 (measured 6.35 / 7.49; extremes 6.16 / 7.16).
- No other suite named the old label or the `aria-label`; they ran unchanged.

**Decisions made while building:**
- **D-B66 (the body's HTML comment kept).** The `<!-- Scale notes and the quiet Export PDF button (SPEC D67) … -->` comment inside `<body>` still says "quiet". It was left as is so that AC173's "the only markup change in `<body>` is the `aria-label` and the span text" holds exactly (`ac64.js` compares the two bodies after applying just those two changes). Only the CSS section comment was updated.
- **D-B67 (AC171's 700×900 exception covers the stress state).** The stress state (C# Melodic minor) has 7 chips, as Melodic minor does. At 700×900 both are two rows in v6.4 (v6.3: one row, its button overlapping the last chip), which is §7g's case; `ac64.js` applies the exception to any 7-chip state at 700×900. Every other size and state has v6.3's row count.
- **D-B68 (AC169's "background behind the button").** `ac64.js` takes the nearest ancestor whose background colour has non-zero alpha, falling back to the system `Canvas` colour. In forced colours at 1440×900 the board card's background computes as fully transparent `rgba(255, 255, 255, 0)`, so the comparison is with `Canvas` (white, Light emulation; black, Dark). The border (`rgb(0,0,0)` / `rgb(255,255,255)`, 1px) differs from it and from the button's own (transparent) fill in every case.

**Measured values:**
- Button 121.9 × 44px in every layout and theme (v6.3: 77.7), one line, `scrollWidth ≤ clientWidth`, no horizontal overflow (AC171, 52 cases). Border computes as 1px (Chromium), solid, `--accent` on all sides; text, icon stroke `--accent`; 14px, 700, system sans.
- States (AC168): rest `--plate-shadow`; hover `--plate-shadow` + `0 0 0 1px --accent`, rect unchanged; pressed `--plate-pressed`, `translateY(1px)`, border kept, no ring; reduced motion: `transform: none`, transitions 0s; touch (390×844): `(hover: hover)` false and no ring after a tap; keyboard focus 3px solid `--focus`, 2px offset.
- Contrast (AC170): Light text 6.82 / 6.16, line box 6.35, border vs surface 6.77, vs plate 6.16, pressed band 5.19, focus 6.77. Dark 7.16 / 8.22, line box 7.49, 8.22, 7.16, pressed band 8.63, focus 8.22.
- Wide gaps (AC171): 1440×900 with 8 chips 216.5px clear; 768×1024 defaults 39.0px, 7 and 8 chips 18.1px, one row; 700×900 8 chips two rows (as v6.3), 43.0px clear. With the status shown (768 defaults/7/8 chips, 1440 and 700 with 8 chips) chip rows and `#strip`'s rect are unchanged; with the defaults at 1440 and 768 the strip is centred in the row (±1px).
- Portrait: the title's box ends 14.1px left of the button at 390 and 360 (card collapsed and expanded); title one line; no chip overlap; header and marker size equal v6.3's.
- Status line (AC172): right edges equal (0.00px) at 1440, 768 and 390; left edges equal at 844 (panel); the link fires one download; at 768 with 8 chips the chips stay on one row and in place.
- Nothing else (AC173): `#boardSvg` identical to v6.3 in 10/10 cases; a theme change makes 0 mutations in `#layer-board`; PDF Letter 80,779 `f577d90b…` and A4 83,824 `400e1104…` (= §19); `docs/sample-export.pdf` not regenerated, still the Letter hash; `#stripRow`'s children (`#strip`, `#exportPdf`, `#exportStatus`) unchanged; AC70–AC72, AC95, AC120 and AC163 pass.

**Files.** In `docs/screenshots/`:
- Before/after (v6.3 vs v6.4, Light and Dark): `v6.4-compare-phone-portrait-360x640(-expanded).png`, `…-390x844(-expanded).png`, `v6.4-compare-phone-landscape-844x390(-panel).png`, `v6.4-compare-tablet-768x1024.png`, `v6.4-compare-desktop-1440x900.png`.
- Strip-row crops at 2×: `v6.4-strip-1440x900.png`, `v6.4-strip-768x1024-8chips.png`, `v6.4-strip-390x844.png`, `v6.4-strip-360x640.png`; open-panel crops: `v6.4-panel-844x390.png`, `v6.4-panel-640x360.png`.
- `v6.4-states-1440x900.png` (rest, hover, pressed, keyboard focus; Light and Dark); `v6.4-forced-colours.png` (1440×900 and 844×390 panel, with and without focus, Light and Dark emulation).
- Scripts in the session scratchpad: `base64.js`, `ac64.js`, `shots64.js`, `runall64.sh`.

**Not verified here:** a real iPhone and WebKit (AC175's manual check): how WebKit draws the 1.5px border at 3×, whether the label fits on one line in SF Pro (expected narrower than DejaVu Sans Bold), no hover ring after a tap, the visible press and the share sheet. Windows High Contrast was only emulated (`forcedColors: 'active'`).

### v6.4 reviewer fixes
- The reviewer found no functional defect.
- **Stale comments fixed.** The markup comment no longer calls the button "quiet" (it now cites D87), and the portrait strip-row comment says "Export PDF". `ac64.js`'s body comparison accepts that comment change, so D-B66 no longer applies.
- **JS unchanged, verified.** The pre-paint script and the main script are byte-identical to 4c03398's; v6.4 changes only CSS, the button markup and two comments.
- **For the iPhone check (AC175).** iOS Safari may not apply `:active` to a tapped button unless a touch listener exists, so the pressed shadow and 1px shift may not show on tap (a pre-existing limit, shared by the Settings toggle and summary plates). If the user sees no press, the fix is one passive `touchstart` listener on `document`; it is not added now, because it is a JS change outside the approved spec.
- **Recorded, not changed.** The 128px button width is a measured fit (121.9px in the test font), not enforced by CSS. A shared `--export-w` token used for `max-width`, the grid column and the portrait title margin would enforce it; this is noted for a later pass.

## 21. Build notes (v6.5)

Built by the single builder from the approved §7h (D92–D100, AC176–AC187). Reviewed; see "v6.5 reviewer fixes".

**What changed in `index.html`** (values edited in the existing rules; no second unconditional rule for any selector and property):
- Tokens (D93): `--page-x`, `--header-y`, `--header-gap`, `--card-radius`, `--board-pad-top`, `--board-pad-portrait`, `--fit-room`, `--board-pad-wide`, `--app-max`, `--short-x`, `--short-y`, `--short-gap`, `--board-pad-short`, `--divider-x`, `--card-shadow` and `--divider` in `:root`; `--card-shadow` and `--divider` again in `[data-theme="dark"]`. The pre-JS fallback `--header-h` is 67px (was 63; JS overwrites it on the first render, D-B73).
- `body` side padding `max(var(--page-x), env(…))`; the full-bleed header's side margins and padding follow it; header padding `calc(var(--header-y) + env(safe-area-inset-top)) … var(--header-y)` (D99).
- `.app` and `.header-inner` base rules: `max-width: var(--app-max)` (was 1240px; short landscape keeps its `max-width: none`).
- The dead `.layout-portrait .header { margin-bottom: 12px }` rule is deleted; the remaining one (was 6px) is `var(--header-gap)`.
- `.layout-portrait .header .brand` (the D84 rule, edited): fluid `clamp(15px, calc(15px + (100vw - 375px) * 2 / 15), 17px)`, `align-self: stretch`, `padding-right` / `margin-right: var(--divider-x)`, `border-right: 1px solid var(--divider)`; `.layout-portrait .header-inner { gap: 0 }` (was 8px); `.layout-portrait .settings-toggle` padding `2px 4px` (D95).
- `.controls` and `.board-card`: `border-radius: var(--card-radius)`; `.board-card` `box-shadow: var(--card-shadow)` (was none). The short-landscape panel is `.controls`, so it gets 10px.
- `.layout-portrait .board-card { padding: var(--board-pad-portrait) }`; new `.layout-wide .board-card { padding: var(--board-pad-wide) }` (in a new "LAYOUT: WIDE" section).
- `@media (min-width: 700px)` block after the base short-landscape rules: `.layout-short` padding `--short-y` / `--short-x`, `.layout-short .header` margin-bottom `--short-gap`, `.layout-short .board-card` padding `--board-pad-short`, `--surface`, 1px `--border`, `--card-shadow`. The v6.4 base rules stand below 700px.
- Script: `setup()` pins `E.boardCard`; `geometry()`'s portrait branch computes `above` (header margin-bottom + card border-top + card padding-top) and `room` (`--fit-room`) from the computed styles and records `app.fitChrome = [above, room]`; `fitChrome: null` is declared in the app state object (D-B74). The pre-paint script is byte-identical to b154644's.

**Baselines.** `git show b154644:index.html` was saved byte-identical (checked with `cmp` against the working copy before the first edit) as `scratchpad/v65b/v64.html`; `ac65.js` and `shots65.js` render it live beside the new build wherever an AC compares with "the v6.4 build" (scroll heights, board bottoms, `#boardSvg` markup, panel rects, chip rows, tokens and control styles, header gaps).

**Tests (Chromium, `file://`, one sequential run).** `ac.js` 34/34, `ac3.js` 13/13 (AC40 SKIP, retired), `ac4.js` 14/14, `ac5.js` 21/21, `ac6.js` 16/16, `ac61.js` 17/17, `hov61.js` pass, `ac62.js` 9/9, `ac63.js` 7/7, `ac64.js` 9/9, new `ac65.js` 12/12 (AC176–AC184, AC187, no console errors, no network). axe-core: `axe5.js` 8/8 and `axe6.js` 14/14 runs with no violations; `ac65.js` AC184 adds 28 runs (five sizes plus 844×340 and 640×360, Light and Dark, portrait collapsed and expanded, short landscape with the panel open, forced colours at 1440×900 and 390×844) with no serious or critical violation. AC160 (`ac63.js`, the migrate-then-reload case) failed once while `ac65.js` ran in parallel and passed alone and in the sequential run (a load-race flake of the AC35 kind; checked by hand: the reload keeps the migrated settings in both builds). AC35 and AC65 did not flake.

**Suite amendments (AC185; v6.4 copies kept as `ac3.v64.js`, `ac4.v64.js`, `ac6.v64.js`, `ac61.v64.js`, `ac62.v64.js`, `ac63.v64.js`, `ac64.v64.js`).** As AC185 lists, plus the extra edits below (D-B70–D-B72):
- `ac4.js`: AC70 m 27 / 32 / 31, board bottom ≤ `innerHeight − 12` (+1); AC75 latch 28 → 27. **Extra (D-B70):** AC70–AC72 and AC75 run with phone emulation.
- `ac6.js`: AC117 `.st-lines` ≥ 151 and line 1 on one line at 360; AC118 67; AC119 10px, controls `none`, board card `--card-shadow`; AC122 `#boardSvg` comparison dropped, fit values from AC178. **Extra (D-B70):** AC118 and AC122 run every portrait size with phone emulation; AC117's desktop-scrollbar row at 390 is recorded, not checked.
- `ac61.js`: AC139 67, stress bound `s.hh − 67`, key compared with the run's own defaults key; AC147 67. **Extra:** AC132's card shadow (D-B71) and AC137's 1440 "at max" for the tuning value (D-B72).
- `ac62.js`: AC150's `#boardSvg` comparison only at 640×360 (base62 has no 640×360 entry, so the v6.1 build is rendered live there). **Extra:** AC150's "geometry equals v6.1" list runs only at 640×360; elsewhere (header, m) must be AC178's / AC181's values.
- `ac63.js`: AC161 brand sizes 15 / 15 / 17 / 17, `expect` per AC185, v6.2 comparison dropped, `.st-lines` ≥ 151, wide header 67; AC162 `#boardSvg` only at 640×360. **Extra:** AC162's "geometry equals v6.2" list only at 640×360, AC178 values elsewhere.
- `ac64.js`: AC171 portrait header and m from AC178 (8 chips: header per AC179, m from D94's formula with the measured header); AC173 `#boardSvg` only at 640×360 (the theme-mutation checks still run at 1440 and 390).
- `ac3.js` **(D-B70):** AC43's 390×844 run uses phone emulation. `ac.js`, `ac5.js`, `hov61.js`, `axe5.js`, `axe6.js`: unchanged.

**Decisions made while building:**
- **D-B69 (AC177's "board left").** `#boardWrap` is the box inside the card's padding; the drawn board (`#boardSvg`) is centred in it because its width is `30 + 6·floor(S)`, so it sits up to 3px further in (27 vs 26.2px at 360, 30 vs 28.3 at 390, 32 vs 30.2 at 430; these are §7h's "side room" numbers). `ac65.js` checks `#boardWrap` at 1px + `clamp(8px, 3vw, 12px)` (±0.5) and `#boardSvg` within 3px of it.
- **D-B70 (the classic-scrollbar limit reaches four older checks).** D100 records that with a classic 15px gutter (desktop Chromium without phone emulation) the 390-wide portrait header is 77px. `ac3.js` AC43, `ac4.js` AC70/AC75 and `ac6.js` AC117/AC118/AC122 ran at 390 without emulation, so they saw a 77px header, m 26/31, and at 390×844 a header that changes height between scales (77 ↔ 67px), which re-fits and rebuilds the board on a scale change (AC43). That is the accepted D100 limit, not a phone behaviour; these checks now use phone emulation like every v6.5 portrait test. **Consequence to know:** in a desktop window under ~430px wide with classic scrollbars, a scale change whose name wraps differently can rebuild the board (v6.4 never did, its header was 63px there).
- **D-B71 (AC132's card shadow).** `ac61.js` AC132 expected `box-shadow: none` on both cards (D65); D98 supersedes it for the board card, so the check expects `--card-shadow` there and `none` on the controls card.
- **D-B72 (the tuning value at 1440 is 17.5px, not 18px).** Not foreseen in §7h: the 1160px column (D92) narrows the wide controls grid, and the defaults' "Standard — E A D G B E" needs 223.6px at 18px against 217.9px available (v6.4: 249.9), so `fitText` sets 17.5px, its largest fit, at every width from about 1200px up. Every other target is at its max; `fitText`'s targets, max and min are unchanged (AC184 holds). `ac61.js` AC137 accepts 17.5px for `presetVal` at 1440. **Open for the reviewer / user:** accept the half step, or give the tuning column a little more of the row (a controls-grid change outside §7h).
- **D-B73 (`--header-h` fallback 67px).** The `:root` fallback that applies before the first render now matches the 67px header. Not a colour token; AC184's token comparison excludes it.
- **D-B74 (`fitChrome` declared in the state object).** `fitChrome: null` sits beside `fitLatch` in the app object, so the field is declared, not added on the fly. AC184's script-diff check allows this one line besides `geometry()` and `setup()`.

**Measured values (`ac65.js`, test environment; all as §7h):**
- Portrait (defaults): header 67; `app.fitChrome` [25, 12]; (header, m, F) 360×640 (67, 25, 445), 390×664 (67, 27, 467), 390×750 (67, 32, 548), 390×844 (67, 32 equal, 642), 430×740 (67, 31, 539), 390×1200 (67, 32 blend); 375×548 m 24, page scrolls. Room below the board 12px wherever it fits. Stress: (76, 25) 360×640, (77, 24) 375×548, (77, 26) 390×664, (77, 32) 390×844. Derived: card top 20px → [33, 12], m 25, gap 12; `--fit-room: 20px` → [25, 20], m 25, gap 20; header margin 20px → above 33, board top visible.
- Edges: logo, toggle and card at `--page-x` (14.4 / 15 / 15.6 / 17.2); toggle top 10px below the header's; card 12px below the header; board 13px below the card's top.
- Divider (AC187): 340 widths 360–699, header 67, line 1 one line, clear room = `--divider-x` (min 10 / 10); 360 / 375 / 390 / 412 / 430: clear 10 / 10.8 / 11.7 / 13 / 14, brand 15 / 15 / 17 / 17 / 17px, toggle 182.7 / 194.8 / 194.9 / 212.6 / 227.1; line 44px (54px in the stress state at 412 and 430); forced colours: the line is drawn in the text colour, axe clean. Classic scrollbar 390×664 (recorded): header 77, line 1 13px on 2 lines, m 26, no overflow (= D100's expectation).
- Header text (AC179): line 1 13 / 14 / 14 / 14 / 15.5 / 17px at 360 / 375 / 390×664 / 390×844 / 412 / 430, line 2 14px, all one line; `.st-lines` 152.7 at 360.
- Short landscape (AC180): page scroll 16 / 0 / 0 / 16 / 0 / 0 / 26 / 0 at 844×340, 844×365, 932×380, 700×340, 812×375, 844×390, 667×330, 640×360 (= v6.4 in both states and themes); board bottom 347 (v6.4 348) with the card, 348 without; board 29px from the sides with the card (8 without); m 32, 29 at 700×340 and 667×330, 28 at 640×360; `#boardSvg` = v6.4's at 640×360 and 667×330; 47px insets: no board scroll, page scroll 0 / 16; open panel = v6.4's (internal scroll 12 / 62 / 22 / 42, Export 17px in, 121.86 wide) apart from its 10px corners.
- Wide (AC181): card padding 24 / 23.6 / 20.48 / 16 / 16px at 1440 / 1180 / 1024 / 768 / 700; m 36 / 36 / 36 / 30 / 28; 1440: card 1160px at 132.5 (centred beside the 15px scrollbar gutter), brand left = card left; header 67; chip rows = v6.4 at 700 / 768 / 1440 (defaults, 7, 8 chips, stress); Export clear of the last chip 18.1 / 37 (700), 33 / 18.1 (768), 246.5 / 194.5 / 168.5 (1440).
- Nothing else (AC184): every colour token other than the two new ones, and the computed styles of fields, selects, tabs, pegs, plates, line 2 and chips equal v6.4's (toggle padding 2px 4px only); PDF Letter 80,779 `f577d90b…`, A4 83,824 `400e1104…` (= §19/§20); `docs/sample-export.pdf` not regenerated; 9 script lines changed, all in `geometry()`'s portrait branch, `setup()` and the `fitChrome` field; no new transition or animation.

**Files.** In `docs/screenshots/` (v6.4 vs v6.5, Light and Dark, phone emulation for phones): `v6.5-compare-phone-portrait-360x640(-expanded).png`, `…-390x844(-expanded).png`, `v6.5-compare-phone-landscape-844x390(-panel).png`, `…-844x340.png`, `…-932x380.png`, `…-640x360.png`, `v6.5-compare-tablet-768x1024.png`, `v6.5-compare-desktop-1440x900.png`, `v6.5-compare-stress-360x640.png`, `v6.5-compare-stress-390x844.png`; 2× header crops `v6.5-header-360x640.png`, `v6.5-header-390x844.png` (defaults and stress); 2× board-card corners `v6.5-card-corner-390x844.png`, `v6.5-card-corner-1440x900.png`. Scripts in the session scratchpad: `ac65.js`, `shots65.js`, `v65b/runall.sh`, `v65b/v64.html` (the baseline).

**Not verified here:** a real iPhone and WebKit (AC186's manual check): Iowan Old Style's widths for line 1 at 360–390, the divider's visibility, the dark card shadow, Safari's real landscape heights with the bars, and the safe-area top inset (Chromium cannot emulate `env()` insets; D99 is checked only as authored CSS).


### v6.5 reviewer fixes
- **D-B75 (desktop field widths; resolves D-B72).** The 1160px column narrowed the tuning field, so the default tuning dropped to 17.5px from about 1200px wide, and at 1440px 7 of the 41 tunings wrapped to two lines (v6.4: 1). The wide controls grid is now `minmax(250px, 3fr) minmax(96px, 1fr) minmax(220px, 2.4fr) auto auto` (was `minmax(220px, 2fr) minmax(110px, 1fr) minmax(200px, 2fr)`).
  - Measured at 1181, 1200 and 1440 wide: the defaults are back to 18px in all three fields, and every key name stays at 18px with both spellings.
  - Tunings below 18px at 1440 fall from 16 (v6.4) to 15, and only 1 tuning wraps, as in v6.4.
  - Scales below 18px at 1440 are 2 of 19, as in the first v6.5 build (v6.4: 0); none wraps.
  - The controls card height is unchanged (100px), and the ≤1180px two-row layout is untouched. AC137's half-step tolerance at the defaults is no longer needed, but is kept.
- **`--fit-room` robustness.** `geometry()` falls back to the card's top padding if `--fit-room` doesn't parse as a number, for example a `calc()` or `clamp()` value, which `getPropertyValue` returns unresolved. The token comment says it must be a plain px length.
- **Wording corrections.**
  - D-B70's "phones are not affected" applies to the classic-scrollbar flip only. On phones the board is still rebuilt when a long name wraps the header: at 360×640 with Diminished (W-H) the header is 77px and F goes from 445 to 435, as v6.4 did at 63/73. AC75's "no rebuild on scale change" holds only while the header height is unchanged.
  - AC185/AC186's "only the AC185 amendments" also covers the extra suite edits recorded in D-B70 to D-B72: AC43, AC70–AC75, AC117/AC118/AC122, AC132, AC137 and AC150/AC162.
  - AC184's "unchanged" list now excepts the new `fitChrome` state field (D-B74) and the D-B75 grid change.
- **Test gap noted.** AC184's style comparison in `ac65.js` doesn't include `.sel-val`, so the D-B72 size change wasn't caught there. The D-B75 measurements above (`wide65.js`, `wide65s.js`, `grid65.js` in the scratchpad) cover it.
- **Reviewer's no-loop finding.** The header's height doesn't depend on the board, `scrollbar-gutter: stable` keeps its width fixed, and `fitText` runs before the header is measured, so a 67/77px change costs at most one extra render with the same geometry key.
- **Final run.** All suites pass on the final file: ac 34, ac3 13, ac4 14, ac5 21, ac6 16, ac61 17, ac62 9, ac63 7, ac64 9, ac65 12, hov61, axe5 8 runs, axe6 14 runs. `ac65.js`'s check on which script lines changed gets one more allowed line, the `--fit-room` fallback (`const roomTok`). The first run after the fix flagged it as a stray change, and it passes 12/12 with the line allowed.

## 22. Build notes (v6.6)

Built by the single builder from the approved §7i (D101–D107, AC188–AC197; the user chose option b, `SHORT_S_MIN = 40`). Reviewed; see "v6.6 reviewer fixes".

**What changed in `index.html`** (existing rules edited in place; no new CSS rule, no duplicate selector):
- CSS (D101): the base `.layout-short` padding's bottom value is `8px` and the `@media (min-width: 700px)` one's is `var(--short-y)`; top, left and right keep `max(…, env(…))`. The section comment says why.
- CSS (D106): the open panel's `max-height` (the `100vh` fallback and the `100dvh` line) is `calc(100dvh - max(8px, env(safe-area-inset-top)) - max(8px, env(safe-area-inset-bottom)))`; with insets 0 it equals the old `calc(100dvh - 16px)`.
- Data tables: `const SHORT_S_MIN = 40;` after `FRETS`. State: `fitShort: null` beside `fitChrome`.
- `geometry()`'s landscape branch: `g.S = 48`, then in short layout the chrome/avail/S/R fit of §7i (D102) and `app.fitShort`; `g.m` gains the `S − 10` cap in short only (D103); `g.R = g.R || 26` (wide keeps 26) and `g.height = 6·S + R`.
- `boardSvg()`: landscape fret numbers at `y = B + R/2 + 2` (15 at R 26, as before).
- `render()`: landscape pegs `h = min(44, S)`, `top = ac − h/2`, inline `height` / `min-height` = h; portrait pegs clear those two inline values (so a rotation from landscape leaves no 40–42px height behind).
- `setup()`'s resize handler: the width-change branch also (re)starts a 400ms timer that sets `app.fitLatch = null` and schedules a render (D105).
- Pre-paint script, PDF code, colours, tokens and every other rule: unchanged. 52 changed lines against b9f5708, all at the sites AC193 lists (checked by `ac66.js`).

**Baselines.** `git show b9f5708:index.html` was saved as `scratchpad/v66b/v65.html` and checked byte-identical (`cmp`) with the working copy before the first edit. `ac66.js` and `shots66.js` render it live. The v6.5 suite copies are `*.v65.js` (all 13 suites, saved before any amendment).

**Simulated inset (D-B76).** Chromium cannot set `env()` insets, so `ac66.js` and `shots66.js` write scratch copies of each build with every `env(safe-area-inset-bottom)` replaced by `21px` (`v66b/sim66.html`, `v66b/sim65.html`, regenerated on every run). This is stricter than AC191's per-rule override: every authored rule (body padding, panel `max-height`) computes what it would on an iPhone in landscape, so no `--sim-inset` hook is needed in the app.

**Tests (Chromium, `file://`, one sequential run on the final file).** `ac.js` 34/34, `ac3.js` 13/13 (AC40 SKIP, retired), `ac4.js` 14/14, `ac5.js` 21/21, `ac6.js` 16/16, `ac61.js` 17/17, `hov61.js` pass, `ac62.js` 9/9, `ac63.js` 7/7, `ac64.js` 9/9, `ac65.js` 12/12 (amended), new `ac66.js` 9/9 (AC188–AC194, no console errors, no network). axe-core: `axe5.js` 8/8 and `axe6.js` 14/14 runs with no violations; `ac66.js` AC194 adds 9 runs (844×340 / 844×330, Light / Dark, panel closed / open, forced colours at 844×330), no serious or critical. No flakes in the final run. Runner: `scratchpad/runall66.sh` (outputs `out66_*.txt`).

**Suite amendments (AC195; only `ac65.js`, copy kept as `ac65.v65.js`):**
- AC180: expected page scroll 0 (was 16 / 16 / 26) at 844×340, 700×340, 667×330; below 356px of height the "scroll equals v6.4's" and (667×330) "`#boardSvg` equals v6.4's" comparisons are skipped, since the board is fitted there by design (D102). Everything else in AC180 (bar, card, sides, m, board bottom ≤ v6.4's, panel = v6.4) still runs at every size. The 47px-inset check at 844×340 expects scroll 0 (was 16).
- **AC184, extra (D-B77):** its "script differs only in `geometry()`'s portrait branch, `setup()` and `fitChrome`" check is a property of the v6.5 build against v6.4, so it now reads the v6.5 build (`v66b/v65.html`); v6.6's own script and CSS diff is checked by AC193. Not foreseen in AC195's list.

**Decisions made while building:**
- **D-B76** (above): the simulated inset is a whole-file `env(safe-area-inset-bottom)` → `21px` substitution.
- **D-B77** (above): AC184's script-diff check reads the v6.5 build.
- **D-B78 (load-time re-read).** In Chromium's phone emulation the first `resize` event after load reports a width different from the one `setup()` captured, so the D105 timer also runs once ~400ms after load: the latch is cleared and the fit re-read at the then-current height. Harmless: the first render has already latched a height, so the re-read can resize the board once, ~400ms after load, to the real current height, but a test that resizes within 400ms of load sees that re-read; AC192's page therefore waits 800ms after load before its resize sequence. Not reproduced on a device.
- **D-B79 (pegs in wide).** "Each landscape peg" includes wide: `min(44, 48)` = 44px inline, equal to the CSS height, so wide peg rects are unchanged (AC193). Portrait clears the inline `height` / `min-height` and falls back to the CSS 44px.

**Measured values (`ac66.js`; all as §7i column b):**
- Fits (AC188): page scroll 0 at 844×340, 844×330, 932×350, 812×330, 700×340, 667×330, 844×365, 844×390, 932×380, 640×360, with and without the simulated inset, Light and Dark; 844×320 scrolls 6 with S 40. No horizontal overflow, no board scroll.
- Sizes (AC189), (S, R, m, peg): 844×340 (42, 22, 32, 42); 700×340 (42, 22, 29, 42); 844×330 and 812×330 (40, 24, 30, 40); 667×330 (40, 24, 29, 40); 932×350 (44, 20, 32, 44); 844×365, 844×390, 932×380 (44, 26, 32, 44); 640×360 (44, 26, 28, 44); 844×320 (40, 20, 30, 40). Labels 14px at m 32, 13px at m 28–30; fret numbers 14px; pegs 50 wide, centred on their strings (≤ 0.5px), edge to edge, no overlap.
- Monotonic (AC190): 844×300–400 in 1px steps (fresh page each): S and `6·S + R` never fall; `6·S + R ≤ avail` whenever S > 40; S 44 / R 26 from 356px; chrome 66 at 844×340 with and without the inset.
- Safe area (AC191): CSSOM bottoms `8px` / `var(--short-y)`; lowest peg 31 / 33 / 29 / 33 / 31 / 32 / 44 / 38px above the bottom at 844×340 / 844×330 / 932×350 / 812×330 / 700×340 / 667×330 / 844×365 / 640×360 (inset 21); no focusable box in the bottom 21px, panel closed or open; the open panel ends exactly 21px above the bottom with the inset, and every control scrolled into view ends above it; with insets 0 the panel rect = v6.5's; 47px side insets at 844×340 / 844×330: no board scroll, page scroll 0.
- Latch (AC192): 340 → 380 → 345 → 390 → 340 no rebuild; → 330 one rebuild (S 40); → 340 no regrow; rotate → 844×365 S 44 / R 26; rotation settle (390×844 → 844×300 → 60ms → 844×365) 3/3 S 44 / R 26, scroll 0; 400 → 370 → 365 no rebuild; peg focused, the shrink to 330 waits for blur, then one rebuild.
- Unchanged (AC193): `#boardSvg` markup, peg rects and page scroll = v6.5's at 360×640, 390×844, 768×1024, 1440×900, 844×390, 844×365, 932×380, 640×360 (Light and Dark); open panel rect, internal scroll and Export position = v6.5's at 844×340 (62), 844×330 (72), 932×350 (52), 640×360 (42); PDF Letter 80,779 `f577d90b…`, A4 83,824 `400e1104…` (= AC164); `docs/sample-export.pdf` unchanged.

**Files.** `docs/screenshots/` (v6.5 vs v6.6, Light and Dark, phone emulation for phones): `v6.6-compare-phone-portrait-360x640.png`, `…-390x844.png`, `v6.6-compare-phone-landscape-844x390(-panel).png`, `v6.6-compare-tablet-768x1024.png`, `v6.6-compare-desktop-1440x900.png`; with the simulated 21px inset (strip shaded, home-indicator pill drawn, visible viewport only): `v6.6-compare-phone-landscape-844x340-inset21.png`, `…-844x330-inset21.png`, `…-844x320-inset21.png`, `…-932x350-inset21.png`, `…-812x330-inset21.png`, `…-844x330-panel-inset21.png`. Script `scratchpad/shots66.js`. AC196 names them `v6.6-compare-*`; the builder's task said `v6.6-*`; both hold.

**Not verified here (AC196's manual check, user, iPhone Safari):** Safari's real landscape heights with the bars showing (every Safari-like height above is an estimate), the real `env(safe-area-inset-bottom)` (21px assumed), `visualViewport.height` vs `innerHeight` on the device, whether the bars showing/hiding leaves the board steady, the rotation re-read on a real rotation (only approximated by resizes), whether a 40px peg opens its picker with a normal tap, and the fret numbers' readability next to the home indicator. WebKit was not run.

### v6.6 reviewer fixes
The reviewer found no blockers. Four low findings:
1. **Fixed: the rotation re-read bypassed the D37 guards.** The 400ms re-read now does nothing while a `<select>` has focus or the page is pinch-zoomed, so it can't latch a picker- or zoom-shrunk height. The existing `focusout` re-render still applies a pending shrink.
2. **Fixed: header-height changes re-fit portrait only.** The header `ResizeObserver` now re-fits whenever the layout isn't wide, because the short fit (D102) also subtracts the header height (for example, after text zoom).
3. **Accepted, not fixed: rotation race.** If iOS reports the final height more than 400ms after the last width change, and it is at most 150px larger, the board stays slightly small until the next rotation. It is narrowed, not closed; the AC196 manual rotation check on the iPhone settles it.
4. **Accepted, not fixed: latch carries across layouts.** A desktop window going short → wide → short at the same width keeps the short latch, for example 330 → 500 → 480 gives S 40. This is the documented D105 "taller by under 150px" limit, reached through the wide layout. It is desktop-only and fixed by any width change.

Other review notes:
- **AC193 diff check tightened.** `ac66.js` now also allows the reviewer-fix lines; its copy before the fixes is `ac66.pre-fix.js`. The reviewer noted that some of its patterns are broad, so the check shows the diff is confined to the expected sites, not that nothing else changed.
- **Pegs:** D-B79's inline 44px on wide pegs is harmless and kept.
- **Peg rule:** the 40px landscape peg exception is recorded in D104 only; CLAUDE.md's 44×44 rule is unchanged.
- **Alternative not taken:** sizing landscape from `100svh` instead of the latched height. That would make the board always small, even when Safari's bars are hidden, and it needs device checks.
- **Retests:** ac65 12/12 and ac66 9/9 pass after the fixes.
- **Final run after the fixes:** all suites pass: ac 34, ac3 13, ac4 14, ac5 21, ac6 16, ac61 17, ac62 9, ac63 7, ac64 9, ac65 12, ac66 9, hov61, axe5 8 runs, axe6 14 runs.


## v6.7: Android Chrome landscape fit (D108)
**Request.** The user sent two screenshots from an Android phone in Chrome, mobile mode and "desktop site" mode. In mobile mode the landscape board was cut off. They asked to "match the scale of the desktop screenshot". They also asked for less screenshot validation to save tokens, so this pass has no screenshots, mockups or spec/critic subagents.

**Cause.** The visible height estimated from the screenshots is about 297 CSS px; the device pixel ratio is about 2.4, worked out from the 44px summary bar. That leaves avail 231, but `SHORT_S_MIN = 40` needs at least 260, so the page scrolled about 30px. Desktop-site mode is about 980px wide, so everything renders at about 0.77× physical size and the strings come out about 34 mobile-CSS-px apart.

**D108 changes:**
- `SHORT_S_MIN` goes from 40 to 32.
- The short-layout marker floor goes from 28 to 22. Portrait and wide keep 28.
- The pegs follow S, so they are `min(44, S)` and can be as small as 32px tall in landscape. The user's request extends the D104 exception they approved at 40px.
- Labels stay at least 13px, and fret numbers stay 14px.
- Nothing changes at any size where v6.6 already fitted, which is any visible height from 326px up.

**Measured (Chromium, mobile emulation, file://):**

| Viewport | S | R | m | Pegs | Scroll |
|---|---|---|---|---|---|
| 750×297 | 35 | 21 | 25 | 35 | 0 |
| 780×290 | 34 | 20 | | | 0 |
| 800×280 | 32 | 22 | 22 | | 0 |
| 740×320 | 39 | | | | 0 |
| 844×320 | 39 | 20 | 29 | | 0 (v6.6 scrolled 6px) |

- The board fits down to about 278px of visible height.
- 844×340 and up are unchanged.

**Tests.** `ac66.js` is updated and the v6.6 copy is saved as `ac66.v66.js`:
- SMIN is 32;
- 844×320 now expects scroll 0;
- 750×297 and 800×280 are added;
- the marker invariant is now at least 22;
- the 844×330 checks still expect S 40;
- the diff check allows the D108 marker line.

**Open.** It is not checked on the user's Android phone. The header bar stays 44px, so the header takes a slightly larger share of the screen than in desktop-site mode.

**Test run.** All suites pass: ac, ac3, ac4, ac5, ac6, ac61, ac62, ac63 7/7, ac64, ac65 12/12, ac66 9/9, hov61, axe5, axe6. ac63 needed two reruns. The first run failed AC160, and the second failed AC160, AC162 and AC65. These are the known timing flakes; the geometry values matched in every run, and the third run passed 7/7.


## v7: Apple craft, keep the look (D109)
Branch `claude/apple-design-retool`, made from v6.7. Source: `.agents/skills/apple-design/SKILL.md`, sections 1, 3, 4, 12, 14 and 15. The layout, geometry, colours (apart from the two glass tokens below), board drawing and PDF are unchanged.

**1. Motion (§3 interruptibility, §4 springs).**
- A new `--spring` token, a `linear()` easing that samples a critically damped spring (damping 1, response .35s, no overshoot), with `--spring-dur` .5s.
- It drives the portrait settings fold, the Settings chevron and the plates' release.
- CSS transitions start from the value on screen, so a fold reverses smoothly if the user taps again mid-way.

**2. Press feedback (§1 response).**
- Export PDF, the Settings toggle and the summary button go to their pressed state on the pointer-down frame: `:active` has `transition-duration: 0s`.
- Releasing springs back over .3s.

**3. Material (§12).**
- The sticky header glass is now 80% opaque (was 92%), with `blur(20px) saturate(160%)` (was 14px and 140%), so the content scrolling under it shows through as a real material.
- A 1px inset highlight along its lower edge uses the new token `--glass-edge`: light `rgba(255,255,255,.55)`, dark `rgba(255,236,210,.07)`.
- The printed-page double rule stays, as part of the luthier look.

**4. Materialize, don't just fade (§12).**
- The short-landscape settings panel enters with opacity, scale .97 → 1, an 8px rise and blur 4px → 0, all on the spring. The scrim fades in over .25s.
- Fill mode is `backwards`, so no `filter` or transform is left on the panel once it has settled; a leftover filter can soften text in Safari.
- Closing stays instant, because the panel is shown and hidden with `display`.

**5. Accessibility (§14).**
- `prefers-reduced-motion`: everything still stops, but the landscape panel and scrim now cross-fade over .15s instead of appearing abruptly.
- `prefers-reduced-transparency` or `prefers-contrast: more`: the header becomes the solid `--surface`, with no blur and no edge highlight.
- `prefers-contrast: more`: `--border` and `--divider` become `--text`.

**6. Typography (§15, size-specific tracking).**
- Brand (24px display): −.015em (was −.01em).
- Panel heading (20px): −.01em, line-height 1.15.
- Small upper-case labels keep their positive .16em. Body text stays at 0.

**Not taken from the skill:**
- Gesture physics (§2, §5, §6 and §9): the app has no drag, swipe or sheet gestures, and adding them would be new features.
- Sound and haptics (§13).
- System font for the chrome (§15): the serif is part of the chosen look.
- Scroll-edge fade instead of the divider: the double rule is part of the look.

**Tests (v7), with the actual file unless noted:**
- These pass: ac 34, ac62 9, hov61 and ac5 21 (with the motion settled). The accessibility scans are clean: axe5 8 runs and axe6 14.
- These fail for intended reasons:
  - **Pinned values:** AC39 and AC112 (glass alpha .92 → .8), AC74 (fold .2s → .5s), and AC184 and AC193 (token and diff comparisons against v6.4 and v6.5).
  - **Sampled before the motion settles:** AC67 (portrait fold), AC95, AC120, AC124, AC132, AC147, AC171, AC191 and AC193's panel rect (the landscape panel's entry animation), and AC168 (the hover ring on the spring's tail, 0.98px of 1px). AC173, AC178, AC183 and AC187 fail only because they run those suites inside them.
- Against a scratch copy with the motion settled (`scratchpad/v7s/settled.html`: panel animation off, fold .2s, plates .12s), ac3, ac4 and ac61 pass in full, and ac6 fails only AC112's pinned alpha.
- **Open:** amend these suites to wait for `--spring-dur` and expect the v7 values before this branch is merged.

## v7.1: white PDF page (D110)
- **Request:** "The export PDF pages should have a white background, it would be a waste of ink to print 'off white'".
- **Change:** `INK.page` and `INK.open` (the open-string column, the same colour) go from `#fbf8f2` to `#ffffff`. The fretboard face stays `#f3ede3`: it marks the board's area.
- **Results:**
  - The page corner renders `(255, 255, 255)`.
  - Letter is now 80,725 B, `sha256 dd4373ac00bf1ed9…` (was 80,779 B, `f577d90b…`).
  - `docs/sample-export.pdf` is regenerated.
  - **Open:** A4's hash is not yet re-measured. The test suites that pin the PDF hashes (AC164, AC173, AC184, AC193) need the new values.

## v7.2: audit fixes 1 and 2 (D111)
These come from the `audit-ai-design-slop` review, at the user's request ("Fix the top two").

**1. Footer.** The phrase "Strings numbered 1 (high) to 6 (low)" is removed. The pegs show note names, and the string numbers exist only in the pegs' screen-reader labels, so the text pointed at nothing on screen. The footer now reads "Square = root · Circle = scale note".

**2. Selected segment.** The checked tab in Labels, Spelling and Theme is now a raised plate on the track instead of the filled brass key.
- It uses the plate gradient and plate shadow, plus a 1px `--border` ring.
- Its text is `--text` at weight 700. Contrast is the plate's, already AA, and axe6 is clean in 14 runs.
- Forced-colours mode keeps Highlight.
- The strong brass now marks actions only, such as Export PDF.

**Tests to update:**
- hov61 and AC132 pin the old checked colours.
- Any check of the footer text pins the old copy.

## v7.3: rotation smoothness and a centred landscape board (D112)
**1. Rotation.** The user reported "the transition between portrait and landscape is jerkier than before".
- **Cause:** v7's springs and fades played while the page re-laid out for the new orientation: the 0.5s fold, the plates and the segment colours.
- **Fix:** a width change adds `reflowing` to `<html>`, which suspends every transition and animation. The class is removed two frames after the 400ms post-rotation re-read (D105), so the page settles in one step and motion resumes afterwards.
- Checked in Chromium: the class is on during the resize and gone after 700ms, with no errors. Not yet checked on a device.

**2. Centring.** The user said the landscape board sat "slightly indented more to the right".
- **Cause:** with `viewport-fit=cover`, Android (and iPhone) report a side safe-area inset only on the camera-cutout side, so the short layout padded that side alone.
- **Fix:** both sides of the short layout, at both widths (`max(8px, …)` and `max(var(--short-x), …)`), now use the larger of the two insets.
- With a simulated 40px left cutout: the gaps were 40/18 and are now 40/40 at 844×390 and 750×297. There is no horizontal overflow, and S is unchanged (44 and 35).

**Tests:** ac66's AC191 pins the old padding rules. AC193's portrait scroll changes (183 vs 204) because the shorter v7.2 footer is one line. Both are expected and are to be updated along with the other v7 test amendments. axe5 is clean.
