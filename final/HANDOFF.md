# Handing off the VBN Field Survey app

This guide moves the app, the i-Team dashboard and the volunteer training from the student team to the **Baltimore i-Team**. If DHCD later wants to keep the app running, the i-Team follows the same steps to pass it on to DHCD.

There's nothing to install and no coding. It takes about an hour in total.

## What you're getting

| What | Where in the repo | Link today |
|---|---|---|
| **Survey app** for volunteers' phones (version 3.0.1) | `final/app/` | `https://hasanzahra27-commits.github.io/baltimore-vbn-field-survey/final/app/` |
| **i-Team dashboard**: live progress charts and group assignment, password protected | `final/app/dashboard/` | `…/final/app/dashboard/` |
| **Volunteer training** (*Block by Block*): five short modules and a pocket card | `final/training/` | `…/final/training/` |

Everything you need is in the repo's `final/` folder. The `old/` folder keeps the two earlier versions of the app (v1 and v2) for reference; you can ignore it.

**No data comes with it.** Every survey, photo, group assignment and bug report sent so far was test data from the student team, and the property list in the repo (`final/app/data/properties.csv`) is fake. The i-Team starts with a new, empty results Sheet. Nothing needs to be copied over.

## Before you start

- **Accounts.** The i-Team needs a **Google account** and a **GitHub account** (sign up at github.com). Use team accounts, not one person's own, so the app doesn't depend on any one person. The GitHub account must not already have a repo named `baltimore-vbn-field-survey`.
- **Who does what.** The current owners (Zahra and Emma) handle the parts marked **Students**. The i-Team handles the parts marked **i-Team**.
- **Read "Privacy" below first.** It affects where you put the real property list.

## 1. Set up the results spreadsheet (i-Team, about 10 minutes)

Do this signed in to the i-Team's **Google account**: it will own the survey results and photos. At the end you'll have a **web app address** ending in `/exec`, which you need in step 2.

**Create the Sheet and script**

1. Create a new Google Sheet and name it something like *VBN Field Survey Data*.
2. In the Sheet, open **Extensions → Apps Script**.
3. In another tab, open [`final/app/backend/Code.gs`](app/backend/Code.gs) on GitHub and click the **Copy raw file** button (two overlapping squares, top right of the file). Back in Apps Script, delete the sample code and paste.
4. At the top of the pasted script, type these settings between the quotes (`''`). Set them only here in Apps Script, never in the repo, which is public:
   - `DASHBOARD_PASSWORD`: the password for the i-Team dashboard. With no password, the dashboard is off.
   - `BUG_REPORT_EMAIL`: who should get bug reports from the app's 🐞 button. A shared inbox works best.
   - Leave `SHARED_KEY` empty. If it doesn't match the same setting in `final/app/js/config.js`, every upload is rejected.
5. Limit the script's permissions:
   1. Click the ⚙️ **Project Settings** icon on the left.
   2. Tick **Show "appsscript.json" manifest file in editor**.
   3. Go back to the **Editor** (the `< >` icon) and open `appsscript.json`.
   4. Replace its contents with [`final/app/backend/appsscript.json`](app/backend/appsscript.json), copied the same way as in step 3.
6. Click **Save**.

**Deploy it as a web app**

1. Click **Deploy → New deployment**.
2. Click the gear icon and choose **Web app**.
3. Set **Execute as** to *Me*.
4. Set **Who has access** to *Anyone*. Volunteers' phones send data without signing in, so this setting is required.
5. Click **Deploy**, then **Authorize access**. Google will warn *"Google hasn't verified this app"*, which is normal for your own script. Click **Advanced → Go to (project name) (unsafe)**, check the permissions match the table below, then click **Allow**.
6. Copy the **Web app URL**. It ends in `/exec`. Keep it for step 2.

Step 5 of "Create the Sheet and script" makes the script ask only for these permissions:

| Google's wording | What it means |
|---|---|
| *See, edit, create and delete only the specific Google Drive files that you use with this app* | Only the photo folders it creates. It can't see anything else in your Drive. |
| *See, edit, create and delete only the spreadsheets that this application has been installed in* | Only this one Sheet. |
| *Connect to an external service* | Lets the script call Google's own Drive upload service. It's needed because of the narrow Drive permission. |
| *Send email as you* | Emails bug reports to `BUG_REPORT_EMAIL`. It can't read your email. |

