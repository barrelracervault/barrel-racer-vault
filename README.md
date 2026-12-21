# Barrel Racer Vault — starter build

A phone-first, installable-web-app prototype for a personal barrel racing logbook.

## Included
- Quick run log: event, date, location, horse, class, side pot, entry fee, draw, time, division, placement, payouts and notes.
- Multiple horse profiles.
- Local attachment storage for photos, videos and PDFs.
- Voice-note recording where browser microphone support and permission are available.
- Dashboard totals and CSV export.
- Offline app-shell caching.

## Important limitations
This is a first local prototype, not a production multi-user service. Records and media are stored in the browser's IndexedDB on the device. They do not yet sync to another device, and clearing browser/site data can remove them. Export CSV regularly and retain original media. The app needs HTTPS (or localhost) for service-worker installation and microphone access. Large video files can exceed browser storage quotas.

## Run locally
Serve this folder from a local web server; do not open `index.html` as a `file://` URL. For example:
`python -m http.server 8000`
Then visit `http://localhost:8000`.

## iPhone testing
Deploy the folder to an HTTPS host. Open the URL in Safari, tap Share, then Add to Home Screen. Browser support and available storage vary by iOS version.

## Next production steps
1. Add secure sign-in and a cloud database/storage provider.
2. Add reliable background sync and conflict handling for offline-created runs.
3. Add event-level records with multiple horse/class entries, custom divisions, side-pot ledgers and shared event expenses.
4. Add calendar/flyer management, document vault, vet reminders, farrier/equipment history and richer analytics.
5. Add account export, deletion, privacy controls, backups and subscription/billing only after security review.
