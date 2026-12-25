# Notes for Claude

**Site:** FoodSafety (the owner calls it "Temp Pro"), a single self-contained `index.html` published with GitHub Pages at https://swissbagel.github.io/FoodSafety/. The owner mostly opens it from an iPhone Home Screen icon.

## Agreed plan: version label and update banner

The owner decided (Dec 25, 2026) that the next time this site is changed for any reason, also add the following, if it isn't there yet:

1. **A version label** in the footer, e.g. "Version v25". There is no version number yet. Start one (for example v1, or a date like 2026-12-25.1) the first time this is added.
2. **A `version.json`** file next to `index.html`, holding the same version, e.g. `{"version":"v25"}`. Update it in the same commit as every change.
3. **A "New version available — Reload" banner.** The page fetches `version.json` with `cache: "no-store"` when it loads, when it comes back to the foreground (`visibilitychange`) and every few minutes while open. If the version differs from the one built into the page, it shows a small banner with a **Reload** button that reloads the page. No banner when the versions match, and no permanent Update button.

Why: GitHub Pages publishes changes on its own, but Home Screen copies on the phone can keep an old version. The banner and label make it obvious when a change has arrived.

## Working on this repo

- Keep it one self-contained page, with no build step or frameworks.
- Commit and push to `main`. Pages republishes within a minute or two.
