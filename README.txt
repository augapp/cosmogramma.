# Cosmogramma v28 — iPhone bottom-edge layout correction

This update corrects the layout visible in the supplied iPhone screenshot. The prior v27 shell sized the app from a JavaScript `visualViewport.height` measurement, which left a large unused area below the keyboard on the affected device.

## Replace these two repository-root files
- `index.html` — use the included `index.html`
- `service-worker.js` — use the included `service-worker.js`

Do not replace `dictionary/index.html`. No keyboard character data or dictionary data is changed.

## Refresh on iPhone
1. Upload both files to the repository root and commit them to the GitHub Pages branch.
2. Wait for the deployment to finish.
3. Open the site in Safari while online, then close the installed Home Screen app fully and reopen it.
4. If it still shows the previous shell, remove the old Home Screen shortcut and add it again from the updated Safari page.

The app shell now fills the viewport using top/bottom edge anchoring and retains the iPhone safe-area insets.
