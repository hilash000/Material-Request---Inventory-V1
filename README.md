# Materials Request Form

A mobile-friendly web app for technicians and foremen: material requests, inventory search by item code,
and inventory filed by asset. Data is stored in a Google Sheet through a Google Apps Script web app.

## Files (keep them in one folder)
| File | Purpose |
|---|---|
| `index.html` | The whole app (page, styles, logic). Set `apiUrl` near the top to your Web App URL. |
| `inventory.json` | Item master list (code, description, group, unit) used for the automatic description and the search tab. |
| `fonts/` (5 `.woff2` files) | Self-hosted typefaces (Barlow Semi Condensed, IBM Plex Mono). Upload the whole folder. |
| `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` | Lets the app install on a phone or computer and open quickly. |
| `materials-request.html` | Old link; forwards to `index.html`. |
| `Code.gs` | Google Apps Script backend. **Not uploaded to the website**; paste it into Apps Script. |

## Setup
1. **Backend**: Google Sheet > Extensions > Apps Script. Paste `Code.gs`, Save. Deploy > New deployment > Web app,
   Execute as **Me**, access **Anyone**. Copy the Web app URL (ends in `/exec`).
2. **Front end**: put the URL in `index.html` (`window.MR_CONFIG={apiUrl:"..."}`) and upload all files except
   `Code.gs` to GitHub Pages (or any web host). Open the site's address.
3. After changing `Code.gs`: Deploy > Manage deployments > pencil > New version > Deploy (URL stays the same).

## Accounts
- Everyone signs in with a username and password. New people tap **Request access**; they can do nothing until an administrator approves them in the **Users** tab (the owner also gets an email).
- **Technician**: New request, their own requests, Item search. **Foreman**: also Dashboard and Assets, and can change status, edit, delete and set stock for everyone. **Administrator**: everything, plus approving people, changing roles, disabling, resetting passwords and removing members.
- The rules are enforced in `Code.gs` (the page only hides what a person may not use). A technician's own requests are the only ones the server sends them.
- **First administrator**: in Apps Script choose `makeSetupCode` and Run, copy the 8-digit code from the execution log, open the form and use "Create the administrator". The code works once.
- Passwords are stored only as salted hashes in the `Users` tab. Five wrong passwords lock an account for 15 minutes. A session lasts 12 hours. Resetting, changing a password or disabling someone signs them out everywhere.
- Lost administrator access: add yourself back by clearing the `Users` tab, then run `makeSetupCode` again.
- Redeploy after updating `Code.gs` (Deploy > Manage deployments > pencil > New version). Google will ask once to allow sending email.

## If you see "An unknown error has occurred"
That text comes from Google, not from this app. The script now retries by itself, so try the action again after a few seconds. If it keeps happening, open Apps Script, pick the function `selfTest`, click Run, and read View > Logs: each line says OK or FAIL for one step. Also check Executions (left menu) for the failed run. Using only one signed-in Google account in the browser (or a private window) avoids many such errors.

## Updating the inventory list
Send the new inventory export and rebuild `inventory.json`, then upload it to the same folder.
Format: `{"groups":[...],"units":[...],"items":[[code, description, groupIndex, unitIndex], ...]}`.

## Screens
- **New request**: the form. Typing an item code fills the description from the inventory list; big − / + buttons set the quantity.
- **Requests**: the list, filtered by tapping a status in the pipeline strip (Pending, Ordered, Issued, Done, Overdue), plus the overview and item summary. On phones each request is a compact card.
- **Dashboard**: everything at a glance. Totals, a status pipe in proportion, requests per month, most requested items, assets with the most open parts (tap one to open it in Assets), usage by commodity group, oldest open items, requests per person, stock to reorder and the latest requests. A period menu (all time, this month, last 90 days, this year) narrows it.
- **Item search**: search the 22,000-item inventory list; Add to request sends an item to the form.
- **Assets**: every requested spare part filed under its asset, with an animated picture per asset.
- Light and dark themes (button in the top bar); the choice is remembered.

## How it behaves
- **Offline-safe**: if there is no signal when a request is submitted, it waits in an outbox on the phone and is
  sent automatically when the connection returns. Retries never create duplicates (every item has a unique ID).
- **Fast**: all items of one request go in a single call; the list is only downloaded again when it changed;
  long lists show 200 rows at a time.
- **Validated twice**: the page and the script both check required fields, quantity (1-100000) and text length.
  Text is stored as plain text, so nothing typed can run as a spreadsheet formula, and the page never runs typed HTML.
- **Accounts and approval**: see "Accounts" below.

## Limits
- The Requests tab holds data for the form; do not add or delete its rows by hand.
- Apps Script allows a limited number of runs per day for free accounts; the page polls every 20 seconds only while open and visible.
