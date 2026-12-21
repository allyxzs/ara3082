# Contributing to ARA 3082 — Imaginary Cartographer · Floating Castles

Help chart better imaginary skies. Small by design: one local-first page (`index.html`), trilingual docs, dependency-free tests.

## Ground rules
- **Local-first, always.** No accounts, tracking or network calls for map content; unpublished worlds stay in the browser until exported.
- **Trilingual parity (EN/PT/ES).** Prompts, legend labels and docs ship in English, Portuguese and Spanish with equal meaning in the same change.
- **No build step.** `index.html` directly or via GitHub Pages must always work.

## Making a change
1. Branch from `main`, e.g. `cartographer-drift-lines`.
2. Edit `index.html` plus matching README/guide text in EN, PT and ES.
3. Run:

   ```bash
   node tests/run.mjs
   ```

   Node 20+, no dependencies; checks required files, i18n parity and local-first guarantees.
4. Test in all three languages: chart a castle, save, reload, confirm it persists only on-device.
5. Open a pull request describing the cartography change; one language is fine.

## Style
Concrete sky imagery, honest unknown regions, accessible labels/focus/contrast.

## Issues
Browser, language, an invented sample map, expected vs. actual.
