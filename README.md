# COORDINATE multi-page website

This package separates the project overview from the interactive mission lab.

## GitHub Pages deployment
1. Upload `index.html` and `lab.html` to the repository root (the same folder where the current `index.html` lives).
2. Replace the existing `index.html` with this package's `index.html`.
3. Add `lab.html` alongside it.
4. Commit both files to the branch used by GitHub Pages (usually `main`).

Both pages are self-contained: styles and scripts are embedded in each HTML file. No external CSS or JavaScript files are required. Google Fonts are requested as a visual enhancement; system font fallbacks are included.

The overview page's Mission lab navigation item, header call-to-action, and hero call-to-action all open `lab.html`. The lab page navigation links back to the relevant sections on `index.html`. Both pages preserve the shared light/dark theme preference and remove the exact `utm_source=chatgpt.com` tracking parameter from the displayed URL.
