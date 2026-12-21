# Barrel Racer Vault — Version 3

## Update from an iPhone

1. In Version 2, export the CSV from Records and keep your original media as a safety precaution. Version 2 does not have a full backup function.
2. Download and unzip the Version 3 ZIP in the Files app.
3. Open https://github.com/barrelracervault/barrel-racer-vault in Safari. Make sure you are on main at the root of the repository.
4. Tap Add file > Upload files. Select all eight files in the extracted folder: app.js, index.html, styles.css, sw.js, manifest.webmanifest, README.md, icon-192.png and icon-512.png. Upload the individual files, not the enclosing folder or ZIP.
5. Commit directly to main, using the message "Barrel Racer Vault Version 3". Wait for Pages to publish.
6. Close other copies of Barrel Racer Vault (including browser tabs and the Home Screen app). Reopen the same app/site with internet access. The footer should say VERSION 3. Close and reopen once more if a cached older version appears. Do not remove the installed Home Screen app or clear Safari website data.
7. In Records > Backup & restore, download a full private backup after confirming that your records are present. Save it in Files/iCloud Drive, not your public GitHub repository.

## What's new

- The competition season selector defaults to the current calendar year, lists recorded years, and offers All years. It controls the dashboard, horse stats, competition records, Events list and CSV. Existing event cards show the whole multi-day event even if it crosses a year boundary; event-wide expenses are assigned to the event's start year. The dashboard counts events with at least one logged run. Upcoming events and expired or due care reminders are visible regardless of the selected year.
- New Event has its own form and saves independently of Quick Log. Add dates, arena, location, producer, added money, entry deadline/status, shared expenses, flyers and notes. Edit event details later, and log multiple horse/class entries under it. Quick Log can also select a saved event or create one from manually typed details.
- The month calendar highlights all race days in each date range. Tap a day to see its races and open the event or flyer. All months are navigable and calendar display is independent of the season filter.
- Horse profiles support photos, registered names, registration numbers, pedigree, birth year, sex and status. Tap View profile for the selected year's results, placements, earnings, numerical best/average times and run history. Care records support documents, vet visits, farrier/shoeing, injections, dental, equipment and other items, with cost, provider, notes and due dates. Reminders appear in the app when due within 30 days or overdue. Clear/reopen them as appropriate. This is not a system push notification feature.
- Version 2's editing, pending payouts, side-pot line items, attachments, voice recordings, Repeat last, Save + another, text draft, and offline app shell are retained.
- Export the selected season's CSV, or select All years for a full financial ledger. Shared event expenses have their own row so they are not duplicated for each horse. Added money is informational, not earned income. Horse financial figures include only attributable entry costs and winnings, not unallocated event-wide costs or horse-care costs. Horse-care costs are reported separately. Times across arenas are not directly comparable; recorded numeric times exclude nonnumeric outcomes.
- Full backup export includes all saved years, horse profiles, events, care records and local attachment and voice blobs in a JSON file. The import adds missing IDs only, retaining existing versions of matching records. Backup creation needs enough memory; very large videos can make it fail. Save backups privately, as they can include sensitive documents. The CSV does not include media. A backup includes saved records, not drafts. Do not upload actual backup files or records to the public GitHub repository.
- A custom horseshoe BRV icon appears in the app and is provided for web-app installation. iOS may retain the prior Home Screen icon on an already installed app; do not remove the app merely to change the icon.

## Data continuity and limitations

Version 3 upgrades the existing IndexedDB from version 1 to version 2, adds events and care object stores, and links old runs to an independent event grouped by their existing event name, race date and location. It does not intentionally erase existing records, profiles, files or notes. Old side-pot amounts still use the Version 2 legacy interpretation. Review the migrated events: past multi-day events with separate dates remain separate event groups unless manually reassigned. You can edit a run and choose a different saved event if its date lies within the event date range.

This is a local-first prototype on the same origin and installation. It has no secure cloud account, cloud synchronization, automated remote backups, payments or native App Store delivery. The full backup is manual; browser storage can be removed, especially if site data is cleared. Do not revert to Version 2 code after database upgrade; it expects an older database version. Saved photo/video/audio previews and recording depend on device codecs, permissions and storage capacity. Unsaved attachments/voice recordings are not persisted in the text draft.

Serve locally using HTTP on localhost or deploy over HTTPS, rather than opening index.html directly. Service workers cache the Version 3 app shell after a successful online load; offline data is held in IndexedDB.
