# Buyback Management Website — Online Edition

This edition adds a single Admin Login, a Google Sheets database stored in your Google Drive, and three independent follow-up check marks: WORK, STITCH and ALL. It retains manual bill entry, date pickers, filters, edit/delete, Excel export and PDF printing.

## Project files
- `index.html`, `style.css`, `script.js`: GitHub Pages website.
- `google-apps-script/Code.gs`: backend API. Deploy this through Google Apps Script.
- `GUJARATI_SETUP_GUIDE.pdf`: Gujarati setup instructions.

## Important setup requirement
The ZIP is prepared for deployment, but it is **not live until you complete the Google setup** below. You must create the Google database, set your private admin password, deploy the Apps Script backend, and paste the Web App URL into `index.html`.

### A. Create the Google Sheets database
1. Sign in to the Google account where you want the database stored.
2. Open https://script.google.com/ and create a **New project**.
3. Open `google-apps-script/Code.gs` from this ZIP and copy all its code into the Apps Script editor, replacing the starter code.
4. Save the project with a name such as `Buyback Website Backend`.
5. In the function dropdown, select `setupBuybackDatabase` and click **Run**. Approve the Google permissions. A spreadsheet named **Buyback Website Database** will be created in your Google Drive.
6. Open **Project Settings** (gear icon) → **Script properties** → **Add script property**. Set:
   - Property: `ADMIN_PASSWORD`
   - Value: choose a strong, private password (at least 12 characters).
   Do not put this password in the website code or share it with anyone.
7. Run `setupBuybackDatabase` again if needed; the existing database will be reused.

### B. Deploy the backend
1. In Apps Script click **Deploy → New deployment**.
2. Select type **Web app**.
3. Set **Execute as: Me**.
4. Set **Who has access: Anyone**. This is needed so the GitHub Pages website can call the endpoint. The API still requires the private Admin password to create a session.
5. Click **Deploy**, authorize if prompted, and copy the Web app URL ending in `/exec`.
6. Treat the URL as private project configuration. Do not publish it in public posts.

### C. Connect the website to the backend
1. Open `index.html` in a text editor.
2. Find this line near the bottom:
   `window.BUYBACK_CONFIG={API_URL:"PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE"};`
3. Replace the placeholder with your copied Web app URL, keeping the quotation marks. Example format:
   `window.BUYBACK_CONFIG={API_URL:"https://script.google.com/macros/s/DEPLOYMENT_ID/exec"};`
4. Save the file.

### D. Publish using GitHub Pages
1. Create a new GitHub repository.
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the repository root. You may also upload the `google-apps-script` folder for safekeeping; it is not executed by GitHub Pages.
3. Open **Settings → Pages**.
4. Under Build and deployment choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
5. Wait for GitHub Pages to show the website URL. Open it and log in with the `ADMIN_PASSWORD` you set in Apps Script.

## How the three status checks work
- WORK, STITCH and ALL are independent checkboxes in each follow-up row.
- Each change is saved to the Google Sheets database.
- The three values are included in Excel export and retained when editing an entry.

## Existing data from the old local-only website
The old ZIP used browser localStorage. This online edition does not automatically import old browser data. If you have old records, open the old version on the original computer/browser and export/backup them before switching. Ask for a migration if you need the old records imported into Google Sheets; do not delete the old browser data until the migration is verified.

## Notes and troubleshooting
- The first setup requires internet access and a Google account.
- If login shows a connection/CORS error, check that the Web App URL is the current `/exec` URL, the deployment is set to **Anyone**, and you are using the deployed web app (not the Apps Script editor URL). If you change backend code later, create a new deployment version or edit the existing deployment to point to the new version.
- Google Apps Script quotas and Google account policies apply. This setup is intended for a small single-admin boutique workflow, not a high-volume multi-user system.
- Keep a separate periodic copy of the Google Sheet as a backup. Do not share the Sheet publicly.
