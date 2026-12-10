# CLAUDE.md

Highlights2 is Jason's personal daily-highlight journal: a single-file web app (`index.html`) on GitHub Pages, using Firebase Authentication (Google Sign-In) and Cloud Firestore. It stays on Firebase and is for Jason only.

## Design system: Simply Built

All UI follows the **Simply Built** design system.

- Source of truth: https://claude.ai/artifact/31UpkQHiwU9ojK6Xucy1Y2
- Local copy: `design/simply-built/`. Read `design/simply-built/README.md` before any UI work. Component rules are in `design/simply-built/components/`.
- Load `design/simply-built/tokens.css` and then `design/simply-built/glass.css` with `<link>` tags in `index.html`. Use their CSS custom properties (`--bg-000`, `--ink`, `--solder`, `--space-4`, `--radius-pill` …) and the `.sb-glass` classes. No literal colours, font sizes, spacing or radii in new CSS.
- Dark theme is the default. Light is `data-theme="light"` on `<html>`.
- This app isn't React, so the liquid-glass React kit doesn't apply here. Use `.sb-glass` from `glass.css`.
- Restyle existing screens only when asked. A full restyle is a separate, explicit task.
- If the design system changes, refresh the files in `design/simply-built/` from the source first. Don't edit them by hand.

## Don't touch without asking

- Firebase config, auth flow and the Firestore data model.
- The `highlights-ios` app is a separate codebase with its own design language. Don't copy anything between them.
