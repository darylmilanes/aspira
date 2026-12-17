# Aspira v1.1

**Every dream starts somewhere.** A free, mobile-first Windows Phone Metro-inspired PWA for managing dreams and tracking savings.

## Features
- Starts empty, with no sample records.
- Dreams with PHP targets, optional target dates, notes, symbols, tile sizes, colors, and compressed image attachments.
- Add/withdraw savings, edit/delete transactions, and review progress.
- Mark dreams achieved independently of their funding level.
- Dreams, Achieved and Summary views, sorting, localStorage persistence, JSON export/import.
- Offline support and an installable manifest, without accounts, subscriptions or Firebase.

## Savings planner (v1.1)
- Open a dream to see remaining funding, target date, daily/weekly/average-month savings requirements and status.
- Projected funding date and actual daily pace use dated net deposits and withdrawals through today over the observation period (at least seven days), excluding initial savings from pace.
- No deadline: add one using Edit Dream. A due or overdue deadline has no forward recurring requirement; show remaining funds instead.
- The original localStorage key and backup schema remain unchanged; no data reset or migration required.

## Deployment
GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root). Hosted under a project subpath, such as https://darylmilanes.github.io/aspira/ or the equivalent configured custom domain. Use HTTPS or localhost.

## Limits
Browser localStorage is not synced or automatically backed up. Export JSON regularly. Large photos may exceed storage quotas. Import replaces all records after confirmation. Manual tile sorting is by creation order; drag-to-reorder and automated reminders are deferred. Savings projections are estimates based only on manually recorded activity. Installed mobile testing remains pending. v1.1: no paid APIs or ads.

## Versioning
Update app display version, CSS/JS URLs and service-worker cache name together on future releases. Do not clear localStorage on updates.