If Google asks for access to **all** of your Drive or spreadsheets, the permissions step didn't save. Cancel and redo it.

The `Surveys`, `Groups` and `Bug reports` tabs are created automatically the first time they're needed. You don't need to create a photo folder. The script makes one called *VBN Field Survey Photos* in this Google account's My Drive the first time a survey with photos arrives, with a subfolder for each property. Don't make your own folder with that name, since the script won't use it. You can rename or move the script's folder later, but don't delete it, or photo uploads will fail.

## 2. Move the repo to the i-Team (Students and i-Team, about 15 minutes)

1. **Students:** make sure all changes are merged into `hasanzahra27-commits/baltimore-vbn-field-survey`, the repo the live links are published from.
2. **Students:** on github.com, open that repo and go to **Settings**, then **General**. Scroll to the bottom, click **Transfer**, and enter the i-Team's GitHub username.
3. **i-Team:** accept the transfer from the email GitHub sends.
4. **i-Team:** in the repo, go to **Settings**, then **Pages**. Check it says **Deploy from a branch**, branch **main**, folder **/ (root)**.
5. **i-Team:** connect the app to your new Sheet. Open `final/app/js/config.js` and click the pencil ✏️ to edit it. Replace the address between the quotes after `SYNC_URL:` with your web app address from step 1. Click **Commit changes**.

Until step 5 is done, the app still sends surveys to the students' test Sheet, so don't start surveying before then.

**All three links change** to start with `https://<i-Team GitHub username>.github.io/baltimore-vbn-field-survey/`, and the old links stop working:

- App: `…/final/app/`. Send researchers the new link and ask them to add it to their phone's Home Screen again. Anyone who tried the old link can delete it from their Home Screen.
- Dashboard: `…/final/app/dashboard/`
- Training: `…/final/training/`

## 3. Add the real property list to the app and dashboard (i-Team, about 10 minutes)

The app and the dashboard share **one property list**: `final/app/data/properties.csv` in the repo. There's no separate upload on the dashboard. When you replace this file, both update:

- **App:** volunteers see the properties in their group.
- **Dashboard:** the **Still to survey** count, and the **Assign properties to groups** table you use in step 4.

Until you replace it, both show the fake addresses that come with the repo.

1. Make a spreadsheet with one row per property and these columns (the names must match exactly, in lower case):
   - `block_lot` (required): the property's block-lot, e.g. `0123 045`. Each must be unique.
   - `address` (required): the street address volunteers will see.
   - `neighborhood` (optional): shown on the app and in the dashboard's table, and searchable there.
   - `group` (optional): a starting group for each property, e.g. `Group 1`. You can leave it out and assign groups on the dashboard in step 4 instead. A group set on the dashboard always wins over this column.
   - Any other column is shown to researchers on the survey screen and copied into each survey's row, except those listed in `HIDDEN_PROPERTY_FIELDS` in `final/app/js/config.js` (by default `model_score` and `sample_group`). Remember the file is public (see "Privacy"), so hiding a column from researchers doesn't keep it private.

   Rows missing a `block_lot` or an `address` are skipped by both the app and the dashboard.
2. In Excel or Sheets, save or download it as a **CSV** file named `properties.csv`.
3. In the repo, open `final/app/data`, click **Add file**, then **Upload files**, upload it to replace the old one (which holds fake addresses), and click **Commit changes**.
4. Wait a minute or two for GitHub Pages to publish it, then open the dashboard and reload the page. The table under **Assign properties to groups** should list your real properties, and **Still to survey** should match the number of rows in your file. If it still shows the fake addresses, wait a little longer and reload again.

Phones pick up the new list the next time they open the app with signal.

Every property you want surveyed must be on this list. The dashboard assigns groups but can't add properties, so to add or remove properties later, edit the spreadsheet and upload `properties.csv` again the same way. Group assignments made on the dashboard are kept for every block-lot still on the list.

## 4. Split the properties into volunteer groups (i-Team, about 10 minutes)

Volunteers pick their group when they first open the app, then see only that group's properties. Staff whose role is *i-Team staff* can also pick **All groups**. Do this on the [dashboard](app/README.md#i-team-dashboard):

