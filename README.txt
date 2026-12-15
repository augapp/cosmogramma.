Λexicon v40 — Dictionary layout update

Replace these files in the repository:
- index.html (repository root)
- service-worker.js (repository root)
- dictionary/index.html (inside the dictionary folder)

Keep the folder structure exactly as shown. Do not put the dictionary folder inside another nested dictionary folder.

Changes in v40:
- The four dictionary filters now span the full available width in four equal columns.
- Filter labels are larger.
- Search, filters, and the view/count row remain fixed in place.
- Only the symbol results area scrolls vertically.
- Existing keyboard, dictionary records, research data, and dictionary detail behavior are preserved.

After uploading, close and reopen the installed PWA (or reload the page) to activate the new service-worker cache.
