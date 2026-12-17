# Aspira v1.4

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

## Appearance (v1.2)
- Settings → Appearance: dark, light or system theme; preset or custom accent; standard/compact tiles; optional animations and compressed background photo.
- Dream editor: color presets, live tile preview and cover/solid image treatment (the full image remains in dream details).
- Existing localStorage key and dream schema stay compatible; appearance settings and background are included in JSON backups. Restore older backups with default appearance.
- Motion honors device reduced-motion preferences. Dark remains the default. Logos unchanged.

## Dream Insights (v1.3)
- Insights tab and dream detail shortcut: filter all dreams or a single dream, choose 3, 6 or 12 calendar months.
- Monthly net savings diverging chart, deposits/withdrawals totals, current funding balance, best positive-net month, funding history, and 25/50/75/100% milestones.
- Net contributions exclude initial savings; balances include initial savings on the dream creation date. The current month is through today, not month-end. Future-dated transactions are excluded from insights until their date, even though the existing dream detail totals include all recorded entries.
- Historical milestone dates are reconstructed as first day-end crossings using present targets and current transaction history. They can change if targets or transactions are edited; deleted records cannot be recovered in insights. The latest 12 milestones are shown, with a dream filter for individual history.
- No storage migration, new account, network requests, or chart library required.

## Dream organization (v1.4)
- Search dream name, category or description; combine category and priority filters in Dreams and Achieved.
- Organize → sort by custom order, created date, priority, name, target, or progress. Arrange tiles with move-up/down controls and Save. The saved array order and sorting preference survive refresh and backups. Arrangement includes all dreams in the current tab regardless of filters.
- Priorities: high, normal (default for existing dreams), low. Category matching is case-insensitive.
- Date fields display a consistent formatted date while retaining the native date picker and ISO date values. Optional target dates can be cleared. Form fields use consistent sizing and 16px control text.
- Icons use the locally bundled [Lucide 0.468.0](https://github.com/lucide-icons/lucide/tree/0.468.0) set (license in LUCIDE-LICENSE.txt). Common legacy emoji map to equivalent icons; unmatched custom symbols use the goal icon. Original logo assets remain unchanged. No CDN dependencies.

## Deployment
GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root). Hosted under a project subpath, such as https://darylmilanes.github.io/aspira/ or the equivalent configured custom domain. Use HTTPS or localhost.

## Limits
Browser localStorage is not synced or automatically backed up. Export JSON regularly. Large photos may exceed storage quotas. Import replaces all records after confirmation. Custom tile ordering uses accessible move controls. Drag-to-reorder and automated reminders are deferred. Savings projections are estimates based only on manually recorded activity. Installed mobile testing remains pending. v1.4: no paid APIs or ads.

## Versioning
Update app display version, CSS/JS URLs and service-worker cache name together on future releases. Do not clear localStorage on updates.
