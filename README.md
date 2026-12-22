# Barrel Racer Vault — Version 4

## Before updating, back up Version 3

On the iPhone where you have your current records, open **Records > Backup & restore > Download full backup**. Save the JSON backup in a private Files location and export the season CSV too. The old V3 backup and CSV are not encrypted; do not upload them to GitHub. Keep originals of important documents/videos. Do not clear Safari data or remove the Home Screen app.

## Update on iPhone

1. Download the Version 4 ZIP and tap it in the Files app to extract it.
2. In Safari, open https://github.com/barrelracervault/barrel-racer-vault and go to the root of `main`.
3. Choose **Add file > Upload files**. Select all eight extracted files — `app.js`, `index.html`, `styles.css`, `sw.js`, `manifest.webmanifest`, `README.md`, `icon-192.png`, and `icon-512.png`. Upload the files themselves, not the containing folder or ZIP.
4. Commit directly to `main`, with a message such as "Barrel Racer Vault Version 4". Wait for Pages to publish.
5. Close all other copies of the site, including old Safari tabs and Home Screen copies. Open the same app with internet access. It should show **Secure your vault**. If still on V3, close and reopen after the Pages deployment finishes; do not clear data.
6. Choose a strong, unique password (at least 12 characters), confirm it and acknowledge the recovery warning. Save the password securely. Keep the app open during encryption of existing records. Verify your horses, events, runs, documents and media after it opens. The footer says VERSION 4.
7. In Records > Backup & restore, download an encrypted backup. Keep it somewhere private and keep the original V3 safety backup until you've verified the update.

## New race-day tools

- The dashboard focuses on runs, events, winnings and checks won. Detailed fees, expenses and net remain on Records, Events and horse profiles.
- One physical run can contain multiple carryover classes and side-pot payouts. Each has its own fee, division, placement and payout; the run has one time and its own media. Scratched and turnout logs are excluded from actual run counts; older logs without a recorded status remain counted and are not labeled clean. Use Save + another run only for another physical run.
- Set a run status without typing notes. Edit a previous run to add a payout, update a status or save media.
- Save Facebook, SaddleBook, online entry and results links on an event. Open links in a separate browser tab.
- The race date/location form stacks on narrow screens, and date inputs have width constraints for iOS.
- Each event's packing checklist starts from a reusable customizable template. Checked items remain visible with a strikethrough. Change the list, save a new template, or add template items to an existing list while retaining matching check marks. The template is not linked to events already created.
- Open a horse's profile to see document/care status at a glance. Overdue dates are red, due-soon dates are highlighted, and dates not logged or without a reminder are distinguished. For care records, select no reminder, a specific date, or a number of days/weeks/months/years after the completed date. Month/year calculations clamp to the last valid day if needed. Log completion from a recurring record to create a new dated record and mark the old reminder completed. Verify expiration dates against the actual papers and applicable requirements; an app status is not proof of compliance.
- Use the arena dropdown under competition history for that horse's previous runs across years at the selected named arena/location, including their media. Fastest clean time uses only explicitly clean runs. Without an arena name, location is used and can group multiple arenas in one town.
- Tap View on a saved photo, video or PDF for a larger viewer. Images have zoom controls and swipe navigation. PDF display and media support depend on the iPhone's browser/codecs; a separate PDF viewer or saving to Files is available when needed.

## Privacy and recovery

Version 4 migrates the existing IndexedDB stores to encrypted records, including documents, media, preferences and Quick Log text drafts, after successful password setup. It uses browser Web Crypto AES-256-GCM, a random 96-bit IV per encryption, a random salt and PBKDF2-HMAC-SHA-256 with 600,000 iterations. The password is not saved by the app; the key is held in memory while unlocked. Record IDs, encryption metadata and approximate sizes remain visible. The old plaintext draft is removed after a successful migration; prior unencrypted backups or device/browser storage remnants are not securely erased.

The vault locks manually and after approximately five minutes of inactivity while the app runs (if a save or recording is still finishing, locking waits). On returning from background, it checks the timeout again. Quick Log text drafts are preserved, but save your forms and unsaved attachments/voice notes before locking. No password reset, recovery service, cloud sync, or multi-device account is available.

The encrypted JSON backup uses the password in effect when it was created. Restore accepts V4 backups with the correct password and V3 plaintext backups; missing IDs are added without overwriting existing IDs. Configure a new vault on a new device before restoring. If you need the exact earlier state, restore onto a fresh installation rather than importing on top of edited records. The financial CSV is deliberately plaintext. Do not upload private records or backups to the public repository.

This is a local-first prototype, not an independently audited secure document service. The public app source code is separate from your local private records, but a compromised hosting account or future malicious application update, an unlocked or compromised device, weak passwords, browser storage clearing, or memory/storage limits can compromise access or confidentiality. Protect the GitHub account with MFA and keep private originals and backups. Very large media may exceed browser memory or storage. No native scheduled notifications or App Store release yet. Service workers cache only the app shell; browser storage is still subject to eviction. Do not revert to V3 after the database upgrade.

Serve over HTTPS or localhost (rather than opening index.html directly). 
