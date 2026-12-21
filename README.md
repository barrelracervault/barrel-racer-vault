# Barrel Racer Vault — Version 2

## Update your existing GitHub Pages app
1. If you have any saved runs, export the CSV from Records first. Keep your original media as well. The CSV does not include attachment bytes and cannot automatically restore the database.
2. Unzip the downloaded package on your iPhone using Files.
3. Go to https://github.com/barrelracervault/barrel-racer-vault and confirm you are on main.
4. Use Add file > Upload files and choose the six individual files in the extracted folder (index.html, app.js, styles.css, sw.js, manifest.webmanifest, README.md). Do not upload the ZIP or enclosing folder itself. The six files replace the corresponding files at the root.
5. Commit changes to main and allow GitHub Pages to deploy. Open https://barrelracervault.github.io/barrel-racer-vault/ in Safari. With internet access, close and reopen the app, and refresh in Safari if needed. The footer should say VERSION 2. The service worker may take another navigation to pick up changes.
6. Do not clear Safari website data, uninstall the Home Screen app, or change the hosting address to force a refresh — that can remove local records.

## What's included
- Quick Log with editable saved runs, pending payout filter, custom class/division, class fees/payouts, multiple separately itemized side pots, added money (informational), and other expenses.
- Save + another entry, Same event and Repeat last helpers.
- Automatic Events grouping by the normalized event name, race date and location. Create an event by saving its first entry; later entries with the same event details group together. Editing those details on one run may move it to another group.
- Horse profiles, lifetime financial totals, selectable annual dashboard, event finances, CSV export and search.
- Existing attachment retention on edit, photo/video previews, PDFs and optional voice recording.
- Unsaved text draft, offline application shell after first successful load, and on-device IndexedDB records.

## Compatibility and limitations
Same IndexedDB name, version and object stores as the original starter app. Existing runs and horses remain untouched until edited. Old side-pot name and payout migrate into one side-pot line on edit with a fee of zero, since Version 1 had no separate side-pot fee field. Existing class fees remain as recorded; adjust if the old fee included side pots. A new side-pot fee is included in total fees. Net is class and side-pot winnings minus fees and other expenses. Added money is not income. Use other expenses for the portion attributable to an entry (do not enter the full event expense again for each horse).

The app is still local-only: no sign-in, cloud sync, automated backups, calendar, document vault, veterinary reminders or native App Store distribution yet. Local browser storage may be lost if site/app data is removed. Attachments are stored locally; large videos can exceed quota. Draft text is restored, but unsaved media and voice notes are not part of the draft. Microphone recording requires browser support and permission. CSV exports the complete ledger, not attachments. Use the same browser/Home Screen installation and original site URL to retain access to existing local data.

Local testing: serve the folder over HTTP on localhost (e.g. python3 -m http.server 8000), rather than opening index.html directly.
