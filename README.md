# VBN Field Survey tools

Volunteers use these tools to record whether sampled Baltimore properties show signs of vacancy. The data builds a new training sample for the i-Team's Vacant Building Notice (VBN) prediction model, which today learns only from houses that already have a notice.

## Start here: `final/`

Everything the i-Team needs is in [`final/`](final/):

| What | Link | Folder |
|---|---|---|
| **Survey app** (version 3.0.1) | https://hasanzahra27-commits.github.io/baltimore-vbn-field-survey/final/app/ | [`final/app/`](final/app/) ([how it works](final/app/README.md)) |
| **i-Team dashboard** (password protected): live progress charts and volunteer groups | https://hasanzahra27-commits.github.io/baltimore-vbn-field-survey/final/app/dashboard/ | [`final/app/dashboard/`](final/app/dashboard/) |
| **Volunteer training** (*Block by Block*): five short modules and a pocket card | https://hasanzahra27-commits.github.io/baltimore-vbn-field-survey/final/training/ | [`final/training/`](final/training/) |
| **Handover guide** | | [`final/HANDOFF.md`](final/HANDOFF.md) |

The links above change once the repo moves to the i-Team's GitHub account: see [`final/HANDOFF.md`](final/HANDOFF.md).

## Earlier versions: `old/`

[`old/v1/`](old/v1/) is the first version (demonstrated on October 9, 2026) and [`old/v2/`](old/v2/) is the rebuild after the October field test. They're kept for reference, still open at `…/old/v1/` and `…/old/v2/`, and are no longer updated. Don't use them for surveying.

## Privacy

GitHub Pages publishes everything in this repo, so the property list (`final/app/data/properties.csv`) can be downloaded by anyone with the link, even if the repo is made private (except on GitHub Enterprise Cloud). The list here is **fake sample data**: check with the City before replacing it with real addresses. Survey results never go in the repo; they live in the Google Sheet and Drive. See [Privacy in the handover guide](final/HANDOFF.md#privacy).
