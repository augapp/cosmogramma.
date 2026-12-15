LEXICON / COSMOGRAMMA — KEYBOARD FIX v39

This package preserves the existing Λexicon dictionary and keyboard interface while correcting keyboard editing behavior.

Keyboard fixes:
- Backspace deletes at the current cursor position and leaves the cursor in the correct place.
- Selected text is deleted before normal backward deletion.
- Polytonic Greek diacritics can be removed one at a time.
- Emoji and other multi-code-point graphemes are deleted as a complete grapheme.
- Press-and-hold Backspace repeats until the key is released or cancelled.
- Key repeat is stopped on pointer release, cancellation, leaving the key, or window blur.
- Programmatic insertions/deletions dispatch input events so editor state and caret tracking stay synchronized.

Install by replacing the repository root index.html and service-worker.js, plus dictionary/index.html. Keep the dictionary folder at the repository root. The dictionary data is unchanged in this release.
