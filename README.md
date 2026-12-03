# Battery Tracker

QR-based tracking for our LiPo battery packs. Every battery carries a QR label. Scanning it with any phone opens a page where the operator taps what they just did. The system keeps each pack's state, cycle count and deadlines, and warns the right people before a pack is damaged by being left in the wrong state.

It runs entirely inside Xavier AI's Microsoft 365: SharePoint lists, a Power Apps page and a Power Automate flow. No servers, no app to install, no extra licences.

**[Open the QR label maker]([https://YOUR-ORG.github.io/battery-tracker/](https://xavier-dev-bimsara.github.io/battery-tracker/qr-label-maker/index.html))** · [Engineering Hub](https://xavieraico.sharepoint.com/sites/EngineeringHub) · [Battery Scan app](https://apps.powerapps.com/play/e/Default-7f55dec2-6265-40f2-8b11-e0c4a45319b8/a/222a6b2d-53ed-4c98-9006-fbb10bd27c2d?tenantId=7f55dec2-6265-40f2-8b11-e0c4a45319b8)

> Replace `YOUR-ORG` above with your GitHub organization name once GitHub Pages is switched on (see [Publishing the label maker](#publishing-the-label-maker)).

---

## How it works

```mermaid
flowchart LR
    A[QR label<br>on battery] --> B[Phone camera<br>opens link]
    B --> C[Battery Scan app<br>Power Apps]
    C -->|one tap| D[(SharePoint lists<br>Engineering Hub)]
    D --> E[Daily check 08:00<br>Power Automate]
    E --> F[Direct Teams message<br>to chosen people]
    D --> G[Dashboard<br>admins only]
```

| Part | What it does |
|---|---|
| **QR label** | A link to the Battery Scan app with the battery's ID in it (`...&battery=BAT-001`). |
| **Battery Scan app** | Shows the battery's status and five action buttons. Opens in Safari or Chrome. |
| **Batteries** list | One row per pack: its current state, cycles and next deadline. |
| **Battery Log** list | One row per scan: who did what, and when. Never edited. |
| **Battery Models** list | The datasheet rules for each battery model. |
| **Battery Alert Settings** list | Who gets alerts and who the dashboard admins are. |
| **Dashboard** | Admins see every pack, release quarantined packs and manage alert recipients. |
| **Daily alert** | Every morning, a Teams message listing packs that need action. |

![Scan page](docs/screenshots/scan-page-battery.png)

---

## For operators

1. **Scan** the label with the normal phone camera and tap the link. The first time, sign in with your work account.
2. **Read** the card. The banner colour tells you the status.
3. **Tap one button** for what you just did. Everything else is filled in automatically.

| Button | Use it when | Effect |
|---|---|---|
| **Fully charged** | A full charge has finished | +1 cycle. Fly it or bring it to storage voltage within **7 days**. |
| **Used / flown** | The pack has been used | Recharge within **48 hours**. |
| **To storage** | Pack is at 22.68–23.4 V and stored | Next activation cycle due in **90 days**. |
| **Activation done** | A storage activation cycle is complete | +1 cycle. Resets the 90 days. |
| **Problem – quarantine** | Swollen, damaged, hot, smells | Type a note first. Pack is locked until an admin releases it. |

| Colour | Meaning |
|---|---|
| 🟢 Green | OK, nothing due |
| 🟠 Amber | Due soon, plan the next action |
| 🔴 Red | Overdue, act today |
| ⚫ Dark | Quarantined or end of life, do not use |

No label? Open the app link and type the battery ID.

**Good habits:** only tap *Fully charged* after a real full charge (top-ups are not cycles). Practise on a test battery such as `TEST-001`, not a real one.

---

## For admins

### Dashboard
Admins (listed in *Admin Emails*) see a **Dashboard** button at the top of the scan page. It shows all packs, most urgent first, lets you open a pack or release it from quarantine, add or remove alert recipients and admins by email, and switch daily alerts on or off.

![Dashboard](docs/screenshots/dashboard.png)

### Registering a new battery
1. **Batteries** list → **+ New**: Battery ID (next number, e.g. `BAT-004`), Model, Serial No., Date Received, State, Cycle Count. Leave the date columns empty.
2. **[QR label maker](https://YOUR-ORG.github.io/battery-tracker/)**: type the ID → **Download PDF** → print at 100 %.
3. Laminate the label and stick it on.
4. **Scan it once** and tap its current state. This starts its deadlines; a never-scanned pack never alerts.

New battery **model**? Add a row to **Battery Models** with its datasheet limits first.

### Undoing a wrong scan
1. **Batteries** → the battery's **⋯ → Version history** → **Restore** the version before the mistake.
2. Delete the matching row in **Battery Log**.

---

## Datasheet rules (Tattu 36Ah 6S, TATTU-36A-6S)

| Rule | Value | Source |
|---|---|---|
| Max time fully charged | 7 days (amber at 5) | Grepow spec DOC NO. 017 Rev A, App. 1 §3.1 |
| Storage voltage | 22.68–23.4 V (3.78–3.9 V/cell) | §2.3, App. 1 §3.1 |
| Storage activation cycle | Every 90 days (amber at 83) | App. 1 §3.2 |
| Cycle life | ≥ 300 cycles to 80 % (amber at 240) | §2.3 |
| Charging temperature | 10–50 °C | App. 1 §1.3 |
| Recharge after use | 48 hours | **Company rule** (not in datasheet) |

Rules live in the **Battery Models** list, so changing a value there applies to every pack of that model from its next scan. The datasheet itself is confidential and is kept in SharePoint (*CAD & Product Library → PRJ-001 Battery Pack → 05 Specs & Datasheets*), not in this repo.

---

## Publishing the label maker

The label maker is a single web page in [`qr-label-maker/`](qr-label-maker/). Its QR and PDF libraries are stored in the repo, so it needs nothing from the internet once loaded.

**Switch on GitHub Pages (once):** repo **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**. After a minute it is live at `https://YOUR-ORG.github.io/battery-tracker/` (the root page forwards to the label maker).

> ⚠️ Unless your organization uses GitHub Enterprise with **private Pages**, a Pages site is public on the internet. The page contains no secrets (scanning still requires a Xavier AI sign-in), but it does reveal the tenant and app IDs in the QR links. Agree this with IT first.

Using it: type IDs (or a range) → **Download PDF** (A4, 9 standard or 20 small labels per page) or **Print**. A link like `.../battery-tracker/#BAT-004,BAT-005` opens with those IDs filled in.

Offline alternative: **Code → Download ZIP**, unzip, open `qr-label-maker/index.html`.

If the Battery Scan app is ever recreated, update `APP_URL` near the top of the script in `qr-label-maker/index.html`.

---

## Repository contents

| Path | Contents |
|---|---|
| `qr-label-maker/` | Label maker page and its bundled libraries (`vendor/`, MIT licensed) |
| `power-apps/` | App controls to paste into Power Apps Studio, plus `formulas.md` (rebuild steps) |
| `power-automate/daily-alert-flow.md` | How to build the daily Teams alert flow |
| `sharepoint/list-schema.md` | The four lists and every column |
| `templates/` | Battery enclosure BOM templates (Excel) |
| `docs/screenshots/` | Screenshots used in this README |

---

## Cost and limits

- Covered by Microsoft 365 business licences: canvas app and flow use **standard connectors only** (SharePoint, Teams). Adding a premium connector would require paid Power Apps/Automate licences.
- Storage is negligible: about 4–5 KB per scan.
- SharePoint list views slow down past 5,000 items. Index Battery Log's *Battery ID* and *Created* columns before it gets there.
- Phones need an internet connection to log a scan.

## Status

| Item | Status |
|---|---|
| SharePoint lists | ✅ Live |
| Battery Scan app + dashboard | ✅ Built — publish and share with the organization |
| QR label maker | ✅ In this repo — switch on GitHub Pages |
| Daily Teams alert flow | ⏳ To build ([steps](power-automate/daily-alert-flow.md)) |

## Owner

Bimsara Gunawardana — bimsara.g@xavierai.co
