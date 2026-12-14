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
