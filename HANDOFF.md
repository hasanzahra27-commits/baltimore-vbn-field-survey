# Handing off the VBN Field Survey app

This guide moves the app, the i-Team dashboard and the volunteer training from the student team to the **Baltimore i-Team**. If DHCD later wants to keep the app running, the i-Team follows the same steps to pass it on to DHCD.

There's nothing to install and no coding. It takes about an hour in total.

## What you're getting

| What | Where in the repo | Link today |
|---|---|---|
| **Survey app** for volunteers' phones (version 3.0.1) | `v3/` | `https://hasanzahra27-commits.github.io/baltimore-vbn-field-survey/v3/` |
| **i-Team dashboard**: live progress charts and group assignment, password protected | `v3/dashboard/` | `…/v3/dashboard/` |
| **Volunteer training** (*Block by Block*): five short modules and a pocket card | `training/` | `…/training/` |
| **Results**: one row per survey in a Google Sheet, photos in Google Drive | not in the repo | shared with you in step 2 |

The repo also holds two older versions of the app (`v1` in the main folder, and `v2`). You can ignore them.

## Before you start

- **Accounts.** The i-Team needs a **Google account** and a **GitHub account** (sign up at github.com). Use team accounts, not one person's own, so the app doesn't depend on any one person.
- **Who does what.** The current owners (Zahra and Emma) handle the parts marked **Students**. The i-Team handles the parts marked **i-Team**.
- **Pause surveying.** Ask researchers to stop submitting surveys during the handoff. Each of them should open the app and check that the badge at the top says **All uploaded ✓**.
- **Read "Privacy" below first.** It affects where you put the real property list.

## 1. Set up the results spreadsheet (i-Team, about 10 minutes)

Follow [v3/backend/README.md](v3/backend/README.md), signed in to the i-Team Google account. You'll create a new Google Sheet, paste in the upload script from [`v3/backend/Code.gs`](v3/backend/Code.gs) (and [`v3/backend/appsscript.json`](v3/backend/appsscript.json)), and get a **web app address** ending in `/exec`. Keep that address for step 3.

Before deploying, fill in these settings at the top of `Code.gs`, in the Apps Script editor only (never in the repo):

- `DASHBOARD_PASSWORD`: the password for the i-Team dashboard. With no password, the dashboard is off.
- `BUG_REPORT_EMAIL`: the i-Team contact who should get bug reports from the app's 🐞 button.

## 2. Copy over the results collected so far (Students and i-Team, about 10 minutes)

1. **Students:** share the current results Sheet and the **VBN Field Survey Photos** folder in Google Drive with the i-Team account.
2. **i-Team:** in the new Sheet, add a tab named exactly `Surveys`. Rename the empty first tab if there is one.
3. **i-Team:** in the old Sheet, open the **Surveys** tab, click the grey box in the top-left corner to select everything, and copy it. In the new Sheet's `Surveys` tab, click cell A1 and paste. Do the same for the **Bug reports** and **Groups** tabs if the old Sheet has them.
4. **i-Team:** in the new `Surveys` tab, delete the columns `code_enforcement_officer`, `bxp_c_count`, `bxp_d_count`, `bxp_meets_vacancy_criteria` and `bxp_criteria_met_via`. The app stopped collecting them in version 3.0.1. Only surveys from before then have values in them, so download a copy of the old Sheet first if you might want those values later.
5. **i-Team:** in Google Drive, right-click the shared photo folder, choose **Download**, then upload the downloaded folder to the i-Team's Drive so you have your own copy.

The photo links in the copied rows still point to the students' Drive. Students: keep the original photo folder and leave it shared.

## 3. Move the repo to the i-Team (Students and i-Team, about 15 minutes)

1. **Students:** make sure all changes are merged into `hasanzahra27-commits/baltimore-vbn-field-survey`, the repo the live links are published from.
2. **Students:** on github.com, open that repo and go to **Settings**, then **General**. Scroll to the bottom, click **Transfer**, and enter the i-Team's GitHub username.
3. **i-Team:** accept the transfer from the email GitHub sends.
4. **i-Team:** in the repo, go to **Settings**, then **Pages**. Check it says **Deploy from a branch**, branch **main**, folder **/ (root)**.
5. **i-Team:** connect the app to your new Sheet. Open `v3/js/config.js` and click the pencil ✏️ to edit it. Replace the address between the quotes after `SYNC_URL:` with your web app address from step 1. Click **Commit changes**.

**All three links change** to start with `https://<i-Team GitHub username>.github.io/baltimore-vbn-field-survey/`, and the old links stop working:

- App: `…/v3/`. Send researchers the new link and ask them to add it to their phone's Home Screen again.
- Dashboard: `…/v3/dashboard/`
- Training: `…/training/`

