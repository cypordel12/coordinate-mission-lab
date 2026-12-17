# COORDINATE — single-file GitHub Pages update

This package contains a self-contained `index.html` for the COORDINATE Mission Lab.

## What is fixed
- CSS is embedded directly into the HTML, so the visual design does not depend on `styles.css` being in the correct folder.
- JavaScript is embedded directly into the HTML, so the theme switch, mission-lab controls, animations, decision actions, and Back to Top behavior do not depend on `app.js` being in the correct folder.
- The `utm_source=chatgpt.com` URL cleanup remains in the page head and preserves any other query parameters and URL hash.
- Dark/light theme toggle and saved preference are retained.
- Back to Top remains a working button with reduced-motion support.

## Upload to GitHub Pages
1. Open the existing `coordinate-mission-lab` repository.
2. Confirm that GitHub Pages publishes from `main` and `/(root)`.
3. Upload **only `index.html`** from this package to the repository root and commit it to `main`.
4. Wait for the Pages deployment, then open the site and hard-refresh with `Ctrl + F5`.

The old `styles.css`, `app.js`, and `favicon.svg` files may remain in the repository; this `index.html` no longer depends on them.

## Local validation
The HTML includes the existing site code without changing the simulation's scope or model claims. The browser-side Python engine/API is still not connected; this remains the frontend prototype.