- **From files (easiest for a whole sample):** make one spreadsheet per group with a `block_lot` column (`BLOCKLOT` works too), save each as CSV named after its group (`Group 1.csv`, `Group 2.csv`, …; `1.csv` also means "Group 1"), and put them in one folder. On the dashboard, click **Upload a folder**, check the preview, and click **Apply**. The dashboard can't read Excel (`.xlsx`) files, so save them as CSV first. [`final/app/data/sample-group-upload/`](app/data/sample-group-upload/) has four fake files to practise with; they only match the fake property list, so practise before step 3 or not at all.
- **By hand:** tick properties in the dashboard's table, type or pick a group name, and click **Assign selected**.
- **Any number of groups.** A group is just a name. To add one, assign properties to a new name. To get rid of one, move its properties to other groups or click **Remove group**, which leaves them unassigned. Unassigned properties are only visible to i-Team staff who pick **All groups**.

Changes reach volunteers' phones within about a minute, next time they have signal. Group assignments are saved on the `Groups` tab of the Sheet.

## 5. Check everything works (i-Team, about 10 minutes)

1. **Dashboard.** Open the dashboard link and log in with `DASHBOARD_PASSWORD`. It should load with no surveys yet, and its **Assign properties to groups** table should list your real properties from step 3, with the groups from step 4.
2. **App.** On a phone, open the new app link, pick a group, and check you see that group's properties.
3. **Test survey.** Submit one survey of a real property and check it appears on the `Surveys` tab and on the dashboard. Then delete that row and its photo folder in Drive.
4. **Bug reports.** In the app, tap 🐞 and send a test report. It should appear on a **Bug reports** tab in your Sheet and arrive by email.

## 6. The student demo copy (nothing for the i-Team to do)

The students keep a separate **demo copy** for their course grading at `https://hasanzahra27-commits.github.io/baltimore-vbn-field-survey-demo/`. It runs the same code with fake addresses, and its surveys go to the students' own test Sheet, not yours. Don't send volunteers that link: they should only use the i-Team's link from step 2.

## Privacy

- **The published pages are public, even if the repo is private.** GitHub Pages publishes everything in the repo, including `final/app/data/properties.csv`, so anyone with the link can download it. Making the repo private hides the code on github.com, but publishing Pages from a private repo needs a paid GitHub plan, and the site itself stays public on every plan except GitHub Enterprise Cloud, which can limit a Pages site to signed-in members of your organization. Before uploading the real list, check with the City whether its addresses can be public. Leave out model scores and anything else sensitive.
- **Survey results never go in the repo.** Names, notes, locations and photos go only to the Google Sheet and Drive, and only people you share them with can see them. Keep that sharing to the people who need it.
- **The dashboard password is checked by Google, not the page.** The dashboard only receives the columns it charts: no names, comments, locations or photos.
- **Know what the upload address shows.** Anyone with the web app address (it's in `final/app/js/config.js`, so it's public) can see which block-lots have been surveyed, when, and the name of the last person who surveyed each one. Volunteers' phones use this to mark properties as already surveyed. If volunteers' names shouldn't be visible this way, ask a developer to remove them from that response.
- **Photos.** Confirm that storing photos of private homes in Google Drive meets City data policy.

## For whoever analyzes the data

- `app_version` on each row says which version of the app sent it. Every real survey will come from 3.0.1 or later.
- `c2_multiple_boarded_openings` keeps its old name, but the question reads "One or more boarded windows or doors".
- `photo_count` is the total number of photos on the survey.
- The app doesn't calculate a BXP result or ask whether the researcher is a code enforcement officer. The location note no longer shows GPS accuracy, but `gps_accuracy_m` is still recorded.

## After the handoff

Keeping the app running takes one person:

- **Update the property list** when the sample changes, as in step 3 (this updates the app and the dashboard together), and reassign groups as in step 4.
- **Watch progress** on the dashboard.
- **Read the results** in the Google Sheet. To export them, choose **File → Download → Comma-separated values (.csv)**.
- **Respond to bug reports** that arrive by email.
- **Change the upload script** only with **Deploy → Manage deployments → ✏️ → Version: New version**, which keeps the same address. A *New deployment* gets a new address, and the app stops uploading until `SYNC_URL` is updated.
- **Edit the training.** Module 3's situations are also in [`final/training/day-on-the-block-questions.md`](training/day-on-the-block-questions.md) for easy editing; other text is in `final/training/index.html`.

There are no servers to run and nothing to pay for.
