# Yard Sale Scout Tracker v3

This version separates the marker buttons from the map. The main screen is for fast field tapping. The map opens only when you tap **Map**.

## Changes in v3

- Main screen shows only GPS status, notes, marker buttons, recent markers, and controls.
- Map is now a separate screen opened with the **Map** button.
- Export buttons are combined into one **Export** button.
- Export now opens choices for CSV, JSON, or GeoJSON.
- Existing v1 marker data is automatically copied into the new v3 storage key if found.

## Important iPhone setup note

For GPS to work reliably on iPhone, the app should be served over HTTPS.

Opening `index.html` directly from Files may show the page, but GPS and install behavior may not work correctly.

## Update an existing GitHub Pages installation

1. Unzip this package.
2. Open your existing GitHub repository for the tracker.
3. Upload/replace these files in the repository root:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - `icon.svg`
   - `README.md`
4. Commit the changes.
5. Wait for GitHub Pages to redeploy.
6. Open the GitHub Pages link on your phone.
7. Refresh the page.
8. If using the Home Screen icon, close and reopen it.

If the old version still appears, Safari may be caching it. Try:
1. Open the app link directly in Safari.
2. Refresh.
3. If needed, remove the Home Screen icon and add it again.

## Fresh GitHub Pages setup

1. Create a public GitHub repository.
2. Upload these files directly into the repository root:
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - `icon.svg`
   - `README.md`
3. Go to repository **Settings**.
4. Open **Pages**.
5. Set source to **Deploy from a branch**.
6. Select branch `main` and folder `/ root`.
7. Save.
8. Wait for the GitHub Pages link.
9. Open that link on your iPhone in Safari.
10. Tap Share > Add to Home Screen.
11. Allow location access when prompted.

## Field workflow

1. Type a session name, such as `Sat Rosedale Loop`.
2. Tap **Sign Here** when you see a yard sale sign.
3. Tap **Sale Here** at the actual sale.
4. Tap **Good Buy Found** where you buy something.
5. Use notes for quick context like `tools`, `estate`, `high prices`, `old sign`, or `worth Sunday return`.
6. Tap **Map** only when you want to review pins.
7. Tap **Export** and choose CSV after the route.

CSV is best for sending to ChatGPT for route refinement.
