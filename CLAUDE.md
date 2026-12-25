# Notes for Claude

**Site:** FoodSafety (the owner calls it "Temp Pro"), a single self-contained `index.html` published with GitHub Pages at https://swissbagel.github.io/FoodSafety/. The owner mostly opens it from an iPhone Home Screen icon.

## Agreed plan: version label and update banner

Done in v1 (Dec 25, 2026). Keep these working on every change, bumping the version (v2, v3, …):

1. **A version label** in the footer, e.g. "Version v25". There is no version number yet. Start one (for example v1, or a date like 2026-12-25.1) the first time this is added.
2. **A `version.json`** file next to `index.html`, holding the same version, e.g. `{"version":"v25"}`. Update it in the same commit as every change.
3. **A "New version available — Reload" banner.** The page fetches `version.json` with `cache: "no-store"` when it loads, when it comes back to the foreground (`visibilitychange`) and every few minutes while open. If the version differs from the one built into the page, it shows a small banner with a **Reload** button that reloads the page. No banner when the versions match, and no permanent Update button.

Why: GitHub Pages publishes changes on its own, but Home Screen copies on the phone can keep an old version. The banner and label make it obvious when a change has arrived.

## Icons

`icon.png` is the master artwork (with padding and rounded corners). `apple-touch-icon.png` (180 px, full bleed, no transparency) is what iPhone uses for the Home Screen; `favicon-32.png` is the browser tab icon. Regenerate both if the artwork changes. The Home Screen name is set to "Food Safety" with `apple-mobile-web-app-title`.

## Working on this repo

- Keep it one self-contained page, with no build step or frameworks.
- Commit and push to `main`. Pages republishes within a minute or two.
