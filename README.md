# NotaTrack

Every nota, accounted for. Offline-first personal numbered nota tracker. Plain HTML, CSS and JavaScript. No dependencies, backend, login or build step.

## Local testing
Open the folder in VS Code with Live Server or run `python -m http.server 8000` in the project folder and open `http://localhost:8000`. Use localhost or HTTPS for service workers and installation; don't rely on double-clicking the HTML file.

## GitHub Pages
1. Create a public repository named `notatrack`.
2. Upload the contents of this folder to the repository root, including `icons/` and `.github/` (not the ZIP file).
3. In Settings → Pages → Build and deployment, select Deploy from a branch, `main`, `/ (root)`, then Save. Alternatively choose GitHub Actions to use the included deployment workflow. Choose one deployment method.
4. Open `https://YOUR-USERNAME.github.io/notatrack/` after deployment.
5. Use your browser's Install app or Add to Home Screen menu.

## Usage
- First launch creates an empty 1–850 collection. Edit its name and maximum in Settings, or create independent collections (up to 10,000 numbered nota each).
- New Session defaults to the upcoming Thursday or Sunday, including today when applicable. Enter numbers separated by spaces, commas or new lines. Click Add numbers. Save as draft when selecting; Confirm as used after actual usage. Other dates and quantities are allowed.
- Library: search, filter, inspect usage dates, mark missing or available. History: edit sessions or delete them directly using the Delete button on each session card; used/unused status and usage statistics are derived from all confirmed records.
- Settings: themes, JSON backup and restore, CSV export, collection management, persistent-storage request.

## Privacy and limitations
IndexedDB stores personal records locally on each browser and origin, not on GitHub. Initial successful online caching enables offline access. No cross-device or cross-tab synchronization: avoid editing in multiple tabs simultaneously. Clearing browser/site data or changing the site origin may erase or separate records. Export regular JSON backups; CSV is for spreadsheets, not restoration. Restoring JSON replaces all current records after confirmation. No background reminder scheduler is included. Browser install support and storage retention vary.

## Updates
Increment the cache name in `sw.js` for each new release (e.g. `notatrack-shell-v8`) before pushing changes. Close old app windows and reopen after the new worker is installed. Updates preserve the IndexedDB database; v1.4 removes obsolete reset records only.

## Source files
`index.html`, `styles.css`, `app.js`, `manifest.webmanifest`, `sw.js`, `icons/`, and optional `.github/workflows/deploy.yml`.

Test on your own phone before relying on this first release for important records. No live repository or hosting has been created automatically.

## Changes in v1.4
Past tracker reset logs are removed from History, exports, and local storage. Existing sessions, drafts, collection settings, and Used/Unused status are preserved. Backups from versions 1–3 are supported; obsolete reset snapshots and cycle metadata are discarded during migration or restore. Export a backup before updating. Replace app.js and sw.js in your existing project; close old app windows and reopen after deployment.

## Changes in v1.5
New custom music-note/checkmark brand mark in orange and near-black. Updated launcher, maskable, favicon and in-app logos. No database or session logic changes. Replace the files at matching paths, including the icons folder. After publishing, close all app windows and reopen online to activate the new service worker. Installed launcher icons may be cached by the OS; if needed, export a JSON backup first before reinstalling. The editable SVG master is included in icons/logo.svg.

## Changes in v1.6
- Removed the logo beside the NotaTrack wordmark in both the main header and desktop sidebar. The phone launcher icon and favicon remain unchanged.
- Added a visible Install app action on Home and Settings, hidden in standalone mode. Supported browsers open the native installation prompt when available; otherwise the app shows manual installation instructions.
- Added an Apple touch icon, retained the existing manifest ID, start URL, scope and standalone display, and updated the offline shell cache.
- Deploy all patch files to the existing HTTPS GitHub Pages URL, with icons/apple-touch-icon.png in the existing icons directory. Do not delete the other icon files. Close all old app windows, reopen the site online and reload if needed so the updated service worker can activate. Android Chrome: Install app or menu > Install app / Add to Home screen. iPhone Safari: Share > Add to Home Screen > Open as Web App (if available) > Add. The browser controls whether installation is offered.
- No storage or session logic changes. Back up local records before updates. Browser installation and offline launch need testing on an actual phone.

## Changes in v1.7
- Removed the in-app Install app buttons and custom installation prompt. Installation remains available via the supported browser’s own menu.
- Android Chrome: menu > Install app or Add to Home screen. iPhone Safari: Share > Add to Home Screen, with Open as Web App enabled if offered.
- The manifest, standalone display, app icons and offline service worker are retained. Use the published HTTPS URL. Close old app windows and reopen online after deployment to activate the updated cache.
- No database or session changes. Back up your records before updating.