## 4. Add the real property list (i-Team, about 10 minutes)

1. Make a spreadsheet with columns `block_lot` and `address`, plus optional columns like `neighborhood`. Any extra column is shown to researchers on the survey screen and copied into each survey's row, except those listed in `HIDDEN_PROPERTY_FIELDS` in `v3/js/config.js` (by default `model_score` and `sample_group`).
2. In Excel or Sheets, save or download it as a **CSV** file named `properties.csv`.
3. In the repo, open `v3/data`, click **Add file**, then **Upload files**, upload it to replace the old one (which holds fake addresses), and click **Commit changes**. Phones pick up the new list the next time they open the app with signal.

Every property you want surveyed must be on this list. The dashboard assigns groups but can't add properties.

## 5. Split the properties into volunteer groups (i-Team, about 10 minutes)

Volunteers pick their group when they first open the app, then see only that group's properties. Staff whose role is *i-Team staff* can also pick **All groups**. Do this on the [dashboard](v3/README.md#i-team-dashboard):

- **From files (easiest for a whole sample):** make one spreadsheet per group with a `block_lot` column (`BLOCKLOT` works too), save each as CSV named after its group (`Group 1.csv`, `Group 2.csv`, …; `1.csv` also means "Group 1"), and put them in one folder. On the dashboard, click **Upload a folder**, check the preview, and click **Apply**. The dashboard can't read Excel (`.xlsx`) files, so save them as CSV first. [`v3/data/sample-group-upload/`](v3/data/sample-group-upload/) has four fake files to practise with.
- **By hand:** tick properties in the dashboard's table, type or pick a group name, and click **Assign selected**.
- **Any number of groups.** A group is just a name. To add one, assign properties to a new name. To get rid of one, move its properties to other groups or click **Remove group**, which leaves them unassigned. Unassigned properties are only visible to i-Team staff who pick **All groups**.

Changes reach volunteers' phones within about a minute, next time they have signal. Group assignments are saved on the `Groups` tab of the Sheet.

## 6. Check everything works (i-Team, about 10 minutes)

1. **Dashboard.** Open the dashboard link and log in with `DASHBOARD_PASSWORD`. You should see the surveys copied over in step 2.
2. **App.** On a phone, open the new app link, pick a group, and check you see that group's properties.
3. **Test survey.** Submit one survey of a real property, check it appears on the `Surveys` tab, then delete that row and its photo folder in Drive.
4. **Bug reports.** In the app, tap 🐞 and send a test report. It should appear on a **Bug reports** tab in your Sheet and arrive by email.

## Privacy

- **The published pages are public, even if the repo is private.** GitHub Pages publishes everything in the repo, including `v3/data/properties.csv`, so anyone with the link can download it. Making the repo private hides the code on github.com, but publishing Pages from a private repo needs a paid GitHub plan, and the site itself stays public on every plan except GitHub Enterprise Cloud, which can limit a Pages site to signed-in members of your organization. Before uploading the real list, check with the City whether its addresses can be public. Leave out model scores and anything else sensitive.
- **Survey results never go in the repo.** Names, notes, locations and photos go only to the Google Sheet and Drive, and only people you share them with can see them. Keep that sharing to the people who need it.
- **The dashboard password is checked by Google, not the page.** The dashboard only receives the columns it charts: no names, comments, locations or photos.
- **Know what the upload address shows.** Anyone with the web app address (it's in `v3/js/config.js`, so it's public) can see which block-lots have been surveyed, when, and the name of the last person who surveyed each one. Volunteers' phones use this to mark properties as already surveyed. If volunteers' names shouldn't be visible this way, ask a developer to remove them from that response.
- **Photos.** Confirm that storing photos of private homes in Google Drive meets City data policy.

## What changed in version 3.0.1 (for whoever analyzes the data)

- `c2_multiple_boarded_openings` keeps its name, but the question now reads "One or more boarded windows or doors" (it was "More than one").
- The app no longer asks whether the researcher is a code enforcement officer, and no longer calculates the BXP result, so those columns are gone (see step 2).
- New column `photo_count`: the total number of photos on the survey.
- The location note no longer shows GPS accuracy, but `gps_accuracy_m` is still recorded.
- `app_version` on each row says which version sent it.

## After the handoff

Keeping the app running takes one person:

- **Update the property list** when the sample changes, as in step 4, and reassign groups as in step 5.
- **Watch progress** on the dashboard.
- **Read the results** in the Google Sheet. To export them, choose **File → Download → Comma-separated values (.csv)**.
- **Respond to bug reports** that arrive by email.
- **Edit the training.** Module 3's situations are also in [`training/day-on-the-block-questions.md`](training/day-on-the-block-questions.md) for easy editing; other text is in `training/index.html`.

There are no servers to run and nothing to pay for.
