# Uniline Games portfolio

A complete English-language static portfolio. No framework, build step, npm dependencies, API keys, analytics, or backend are required.

## Preview

Open `index.html` directly in a browser. All scripts, fonts, and images are local; the site also works offline. External Google Play links, itch.io links, and email links require the appropriate external service.

For a local HTTP preview, run `python -m http.server 8080` from this directory, then open `http://localhost:8080`.

## Deploy to your server

Upload `index.html`, `styles.css`, `script.js`, and the entire `assets/` and `policy/` directories to your document root (for example, Nginx `/var/www/gamedevsite`). Keep the relative directory structure. A subdirectory deployment also works without editing paths.

The privacy policy is served from `policy/index.html`: standard static servers make it available at `/policy` (redirecting to `/policy/`). The “Apps covered by this policy” section lists the Android apps in production in Google Play Console, with their store links and package names. Update this list when apps are launched, renamed, or unpublished. The data practices section comes from https://unilinegames.github.io/site/policy_android_eng.html.

Set `index.html` as the default document. No URL rewrites or server-side code are needed. Serve over HTTPS. Optional: enable compression and caching for CSS, JavaScript, fonts, and WebP images. For fonts, use the `font/woff2` MIME type.

## Features

- Three featured worlds with manual switching and subtle pointer movement.
- Thirteen projects, genre filters, local project artwork, and screenshot previews.
- Hover screenshot transitions and restrained card tilt.
- Native modal gallery with keyboard arrows, Escape, swipe gestures, and restored focus.
- Scroll-triggered reveals, a scrolling studio ribbon, and reading progress.
- Responsive layouts, visible keyboard focus, reduced-motion support, and a motion toggle.
- Game listings remain readable when JavaScript is disabled.

## Editing

- Update page text, links, metadata, and the static project cards in `index.html`.
- Update the `games` array at the beginning of `script.js` for the featured screen and gallery data. Keep its entries consistent with the HTML cards.
- Use `storeUrl` and `storeLabel` for projects hosted outside Google Play; entries with an Android `id` keep the default Google Play link and label.
- Set `unavailable: false` and restore the card's store link when a listing becomes available again.
- Colors, spacing, typography, and breakpoints are in `styles.css`.
- Replace screenshots with the same filenames in `assets/`, or update both HTML and JavaScript references.
- The contact email `myworkakk@gmail.com` comes from the public Google Play support listing. Change it in the HTML if a different studio contact is preferred.

## Content sources

Forbidden Island: Lost artefact was added from [its itch.io page](https://unilinegames.itch.io/forbiddenisland), checked on 2026-11-23. It is presented as a browser prototype in the Strategy filter, with a play link, the official cover, and five gameplay screenshots. Its small card thumbnail is cropped from the cover.

Catalog and screenshots: [Uniline Games on Google Play](https://play.google.com/store/apps/dev?id=8556297894808618230), checked on 2026-10-07. Pocket Atlas, Hex Cascade: Island Puzzle, and Chubby Bird 3D were refreshed from their live Google Play pages on 2026-10-28. The remaining entries retain their original verification date. Detailed sources and per-project dates are recorded in `sources.json`.

The portfolio includes Pocket Atlas with its updated connected-route puzzles, plus Hex Cascade: Island Puzzle and Chubby Bird 3D. Each of these three projects has a four-image gallery and a local app icon. DoomDivers, Tiny Rails, and Catch or Fall returned HTTP 404 during direct checks; their screenshots were available from the indexed Google Play pages. These projects are retained in the portfolio without an install button. This does not assume that they were permanently removed or are unavailable in every region.

What If is an entertainment app and appears as an experiment, rather than being described as a game. No ratings, download counts, awards, or other unverified studio achievements are displayed.

Game artwork belongs to its respective owners. Unbounded and Manrope are redistributed under the SIL Open Font License; see `assets/licenses/`.

## Validation

Checked in Chrome at widths 320, 390, 580, 768, 1024, 1440, and 1920 px. Verified featured selection, every genre filter, preview/gallery navigation, unavailable store behavior, Escape, mobile navigation, image loading, reduced motion, no-JavaScript visibility, and direct `file://` operation.

Content refresh on 2026-10-28: verified the 12-project count, every genre filter, all four screenshots and store links for Pocket Atlas, Hex Cascade, and Chubby Bird 3D, and the refreshed Pocket Atlas featured scene. Checked desktop rendering at 1280 px and mobile layouts at 390 and 320 px, with no horizontal overflow or browser errors.

Content refresh on 2026-11-23: verified the 13-project count, all six genre filters, all five Forbidden Island screenshots including wraparound, the itch.io play link, Google Play label reset, unavailable listings, and Escape. Checked desktop and 320 px mobile layouts with no horizontal overflow or browser errors. Landscape galleries now preserve the screenshot aspect ratio.
