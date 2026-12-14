# Cosmogramma v19

Fixes based on the supplied iPhone screenshot:
- Corrected the row renderer so every 11-key row, including Layer 3's bottom symbol row, uses an 11-column layout. This keeps the backspace key on the same row instead of wrapping alone.
- Kept Layer 3's first three rows at ten columns, matching the other symbol layers.
- Rebuilt long-press menus as tightly packed fixed-width symbol cells aligned from the left, rather than stretching a few symbols across the full popup width.
- The popup itself is locked against scrolling; only the symbol grid scrolls vertically. Horizontal overflow is clipped and horizontal panning is disabled.
- Hindu collection remains a standalone-symbol collection only. Its Om key remains the trigger; no mantra text or syllabic sequences are included.
- Dark menu backgrounds and white Unicode characters are retained.
- Service-worker cache updated to v19.

Validation: JavaScript syntax check passed. Actual touch and font behavior still requires testing on iPhone.
