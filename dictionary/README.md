# Cosmogramma Dictionary Foundation v1.0.0

This is a working offline-capable dictionary UI and a versioned data foundation built against the pinned `index.html` source blob listed in `dictionary-data.json`.

## Open locally
Open `index.html` in a browser with `dictionary-data.json` beside it. For browser security, use a local static server or deploy both files to the same static site path; the UI fetches the JSON file.

## Files
- `index.html` — responsive Symbols/Languages UI, search, grid/list, collection filter and detail panel.
- `dictionary-data.json` — normalized records, keyboard origins, collection memberships, Unicode metadata and generated-range descriptors.
- `audit-report.json` — counts, limitations and validation backlog.

## Evidence policy
Unicode names are not historical meanings. Meaning and historical-analysis fields remain empty until references support them. Record status vocabulary distinguishes documented historical meaning, scholarly interpretation, traditional interpretation, modern interpretation, uncertainty and unresearched status.

## Coverage status
This package is a verifiable foundation, not a complete character-by-character extraction of every long-press collection. The audit report lists exact known gaps. In particular, the long cuneiform list and remaining generated/expanded menu values still require automated extraction from the pinned source and comparison with rendered menus.

## Mobile detail navigation update (v1.0.1)

Selecting a symbol now opens a full-screen detail view. The detail content starts at the top of the page. A persistent top-left Back button returns to the collection, and a rightward swipe beginning near the left screen edge also returns. The collection remains mounted behind the detail view, preserving its scroll position and filters.

## Collection browser and symbol display update (v1.0.2)

- Replaced the separate collection panel with a collection dropdown in the main controls row. It opens with "All collections" and lists available collections.
- Removed the separate collection panel.
- Grid view displays glyphs only.
- List view displays each glyph on the left and its Unicode name on the right, using sentence case.
- Excluded practical keyboard controls from dictionary entries: #+=, 123, ⇧, ⌫.
- Current dataset: 920 records (4 practical control records excluded).


## Historical research batch 001

Researched 14 records: the two three-dot logic signs (therefore and because) and all twelve zodiac signs. Entries distinguish the ancient Mesopotamian constellation tradition from the later mathematical zodiac and from the modern Unicode glyph forms. No horoscope personality traits have been added. Sources are attached to each record.

This is a first research batch, not completion of the 920-record dictionary. Records without evidence remain explicitly unresearched.


## Ancient Greek research batch 001

The 125 records assigned to the Ancient Greek symbols collection have individual identifications, contextual notes, evidence statuses, research notes and record-level references. Generic geometric glyphs are marked uncertain where no Greek historical use is established. Collection membership is not proof of Greek origin.
