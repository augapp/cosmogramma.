Cosmogramma v43 — iPhone keyboard stability fix

Contents:
- index.html: updated keyboard application entry point

Changes:
- Avoid repeated editor.focus() calls when the editor already has focus.
- Resolve the initially touched key from the pointer event path before coordinate fallback.
- Focus the editor on initial keyboard pointerdown while preserving the touched key.
- Remove pointer-move cancellation based on changing key rectangles.
- Adjust editor font metrics and line-height to improve caret alignment.

Upload:
Replace the repository's root index.html with this file. Keep the existing dictionary/, manifest.json,
service-worker.js, icon files, and other repository assets unchanged.
