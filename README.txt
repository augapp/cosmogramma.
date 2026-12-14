Cosmogramma v29 — keyboard editor and bottom-edge correction

Replace these two files in the repository root:
- index.html
- service-worker.js

This update is based on the v28 keyboard package. It retains the existing keyboard layers, symbol collections, insertion logic and visual design.

Corrections:
- Removes the additional 5px mobile bottom gutter while retaining the iOS safe-area inset.
- Tightens and regularizes the editor line-height and vertical padding to align the insertion caret with the text line.
- Tracks iOS selection changes and editor focus to keep the saved insertion range current when tapping custom keys.
- Bumps the service-worker cache name to v29 so the new shell is not hidden by the v28 cache.

Do not replace dictionary/index.html.

After deployment, open the site in Safari once, then fully close and reopen the Home Screen app. If an old shell persists, remove the Home Screen shortcut and add it again from the updated Safari page.
