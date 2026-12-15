# CLAUDE.md

**Read `SPEC.md` before any work. Update it after any work** (decisions, reasons, changed acceptance criteria, open questions).

## Project
Browser-based guitar scale visualizer. Single-file HTML app: `index.html` holds all HTML, CSS and JS. No build step, no frameworks, no external runtime dependencies (works offline from `file://`).

## Workflow
1. A spec subagent drafts or updates `SPEC.md`; a separate critic subagent reviews the draft without editing.
2. Open questions go to the user. **No building until the user approves the spec.**
3. One builder only while the app is one file (parallel agents overwrite each other).
4. When the build is done, the `reviewer` subagent (`.claude/agents/reviewer.md`) checks it against SPEC.md. Fix what it finds, then report what changed and anything still open.
5. For UI changes, take before-and-after Playwright screenshots (desktop, phone portrait, phone landscape, light and dark).
6. Go parallel only after the code is split into separate files, and only with the user's approval. Agent teams need explicit approval.

## Code rules
- Vanilla JS (ES2020+), `const`/`let`, no globals beyond one app state object.
- Music data (notes, scales, tunings) lives in plain data tables at the top of the script.
- Derive the UI from state; one `render()` path. No duplicated note-math.
- Persist user choices in `localStorage` with a guard for unavailable storage.
- Semantic HTML: real `<select>`/`<button>` elements, `<label>` for every control, ARIA where needed.
- Keep the file readable: section comments, no minification.

## Visual rules
- All colors come from CSS custom properties; light and dark themes swap only variables.
- Default theme follows `prefers-color-scheme`; a toggle overrides and persists.
- Touch targets ≥ 44×44 CSS px. Body text ≥ 16px on phones (prevents iOS zoom on focus).
- Note labels must always render upright to the reader, whatever the board's rotation.
- Root notes must differ from other notes by shape as well as color (color-blind safe).
- Text contrast ≥ WCAG AA (4.5:1) in both themes, including on note markers.
- Respect `prefers-reduced-motion`.
- Test at 360×640, 390×844 (portrait and landscape), 768×1024 and 1440×900.
