# Cosmogramma Dictionary v1.7.10 — Structural and OSL reconciliation report

## Scope

This repair integrates the complete Level 1 schema into all 922 cuneiform records in the 1843-record master dictionary, reconciles readings and concordances against the supplied Oracc Sign List source, marks deprecated OSL identities, adds individual references where present, and restores dedicated historical-analysis fields in specialist dossiers.

## Results

- Cuneiform records with complete structured Level 1 schema: 922 / 922.
- Specialist dossiers retained: 55.
- Specialist historical-analysis fields restored: 52.
- Deprecated OSL identities explicitly marked: 8.
- Records with current-reading inventory reconciled to exact OSL identity blocks: 14.
- Records with concordance inventory reconciled to exact OSL identity blocks: 4.
- Original audit reading flags reviewed: 15.
- Original audit concordance flags reviewed: 5.
- Individual OSL sign-page references added: 922.
- Individual eBL sign-page references added: 886.
- Individual OSL lexical-page references added where source attestations were present: 75.

## Reconciliation policy

The current reading and concordance inventory is taken from the OSL identity block mapped to the exact Unicode codepoint. Readings/concordances found only in other OSL forms are retained under form-association fields, not mixed into the current identity. `@form-` values and `@v-` values are kept in deprecated fields. Any prior values not locatable in the supplied OSL source remain preserved as legacy/unverified values rather than being silently deleted.

The prior audit's 15 reading flags and 5 concordance flags were reviewed individually against exact Unicode-mapped source blocks. Some prior flags were false positives caused by comparing a form block with the main sign block; the reconciliation report records the disposition for every flagged record. Additional exact-block discrepancies discovered during this review are also included.

## Deprecated identities

All eight OSL `@sign-` identities are now explicitly marked in the master JSON and CSV. Their Unicode codepoints remain in the dictionary for traceability, but the deprecated OSL identity is not presented as a current accepted sign.

## Historical analysis

All 55 specialist dossiers expose `historical_development` and `historical_analysis` as separate, discoverable fields. The 52 previously missing top-level historical-analysis fields were restored from their existing specialist dossier material. No new chronology was invented.

## Safeguards retained

- Sign readings are not translations.
- Form-associated readings are distinguished from readings of the Unicode-mapped sign identity.
- Deprecated readings and deprecated sign identities remain visibly deprecated.
- Compound components are not semantically added together.
- Concordances are not used to infer chronology.
- Unicode representative glyphs are not treated as historical palaeographic witnesses.
- Unresolved meanings and functions remain explicitly unresolved.
