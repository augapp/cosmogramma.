# Cosmogramma Dictionary v1.6.9 — Cuneiform Concordance

## Included
- `index.html` — dictionary interface preserved from v1.6.8.
- `dictionary-data.json` — all prior records plus the complete Unicode Cuneiform block mapping.
- `symbol-records.csv` — regenerated complete CSV, including OSL entries, readings and sign-list concordances.
- `audit-report.json` — mapping counts, validation and limitations.
- `README.md` — this file.

## Cuneiform coverage
The Mesopotamian cuneiform collection now contains **922 individual records**, covering every assigned character in Unicode Cuneiform U+12000–U+12399.

Each record includes:
- Unicode code point and official Unicode character name;
- every directly associated Oracc Sign List (OSL) sign or form entry;
- OSL sign identity and OSL ID where supplied;
- readings transcribed from OSL `@v` fields;
- deprecated/removed readings from `@v-` fields, kept separate;
- sign-list concordances and eBL links where supplied.

The uploaded OSL source yields 942 sign/form associations across the 922 encoded characters. Seventeen code points have more than one OSL association. Every assigned character has at least one direct OSL mapping. Eight mappings include deprecated OSL sign entries.

## Reading and meaning policy
OSL readings are sign values, not automatic translations. A single sign may have multiple Sumerian and Akkadian values, and the correct reading depends on language, period, genre, grammatical context and the individual text. Question marks, subscripts, diacritics and x-marked values are preserved rather than normalized away.

Unicode names are catalogue identifiers, not historical meanings. Compound spellings and sign sequences are not treated as single-character readings. Characters for which OSL supplies no reading remain without an invented reading.

**Verification boundary:** the code-point/name layer was checked against the Unicode 18.0 Cuneiform chart; sign identities, readings and concordances were transcribed from the supplied Oracc Sign List source. eBL links are retained where OSL provides them. This package does not claim an independent re-collation of all 922 signs against every cited printed sign-list volume or primary tablet corpus. Individual reading claims requiring historical interpretation should be checked against eBL, the relevant specialist sign list and text attestations.

## Specialist sign-list concordances
The concordance abbreviations are those used by OSL. The OSL source defines them with the following bibliographic witnesses:

- **ABZ:** R. Borger, *Assyrisch-babylonische Zeichenliste* (AOAT 33, 1978).
- **ABZL:** C. Mittermayer, *Altbabylonische Zeichenliste der sumerisch-literarischen Texte* (Fribourg, 2006).
- **ASY:** W. von Soden and W. Röllig, *Das akkadische Syllabar*, 4th ed. (Rome, 1991).
- **BAU:** E. Burrows, *Archaic Texts* (UET 2, 1935).
- **ELLES:** P. Mander, “Lista dei Segni dei testi lessicali di Ebla,” in *Testi Lessicali Monolingui della Biblioteca L. 2769* (MEE 3, 1981).
- **GCSL:** Gudea Corpus Sign List, based on I. M. Price, *The Great Cylinder Inscriptions A & B of Gudea* (Leipzig, 1899), with OSL corrections/additions.
- **HZL:** C. Ruster and E. Neu, *Hethitisches Zeichenlexikon* (1989).
- **KWU:** N. Schneider, *Die Keilschriftzeichen der Wirtschaftsurkunden von Ur III* (1935).
- **LAK:** A. Deimel, *Liste der archaischen Keilschriftzeichen* (WVDOG 40, 1922).
- **MZL:** R. Borger, *Mesopotamisches Zeichenlexikon* (AOAT 305, 2003; 2nd ed. 2010).
- **PTACE:** A. Catagnoti, *La paleografia dei testi dell’amministrazione e della cancelleria di Ebla* (2013).
- **REC:** F. Thureau-Dangin, *Recherches sur l'origine de l'écriture cunéiforme* (1898).
- **RSP:** Y. Rosengarten, *Répertoire commenté des signes présargoniques sumériens de Lagash* (1967).
- **SLLHA:** OSL’s combined references to Deimel’s *Šumerisches Lexikon*, Labat’s *Manuel d'épigraphie akkadienne* (6th ed., 1988), and Ellermeier/Studt’s *Handbuch Assur*.
- **SYA:** F. Thureau-Dangin, *Le Syllabaire Accadien* (1926).
- **ZATU:** M. Green and H. J. Nissen, *Zeichenliste der Archaischen Texte aus Uruk* (ATU 2, 1987).

Do not conflate ABZ with ABZL. OSL notes that some list ranges contain gaps, additions or special numbering conventions; concordance labels are preserved exactly as OSL supplies them.

## Principal online sources
1. Unicode Consortium, *Unicode 18.0 Cuneiform code chart*: https://www.unicode.org/Public/18.0.0/charts/PDF/U12000.pdf
2. Oracc Sign List (OSL), lookup and sign pages: https://oracc.museum.upenn.edu/osl/signlist/
3. Oracc OSL source (`00lib/osl.asl`): https://github.com/oracc/osl/blob/master/00lib/osl.asl
4. Electronic Babylonian Library (eBL), sign pages: https://www.ebl.lmu.de/tools/signs

## Installation
Replace the five files inside the repository's `dictionary/` folder. Do not replace the root keyboard `index.html`. The package is not live until you upload and commit these files to GitHub.
