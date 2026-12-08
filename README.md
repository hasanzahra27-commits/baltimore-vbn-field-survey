# VBN Field Survey tool

Volunteers use this mobile web app to record whether sampled Baltimore properties show signs of vacancy. The data builds a new training sample for the i-Team's Vacant Building Notice (VBN) prediction model, which today learns only from houses that already have a notice.

The repo holds three things:

| What | Link | Folder | Details |
|---|---|---|---|
| **Survey app** (current version 3.0.1) | https://hasanzahra27-commits.github.io/baltimore-vbn-field-survey/v3/ | [`v3/`](v3/) | [v3/README.md](v3/README.md) |
| **i-Team dashboard** (password protected): live progress charts, and where the i-Team assigns properties to volunteer groups | https://hasanzahra27-commits.github.io/baltimore-vbn-field-survey/v3/dashboard/ | [`v3/dashboard/`](v3/dashboard/) | [How it works](v3/README.md#i-team-dashboard) |
| **Volunteer training** (*Block by Block*): five short modules (about 35 minutes) and a pocket card volunteers save to their phone | https://hasanzahra27-commits.github.io/baltimore-vbn-field-survey/training/ | [`training/`](training/) | Module 3's situations are also in [`training/day-on-the-block-questions.md`](training/day-on-the-block-questions.md) for easy editing |

**Handing the app over?** See [HANDOFF.md](HANDOFF.md), a step-by-step guide to moving the app, dashboard, training and data to the Baltimore i-Team, and optionally on to DHCD.

## How the survey works

Volunteers enter their name, role and group once, and then see only their group's properties. For each property they:

1. Say whether they could observe it. If not, everything else is optional.
2. Register the location at the house, or type the address and time if filling it in later.
3. Tick what they see under **Distress** (including the state of facade damage) and **Occupancy** (signs no one lives there, signs someone is there, and what neighbors told them), then give an occupancy rating: Occupied, Unsure or Vacant.
4. Give an overall distress score from 0 (no signs of distress) to 4 (blue sky vacant).
5. Take front and back photos, plus any other photos with notes.
6. Add comments and submit, or save a draft.

The checklist follows the BXP Vacant Property Indicators Checklist. The app records each tick, but it doesn't calculate a BXP result or show researchers any verdict.

**Offline:** every survey, including photos, is saved on the phone first and uploads automatically once there's signal.

**Where the data goes:** each survey becomes a row in a Google Sheet (downloadable as CSV) and the photos go into Google Drive. Nothing collected in the field goes into this repo. See [v3/backend/README.md](v3/backend/README.md).

## Privacy

GitHub Pages publishes everything in this repo, so the property list (`v3/data/properties.csv`) can be downloaded by anyone with the link. That stays true even if the repo is made private, on every GitHub plan except Enterprise Cloud. The list in the repo is **fake sample data**: check with the City before replacing it with real addresses, and leave out model scores and other sensitive columns. See the Privacy section of [HANDOFF.md](HANDOFF.md#privacy).

## Repo layout

| Path | What it is |
|---|---|
| `v3/` | The current survey app: plain HTML/CSS/JS with no build step |
| `v3/js/config.js` | **The only file to edit when deploying**: upload address and settings |
| `v3/js/checklist.js` | Survey wording and order, score labels and dropdown lists |
| `v3/data/properties.csv` | Property list. **Currently fake sample data.** |
| `v3/data/sample-group-upload/` | Fake per-group files for trying the dashboard's group upload |
| `v3/dashboard/` | The i-Team dashboard |
| `v3/backend/Code.gs` | Google Apps Script that receives surveys and serves the dashboard |
| `v3/tools/dev_server.py` | Local test server that mimics the backend |
| `training/` | The volunteer training |
| `HANDOFF.md` | Handover guide for the i-Team |
| main folder, `v2/` | Older versions of the app (see below) |

## Publishing (GitHub Pages)

On GitHub, go to **Settings → Pages** and set *Source* to *Deploy from a branch*, *Branch* to `main` and the folder to `/ (root)`. The app is then at `https://<owner>.github.io/baltimore-vbn-field-survey/v3/`, the dashboard at `…/v3/dashboard/` and the training at `…/training/`. On a phone, open the app link and use **Add to Home Screen** so it opens like an app and works offline.

## Running locally

```bash
cd v3 && python3 tools/dev_server.py
```

Open http://localhost:8000 for the app or http://localhost:8000/dashboard/ for the dashboard. See [Running locally](v3/README.md#running-locally) for how to test uploads and the dashboard without touching the real Sheet.

## Older versions

The main folder holds v1 (the first field version, at the repo's root link) and [`v2/`](v2/) holds v2 (rebuilt after the October 9 field test). Both still work but are no longer updated, and the handover ignores them. Each version keeps its own surveys and drafts on the phone, so using one doesn't affect another. The v3 upload script also accepts surveys from v1 and v2.
