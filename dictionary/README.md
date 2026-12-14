# Cosmogramma Dictionary v1.4.0 — Astronomy and Astrology Research

## Included
- `index.html` — revised symbol detail layout. The main heading is the represented sound or established spoken symbol name, followed by IPA. It shows `Unresolved` when no supported pronunciation is available.
- `dictionary-data.json` — full dataset, with the universal `sound_value` and `name_pronunciation` fields and the Astronomy and Astrology research batch.
- `symbol-records.csv` — complete CSV export with both pronunciation fields.
- `audit-report.json` — collection counts, validation and removals.

## Research changes
- Researched the Astronomy and Astrology collection record by record.
- Distinguished ancient astronomical concepts from later glyphs and modern astrological conventions.
- Added Unicode 18.0 asteroid symbols U+1CEC0–U+1CED0 and assigned historical forms U+1F777–U+1F77A by updating the existing code-point records.
- Added dedicated records' research for the Lot of Fortune and eclipse symbols.
- Updated dwarf-planet character names.
- Removed unidentified private-use characters U+E000–U+E005 and unrelated menu debris D, Vx and ℞. Reclassified verdigris 🜨 into the alchemical collection only.
- Kept geometric symbols only where they have other collection memberships; documented them as mathematical or generic forms rather than astrological symbols.
- Kept compound planet-plus-Roman-numeral entries as sequences.

## Pronunciation convention
- `sound_value`: IPA for the speech sound represented by a phonetic character.
- `name_pronunciation`: established spoken name, IPA and language for a non-phonetic symbol.
- Unknown or unsupported pronunciations are explicitly unresolved. Across the full dataset, a descriptive name is retained where available even when IPA remains unresolved. English pronunciations in the researched astronomy batch are broad General American.

## Upload
Replace only these files inside the repository's `dictionary/` folder:
1. `index.html`
2. `dictionary-data.json`
3. `symbol-records.csv`
4. `audit-report.json`
5. `README.md`

Do not replace the repository-root keyboard `index.html`.

## Research limitations
Unicode 18.0 names establish encoded character identities, not complete histories of glyph usage. Historical claims remain qualified where manuscript-level evidence is incomplete. The dataset retains unresolved records rather than inventing names or meanings.
