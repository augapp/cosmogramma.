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
