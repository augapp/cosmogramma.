# Cosmogramma v15

Changes:
- Symbol long-press windows use a dark background and white Unicode glyphs for contrast.
- Removed the invisible left/right side-return overlays that intercepted taps on the leftmost keys of Layer 2 and Layer 3. Layer switching remains available through the bottom layer key.
- Paired bracket keys: `()` on Layer 2 and `[]`, `{}` on Layer 3. A normal tap inserts the opening bracket; the next tap of the same pair inserts its closing bracket.
- Long-press a paired-bracket key to open a persistent menu with the single opening and closing bracket. Tap either option repeatedly to insert it as many times as needed.
- Removed emoji pictographs from the Hindu symbol menu; the keyboard uses Unicode text/symbol glyphs rather than emoji-style illustrations.
- Service-worker cache version bumped to v15.

Layer 3 long-press is otherwise disabled; paired-bracket long-press is the only exception.

- Fixed outside-menu pointer handling: dismissing a persistent menu no longer cancels the first tap on another key. This applies across the full keyboard width, including the left and right edges.
- Service-worker cache version bumped to v15.
