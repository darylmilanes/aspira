# Aspira v1.8.1

A private, offline-first mobile dream wishlist. No savings planning or progress tracking.

## Features
- The selected tab's total price appears as a small, muted peso amount on the right of the tab row. It updates automatically with edits, additions, deletion and changes in achieved status, and is not a savings target.
- Tap a dream tile to open its editor directly. Add/edit asks only for dream name, amount in PHP, optional photo, tile color and size; live tile preview, save and cancel. Crop, zoom and position a chosen photo manually; remove or recrop existing photos. One native color control replaces redundant palettes. Editing preserves legacy metadata; saved photos use cover mode.
- Each tab is a single non-scrolling board. Small tiles occupy one grid cell; medium tiles occupy two columns and two rows; wide tiles occupy four columns and two rows. The grid chooses a fitting column count and cell size for the available screen, retaining proportions while adding or removing dreams. Text and padding scale with tile dimensions; at high density labels may become difficult to read or truncate. The live editor preview uses the predicted board size (scaled down if needed). The editor and photo crop panel can scroll independently. More transparent frosted captions with text shadows improve image visibility.
- Hold a tile for about 340 ms and drag for live rearrangement. Drop onto the opposite tab to change achieved status, or onto the bottom delete zone (visible only while dragging) to confirm deletion. The tab bar remains visible; edge auto-scroll is disabled. Cancelled drags restore the original order. Alt+arrows/Home/End reorder, Alt+A changes status, Alt+Delete opens delete confirmation.
- Rapid triple tap opens a lottery suggestion with six different numbers from 01 to 58, randomly selected and sorted. Ordinary tap opens the editor immediately; the gesture is available on the app surface and tiles, not active input/submit/refresh controls. Numbers are random, not predictions.
- Settings and refresh, light/dark/system theme, accent, density, wallpaper, reduced motion, backup/import, installation, and offline support remain.
- Icons are bundled locally from [Lucide 0.468.0](https://github.com/lucide-icons/lucide/tree/0.468.0); license in LUCIDE-LICENSE.txt.

## Data
Existing dreams, photos, prices, achieved status, appearance and older metadata remain intact. The saved dream array determines tile order. Local storage is device/browser-specific, has limited capacity, and is not synced automatically. Export a backup regularly; import replaces local records after confirmation. No accounts, ads, subscriptions or network APIs.

## Deployment
GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root). Use HTTPS or localhost. Update visible version, assets and service worker cache together for a new release. Actual installed mobile testing remains pending.
