# Power Apps: screen formulas and rebuild steps

The app is a blank **phone** canvas app named **Battery Scan** with two screens: `Screen1` (the scan page) and `Dashboard`.

## Data sources

Add these from the **Engineering Hub** SharePoint site (Data → Add data → SharePoint):

- Batteries
- Battery Log
- Battery Models
- Battery Alert Settings

No other connectors are used. Do not add premium connectors: they would need paid licences.

## Rebuilding the app from these files

1. Create a blank phone canvas app named *Battery Scan* and add the four lists.
2. Right-click `Screen1` → **Paste** the contents of `scan-screen-controls.yaml`.
3. Add a blank screen, rename it exactly `Dashboard`, then right-click it → **Paste** `dashboard-controls.yaml`.
4. Right-click `Screen1` → **Paste** `scan-screen-dashboard-button.yaml` (after the Dashboard screen exists).
5. Set the two `OnVisible` formulas below.
6. **Ctrl+S**, then **Publish**, then share with *Everyone in Xavier AI (Pvt) Ltd* (not as co-owner).

## Screen1 → OnVisible

```
If(!varParamDone,
    Set(varParamDone, true);
    Set(varId, Upper(Trim(Coalesce(Param("battery"), ""))));
    Set(varBat, LookUp(Batteries, 'Battery ID' = varId));
    Set(varModel, LookUp('Battery Models', ID = varBat.Model.Id))
);
Set(varIsAdmin, !IsBlank(Find(";" & Lower(User().Email) & ";", ";" & Lower(Coalesce(First('Battery Alert Settings').'Admin Emails', "")) & ";")));
Set(varMsg, "");
Set(varBusy, false)
```

`Param("battery")` reads the battery ID from the QR link (`...&battery=BAT-001`).

## Dashboard → OnVisible

```
If(!varIsAdmin, Navigate(Screen1));
Refresh(Batteries);
Refresh('Battery Alert Settings');
Set(varSel, Blank())
```

## What each scan button writes

| Button | State | Cycle count | Action Due | Warn From |
|---|---|---|---|---|
| Fully charged | Charged | +1 | now + Max Days Fully Charged (7 d) | now + Warn After Days (5 d) |
| Used / flown | Used | – | now + Max Hours Depleted (48 h) | 12 h before due |
| To storage | Storage | – | now + Activation Interval (90 d) | 7 d before due |
| Activation done | Storage | +1 | now + 90 d | 7 d before due |
| Problem – quarantine | Quarantine | – | – | – (needs a note) |

Each button also adds one row to **Battery Log** (action, state after, cycle count, optional voltage and note). The time and the person are recorded automatically.

## Status colour rule (used everywhere)

- **Dark**: State = Quarantine, or Alert Status = End of life
- **Red**: now ≥ Action Due
- **Amber**: now ≥ Warn From
- **Green**: otherwise

## Known Studio quirks

- `OnVisible` does not run while you edit. Preview from the **Dashboard** screen with F5 so Screen1's admin check runs.
- If Studio shows *read-only because you already have editing control elsewhere*, close the other Studio tab or click **Override**.
- Phones run the **published** version. Unpublished edits are invisible to operators.
