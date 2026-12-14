# Cosmogramma

A mobile-first installable web app built from the existing Cosmogramma keyboard prototype.

## Try it locally
Open `index.html` in a browser. Some PWA features (installation and offline caching) require HTTPS or localhost.

## Publish with GitHub Pages
1. Create a GitHub repository named `cosmogramma`.
2. Upload all files in this folder to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Wait for GitHub Pages to publish the site.

## Install on iPhone
1. Open the GitHub Pages URL in Safari.
2. Tap **Share → Add to Home Screen**.
3. Enable **Open as Web App** if shown, then tap **Add**.

## Important limitation
This is an installable web app (PWA), not yet an iOS system keyboard extension. It works inside its own app window. A separate native iOS keyboard extension is required to type in other apps.

The keyboard uses Google Fonts when an internet connection is available. System fallback fonts are used if those fonts cannot be loaded.

## Responsive layout (v2)
- Tuned for compact iPhones, including iPhone SE (3rd generation).
- Responsive layout for modern iPhones and iPads in portrait and landscape.
- Uses dynamic viewport sizing and iOS safe-area insets.
- On iPad, the writing area and keyboard use a wider centred layout.

After uploading an update, allow GitHub Pages to redeploy. The service-worker cache is versioned v2.


### v3 layer navigation
- Layer 3 now has a `123` key at the far left of its fourth (second-to-last keyboard) row to return to Layer 2.
- The bottom `ΑΒΓ` key returns directly to Layer 1 from Layers 2 and 3.
- The `∴` key long-press menu contains both three-dot symbols (`∴` and `∵`), freeing the separate `∵` key position.


### v4 touch-target and navigation refinements
- Increased key height and spacing to provide more practical touch targets.
- Standardized the height of the diacritic, character, utility, and bottom-row keys; popup choices also use a larger minimum touch height.
- Layer 1 keeps `123` at bottom-left with `⇧` directly above it.
- Layer 2 keeps `ΑΒΓ` at bottom-left with `#+=` directly above it.
- Layer 3 keeps `ΑΒΓ` at bottom-left with `123` directly above it.
- Updated the service-worker cache name to v4.


### v5 symbol compatibility
- Reordered symbol font fallbacks so Noto Sans Symbols is checked before Symbols 2, with the Egyptian hieroglyph font retained as a dedicated fallback.
- Removed the historical asteroid code points U+1CEC0–U+1CED0 from the selectable menu because the selected web fonts do not document coverage for that block.
- Replaced the five newer dwarf-planet glyphs with visible text abbreviations: Ha (Haumea), Mk (Makemake), Go (Gonggong), Qa (Quaoar), and Or (Orcus).
- Retained established asteroid symbols and the alternate Vesta, Astraea, Hygiea and Parthenope forms.
- This improves expected compatibility but still requires checking on the target iPhone/iOS version.


### v6 dwarf-planet glyph font
- Restored the five Unicode dwarf-planet characters U+1F77B–U+1F77F (Haumea, Makemake, Gonggong, Quaoar, Orcus) in the asteroid/minor-body menu.
- Added a dedicated Astromoony Sans webfont fallback for those five glyphs. The font repository documents dwarf-planet glyph coverage and releases its font files into the public domain.
- The keyboard inserts the original Unicode codepoints; the font changes display only.
- The webfont is loaded from jsDelivr, so first-time rendering requires an internet connection. If the CDN is unavailable or a device browser blocks the font, the normal system font fallback is used.
- Verified source structure and package creation; visual rendering still needs confirmation on the target iPhone.


### v7 — Cosmogramma Obsidian
- Introduced a dark charcoal/graphite background and differentiated charcoal keycaps.
- Added warm, restrained gold accents to diacritic, shift, backspace, enter, labels, and status elements.
- Applied GFS Didot to Greek letter keys while retaining symbol-font fallbacks for non-Greek glyphs.
- Added subtle surface gradients, borders, and depth to the board, editor, popups, and keys.
- Kept customization controls out of this release; theme selection and user font/color settings remain future features.
- Preserved the existing keyboard logic, Unicode dwarf-planet symbols, and touch-target dimensions.


### v8 — Astrological glyph coverage and expanded touch menus
- Preserved Layer 3 bottom-left `ΑΒΓ` routing directly to Layer 1.
- Applied Astromoony Sans to categories it documents: Sun/major planets, planetary moons, dwarf planets, dwarf-planet moons, and most asteroid/Trojan symbols. Zodiac signs and general astrological aspects remain on Noto symbol fallbacks because Astromoony does not claim coverage for those groups.
- Expanded the planetary menu with Earth and alternate planetary symbols plus Astromoony moon ligatures.
- Expanded the asteroid/minor-body menu with Unicode 17 asteroid symbols U+1CEC0–U+1CED0, alternate historical symbols, Eris and Sedna, all five dwarf planets, selected moon ligatures, and Astromoony private-use symbols E000–E005 (Chaos, Varuna, Ixion, Salacia, Varda, Gǃkúnǁʼhòmdímà).
- Made long-press menus fill the keyboard board vertically, leaving side margins of roughly one key width; the choices area scrolls within the popup.
- Expanded invisible side-return touch zones to at least 44px and extended them to the screen edges; they return from Layers 2 and 3 to Layer 1.
- Kept the popup font split accurate: Astromoony for its documented astronomical categories; Noto/system symbol fonts for zodiac, aspects, and unrelated symbol sets.
- Code and package structure checked. Actual glyph appearance and touch accuracy still require physical iPhone testing.


