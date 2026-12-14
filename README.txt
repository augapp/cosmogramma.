# Cosmogramma Integrated Keyboard + Dictionary — v31

This update includes the integrated keyboard and existing symbol dictionary, plus the requested favorite-star state styling.

## Files to upload to the repository root
- `index.html` — keyboard with the closed-book Lambda dictionary launcher and in-app dictionary view.
- `service-worker.js` — cache version v31; pre-caches the dictionary page for offline use.
- `dictionary/index.html` — existing dictionary interface with All Symbols, Collections, Favorites, and Recent; symbol detail pages include the favorite star at top-right and small Copy and Insert actions at bottom-right.

Keep the existing `manifest.json`, icons, and other project files. Preserve the `dictionary/` folder path.

## Favorite star behaviour
- The star is at the top-right of each symbol detail page.
- It is outlined and muted when the symbol is not a favorite.
- It becomes filled yellow-gold when selected.
- Tapping it again removes the favorite and restores the outlined state.
- Favorite selections persist in local browser storage and populate the Favorites section.

## Existing Copy and Insert behaviour
- Copy copies the current symbol and keeps its detail page open.
- Insert sends the symbol to the keyboard, inserts it at the saved cursor position, and returns to typing.

## Deployment
Replace the root `index.html` and `service-worker.js`, and replace `dictionary/index.html` in the `dictionary/` folder. Commit the changes to the `main` branch. After deployment, reload the site in Safari and allow the v31 service worker to activate.
