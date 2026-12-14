Cosmogramma Integrated Keyboard + Symbol Dictionary — v33

This update builds on v32 and preserves the full dictionary data.

Dictionary navigation and layout:
- Added a top-left back control matching the dictionary's dark/gold interface. It returns to the keyboard.
- Added a right-swipe gesture on the dictionary browsing screen to return to the keyboard.
- Kept the symbol-detail right-swipe behavior for returning to the symbol results.
- Moved All Symbols, Collections, Favorites, and Recent below the search bar. They share one compact row with the grid/list view controls.
- Constrained the dictionary and detail page to the phone viewport to prevent horizontal side-scrolling.
- Preserved the five-column symbol grid and the existing favorite, recent, collection, search, copy, and insert behavior.

Files to replace in the repository:
- /index.html
- /service-worker.js
- /dictionary/index.html

Keep the dictionary folder at the repository root. Do not create a nested dictionary/dictionary folder.