### v9 — World symbol collections
- Added dedicated long-press menus for Hinduism, Buddhism, Christianity, Islam, Taoism/Yijing, and Shinto.
- Combined Kabbalah and Judaism in one menu in the requested order: four elements; all 22 Hebrew letters; Kabbalistic terms and structures; Jewish symbols and terms.
- Added Shinto as the seventh religious/spiritual tradition, using the freed key position previously occupied by the heart/card-suit key.
- Moved card-suit variants to long-press on `&`, preserving all four filled and four outline suits.
- Added script-aware webfonts for Devanagari, Tibetan, Arabic, Hebrew, Simplified Chinese, and Japanese; retained Noto Symbols fallbacks.
- Hindu pack includes Om forms in Devanagari, Gujarati, Tamil and Tibetan, svasti forms, lotus, trident, lamp, temple and selected bija/mantra text forms.
- Buddhist pack includes Dharma wheel, lotus, Tibetan religious symbols U+0FC4–U+0FCC, svasti forms U+0FD5–U+0FD8, Tibetan Om/mantra syllables and ritual marks.
- Christian pack includes Unicode cross variants, Chi Rho, Coptic Khi-Rho, Greek Christograms and common textual abbreviations.
- Islamic pack includes crescent, Rub el Hizb, Bismillah, Allah and honorific ligatures, plus Kaaba, mosque and prayer-bead symbols.
- Taoism/Yijing pack includes Yin-Yang, eight trigrams, six-line hexagrams U+4DC0–U+4DFF, yin/yang line forms and Chinese cosmological terms.
- Shinto pack includes torii, shrine and Japanese ritual terms.
- These are curated Unicode/text collections, not a claim that every tradition's complete iconography is encoded in Unicode. Some ritual emblems are not individually encoded; descriptive terms are provided where appropriate.
- Code/package structure checked. Glyph coverage and layout still require physical-device testing.


### v10 — Expanded historical and symbolic collections
- Expanded the Christian long-press pack with Latin, Eastern Christian and Coptic cross forms, Christograms, sacred monograms, liturgical and ecclesial symbols.
- Merged Elder Futhark and Ogham into one Northern European writing-symbol pack, including 24 Elder Futhark runes, Ogham letters, Forfeda and punctuation.
- Merged planetary symbols, lunar nodes, Lilith, Fortune, Vertex, aspects, lunar phases, asteroids, dwarf planets, selected minor bodies, centaurs and planetary-moon glyphs into one Astrology & Astronomy collection. Former `☊`, `⚷` and `⚳` long-press keys remain aliases.
- Added Mesopotamian cuneiform, opened by `𒀭` (DINGIR, divine determinative/star sign), on Layer 3 in the former section-sign position.
- Added Noto Sans Cuneiform for the Mesopotamian menu.
- Preserved the playing-card pack on `&`, including filled and outline suit forms.
- The cuneiform list is a curated starter collection, not a complete sign inventory. Compound sequences need specialist lexical review before being treated as standard spellings.
- JavaScript syntax and package structure checked; physical-device glyph rendering remains to be tested.


## Version 11 changes

- Moved the Mesopotamian cuneiform trigger 𒀭 to Layer 2. Its long-press menu now includes all 1,234 assigned Unicode characters whose Unicode names identify them as Cuneiform across the Cuneiform, Cuneiform Numbers and Punctuation, and Early Dynastic Cuneiform blocks. Reserved/unassigned code points are excluded. The Unicode repertoire is not the same as every historically attested sign variant or every sign-list entry; consult Unicode UTR #56 and Oracc sign-list data for sign identity and values.
- Moved the playing-card suits to Layer 3, using ♠ as the long-press trigger.
- Added a Layer 3 € key; long-press opens a combined currency-symbol collection. The regular tap still inserts €.
- Replaced the Layer 2 € key with ∇ and added ∂ and ∇ to the mathematical-symbol area of Layer 3.
- Extended long-press symbol menus to Layer 3.
- Validation: JavaScript syntax check only; test glyph coverage, popup scrolling, and interaction on the target iPhone before deployment.


### v12 — Layer 2 consolidation and Greek references
- Kept the currency key `€` and card-suit key `♠` on Layer 2; their long-press menus contain the currency-symbol collection and all four card suits with outline variants.
- Removed `∇` from Layer 2. Mathematical symbols remain available on Layer 3.
- Removed the duplicate currency and card-suit keys from Layer 3 and filled those positions with logical operators.
- Disabled long-press menus on Layer 3 for the time being.
- Expanded the `⚷` Chiron long-press collection with archaic Greek letters and numeral signs, Greek editorial marks, philosophical vocabulary, Orphic/Pythagorean and mystery-tradition references, ritual terms, and Chiron/Centaur references.
- The collection mixes Unicode characters with selectable Greek text labels where no dedicated glyph exists; the textual items are not presented as ancient standalone symbols.
- JavaScript syntax checked; physical iPhone glyph and touch testing remains outstanding.


## v13 update — Ancient Greek symbol collection
- Layer 2 retains the € currency key and ♠ playing-card key; both open their long-press collections.
- Layer 3 remains a mathematical/symbol layer with long-press menus disabled.
- ∇ is not present on Layer 2.
- The ⚷ Chiron glyph opens a symbol-only Ancient Greek collection: archaic Greek letterforms and numeral signs, editorial/papyrological marks, Pythagorean geometric emblems, and non-verbal celestial/ritual iconography.
- Popup typography prioritizes GFS Didot and GFS Neohellenic, with Noto Sans Symbols fallbacks.
- The Ephesian Letters are not inserted as words: they are historically transmitted verbal formulae, not a set of dedicated Unicode glyphs. Likewise, the tetractys is a dot arrangement rather than a single encoded character. The collection therefore uses geometric symbols without falsely presenting invented glyphs as ancient signs.
- The Chiron trigger ⚷ is assigned to the Greek collection rather than the combined astrology menu. The astrology collection remains available through ☉ and ☊.
