# Cosmogramma PWA — v27 iPhone layout update

This update preserves the v26 keyboard features and applies the six requested layout/cache corrections:

1. Removes duplicate safe-area spacing and applies safe-area insets once at the app container.
2. Sizes the app to Safari's actual visible viewport, including standalone PWA mode.
3. Keeps the keyboard docked at the bottom of the available screen.
4. Lets the writing area expand to fill the space above the keyboard.
5. Uses viewport-responsive key heights so all keyboard rows fit on shorter iPhones.
6. Preserves the v26 Greek diacritic logic, Om collection, and popup behaviour while updating the service-worker cache and using network-first navigation to avoid stale page shells.

## Files
Replace the corresponding files in the repository root:
- `index.html`
- `service-worker.js`

Keep `manifest.json`, `icon.svg`, `icon-192.png`, and `icon-512.png` unchanged. They are included in this package for a complete matched upload, but do not need to be replaced if they are already present and unchanged.

## Deployment and iPhone refresh
1. Upload/replace both root-level files and commit them to the branch published by GitHub Pages.
2. Wait for the Pages deployment to finish.
3. Open the site in Safari once while online so the v27 service worker can install and activate.
4. If the app was previously added to the Home Screen and still shows the old shell, close it fully and reopen it. If needed, remove the old Home Screen copy and add the site again after confirming the Safari version is updated.

Test in Safari and in the installed Home Screen app on the target iPhone, including portrait and landscape orientations.
