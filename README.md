# Aspira v1.6

A private, offline-first mobile dream wishlist. No savings planning or progress tracking.

## Features
- Add, edit, delete and mark dreams achieved. Each dream has a name, price (PHP), optional photo, category, priority and description.
- Photo editor: choose aspect, zoom and drag to position. Save a compressed JPEG crop. Cropping an existing photo uses the saved crop; discarded areas require selecting the original image again. A cover tile can trim the crop further to fit its shape; details display the saved crop.
- Only the name and price appear on each tile. Lower translucent glass captions keep the image visible behind text; no icon, priority badge or full-image dark overlay. Solid tile and accent text use calculated contrast. Dark/light/system themes, density, background photo and motion remain.
- Hold anywhere on a tile for about 340 ms, drag it to the desired location, then release. The tile follows the finger, its live position is outlined, and neighboring tiles rearrange as the pointer moves. Edge scrolling is provided. A quick tap opens details; normal vertical scrolling cancels a pending hold. Alt+arrow/Home/End on a focused tile is the keyboard equivalent. Release saves the exact previewed order; Escape/cancellation restores the original order. Search, category/priority filters, grip icons and the tile-icon picker have been removed. Category and priority remain available in details. Order persists. The separate organize menu, summary, insights, transaction history, savings planner, savings fields, and target-date input have been removed.
- One add action per state; refresh and settings in the header.
- Icons bundled locally from [Lucide 0.468.0](https://github.com/lucide-icons/lucide/tree/0.468.0); license in LUCIDE-LICENSE.txt.

## Data
Existing dream records, prices, photos, achieved status, categories, appearance and locally stored legacy fields remain intact. Old savings data is no longer read or displayed but is retained in existing records/backups to avoid silent data loss. New dreams do not create savings records. JSON import accepts older backups. No data reset or migration required. The saved dream array determines tile order; previous sort settings no longer apply.

Local storage is device/browser-specific, has limited capacity, and is not synced automatically. Use Settings → export backup regularly; import replaces local records after confirmation. No accounts, ads, subscriptions, or network APIs.

## Deployment
GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root). Use HTTPS or localhost. For a new release, update the visible version, CSS/JS asset URLs, and service worker cache together. Actual installed mobile testing remains pending.
