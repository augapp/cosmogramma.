Cosmogramma / Λexicon — keyboard touch-target update v43

Replace these files in the repository:
- index.html (repository root)
- service-worker.js (repository root)
- dictionary/index.html (inside the dictionary folder)

Keep the folder structure exactly as shown. Do not nest the dictionary folder inside another dictionary folder.

Changes in v43:
- Keyboard touch input is resolved from the live screen rectangles of the visible key buttons.
- Each button's own rendered rectangle defines both its visible frame and its active touch area; no separate hitbox overlay is used.
- Key actions are dispatched from the coordinate-resolved button rather than relying on the browser's synthetic click target.
- Existing tap actions, long-press symbol menus, backspace hold/repeat, layer switching, and dictionary data are retained.
- Dictionary files are unchanged from v42.

Validation performed:
- JavaScript syntax checks passed.
- ZIP integrity check passed.
- Dictionary file is byte-for-byte unchanged from v42.
- Physical iPhone touch behaviour has not yet been verified. Test the keyboard on the iPhone before treating this release as confirmed.

After uploading, close and reopen the installed PWA (or reload the page) to activate the new service-worker cache.
