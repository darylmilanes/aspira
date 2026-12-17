# Aspira v1.0

**Every dream starts somewhere.** A free, mobile-first Windows Phone Metro-inspired PWA for managing dreams and tracking savings.

## Features
- Starts empty, with no sample records.
- Dreams with PHP targets, optional target dates, notes, symbols, tile sizes, colors, and compressed image attachments.
- Add/withdraw savings, edit/delete transactions, and review progress.
- Mark dreams achieved independently of their funding level.
- Dreams, Achieved and Summary views, sorting, localStorage persistence, JSON export/import.
- Offline support and an installable manifest, without accounts, subscriptions or Firebase.

## Deployment
GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root). Hosted under a project subpath, such as https://darylmilanes.github.io/aspira/ or the equivalent configured custom domain. Use HTTPS or localhost.

## Limits
Browser localStorage is not synced or automatically backed up. Export JSON regularly. Large photos may exceed storage quotas. Import replaces all records after confirmation. Manual tile sorting is by creation order; drag-to-reorder, schedules and predictions are deferred. Installed mobile testing remains pending. v1.0: no paid APIs or ads.

## Versioning
Update app display version, CSS/JS URLs and service-worker cache name together on future releases. Do not clear localStorage on updates.
