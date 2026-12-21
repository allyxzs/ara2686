# Contributing to ARA 2686 · Meteorologist

Thanks for helping this local-first, trilingual (EN/PT/ES) Stones agent.

## Principles
- **Local-first:** `index.html` works offline; no account, tracking, build step or required network calls.
- **i18n parity:** every string in EN, PT and ES in the same change.
- **Specific content:** name Beaufort forces, stone types and weather mechanisms; no filler.
- **Safety:** educational only, never a substitute for official forecasts or warnings.

## Workflow
1. Edit `index.html`, READMEs, `docs/guide.md` or `examples/scenarios.md`.
2. Run `node tests/run.mjs` before committing.
3. Small, descriptive commits, one logical change each.
4. Confirm CI passes and Pages still deploys.

## Checklist
- [ ] EN/PT/ES parity
- [ ] `node tests/run.mjs` passes
- [ ] No trackers or external dependencies
- [ ] `docs/banner.svg` matches role and theme
