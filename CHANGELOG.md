# Changelog

## 2026-12-25
- Rehab removed from the native app (LiftNative branch `remove-rehab`); docs updated. Data kept, no migration. Phase 7 pre-run activation dropped.

## 2026-06-07
- Added `logo.png` as PWA home-screen icon (`apple-touch-icon`, `rel="icon"`, `apple-mobile-web-app-capable` meta tags in `index.html`).
- Modularized `CLAUDE.md`: deep implementation detail moved to `.claude/rules/progression.md`, `.claude/rules/rehab.md`, `.claude/rules/frontend.md`. Core invariants and contracts remain in `CLAUDE.md`.
