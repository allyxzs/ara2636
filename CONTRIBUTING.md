# Contributing to ARA 2636 — Meteorologist · Snow

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions that sharpen how observations become impact guidance — without ever pretending to be an official forecast — are especially welcome.

## Ground rules
- **Local-first, always.** A single `index.html`, no build step, no account, no tracking, no network calls. Do not add analytics, CDNs, web fonts or weather APIs; if a feature needs data, embed it or let the user type the observation.
- **Trilingual parity (i18n).** Every user-facing string must exist in English, Portuguese (pt-BR) and Spanish with the same meaning and placeholders. Advisory wording matters: a risk band translated loosely in one language is a safety bug. Update all three languages in the same commit.
- **Meteorological honesty.** Wind chill and snow-water equivalent are estimates with uncertainty. Keep units, assumptions (sustained wind vs gust, assumed density) and the “not an official forecast” notes visible in all languages.
- **Small, specific commits.** One concern per commit, message stating what changed (for example, `Clarify gust vs sustained wind hint in PT and ES`).

## Running the tests
Node 20, from the repository root:

```sh
node tests/run.mjs
```

The suite checks trilingual strings, the snow tools (`data-tool` hooks), the banner reference and structure. It must pass before and after your change; if you intentionally change a checked string, update the test in the same commit and say why.

## Making a change
1. Open `index.html` in a browser, network disabled, and preview the behaviour offline.
2. Switch through EN, PT and ES; confirm no label overflows or falls back to another language.
3. Try edge observations: calm wind, extreme cold, zero snow depth, fresh vs wet-snow density. Results must stay finite and plainly worded.
4. Update `docs/guide.md` and `examples/scenarios.md` when wording or behaviour changes, in all three languages.
5. Run `node tests/run.mjs`, then open a pull request describing the change, languages touched and verification.

## Style
- Plain, precise advisory language; short sentences in result text.
- Metric units first (°C, km/h, cm, mm).
- No new dependencies; vanilla HTML, CSS and JavaScript.
- Keep the Snow theme and Meteorologist voice: observations, impacts, uncertainty.

## Reporting issues
Include language selected, exact inputs, result shown, result expected and browser. For translation issues, quote the current string and propose the correction.
