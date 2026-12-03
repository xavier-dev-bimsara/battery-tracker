# SharePoint lists

Site: **Engineering Hub** (`https://xavieraico.sharepoint.com/sites/EngineeringHub`). Organization-wide access: everyone in Xavier AI can view and edit. All four lists have version history on.

Internal column names are in brackets; Power Apps and Power Automate use them.

## Battery Models: datasheet rules, one row per model

| Column | Type | TATTU-36A-6S value |
|---|---|---|
| Model ID [Title] | Text | TATTU-36A-6S |
| Manufacturer | Text | Shenzhen Grepow (Tattu) |
| Part Number [PartNumber] | Text | GRP9888190-22.2V-36000mAh-XT90S-F |
| Chemistry | Text | LiPo |
| Cell Configuration [CellConfig] | Text | 6S1P |
| Nominal Voltage (V) [NominalVoltage] | Number | 22.2 |
| Capacity (mAh) [CapacitymAh] | Number | 36000 |
| Max Days Fully Charged [MaxDaysFull] | Number | 7 |
| Warn After Days Fully Charged [WarnDaysFull] | Number | 5 |
| Max Hours Depleted (company rule) [MaxHoursDepleted] | Number | 48 |
| Storage Activation Interval (days) [ActivationDays] | Number | 90 |
| Warn Days Before Activation [WarnDaysActivation] | Number | 7 |
| Storage Voltage Min (V) [StorageVMin] | Number | 22.68 |
| Storage Voltage Max (V) [StorageVMax] | Number | 23.4 |
| Full Charge Voltage (V) [FullChargeV] | Number | 25.2 |
| Rated Cycle Life [RatedCycles] | Number | 300 |
| Warn at Cycle Count [WarnCycles] | Number | 240 |
| Charge Temp Min (C) [ChargeTempMin] | Number | 10 |
| Charge Temp Max (C) [ChargeTempMax] | Number | 50 |
| Warranty (months) [WarrantyMonths] | Number | 12 |
| Source / Notes [SourceNotes] | Multi-line text | Spec reference |

## Batteries: one row per physical pack

| Column | Type | Notes |
|---|---|---|
| Battery ID [Title] | Text | Must match the QR label, e.g. BAT-001 |
| Model | Lookup → Battery Models | |
| Serial No. [SerialNo] | Text | |
| State [BatteryState] | Choice | Charged, Used, Storage, Quarantine, Retired |
| Cycle Count [CycleCount] | Number | Full charges only |
| Last Full Charge [LastFullCharge] | Date and time | |
| Last Activation [LastActivation] | Date | |
| State Since [StateSince] | Date and time | |
| Action Due [DueDate] | Date and time | Set by the app |
| Warn From [WarnDate] | Date and time | Set by the app |
| Next Action [NextAction] | Text | Set by the app |
| Alert Status [AlertStatus] | Choice | OK, Due soon, Overdue, Quarantine, End of life |
| Last Scanned By [LastScanBy] | Text | Set by the app |
| Date Received [DateReceived] | Date | |
| Warranty End [WarrantyEnd] | Date | |
| Notes [BatteryNotes] | Multi-line text | |

The default view colours each row green, amber, red or dark using the same rule as the app.

## Battery Log: one row per scan, never edited

| Column | Type |
|---|---|
| Battery ID [Title] | Text |
| Battery | Lookup → Batteries |
| Action [ScanAction] | Choice: Fully charged, Used / flown, To storage, Activation done, Problem |
| State After [StateAfter] | Choice |
| Cycle Count After [CycleAfter] | Number |
| Pack Voltage (V, optional) [PackVoltage] | Number |
| Note [ScanNote] | Multi-line text |

*Created* and *Created By* (built in) record when and who.

## Battery Alert Settings: one row (ID 1)

| Column | Type | Notes |
|---|---|---|
| Setting [Title] | Text | "Default" |
| Recipient Emails [RecipientEmails] | Multi-line text | Emails separated by `;` – who gets Teams alerts |
| Admin Emails [AdminEmails] | Multi-line text | Emails separated by `;` – who sees the dashboard |
| Alerts Enabled [AlertsEnabled] | Yes/No | Daily check on/off |
| Daily Check Time [DailyCheckTime] | Text | Informational |

Older person columns (*Alert Recipients*, *Dashboard Admins*) are unused and can be deleted.

## Housekeeping

- Battery Log passes 5,000 items after a few months of daily use. Index its **Battery ID** and **Created** columns (List settings → Indexed columns) so filtered views stay fast.
- To undo a wrong scan: Batteries → the battery's **⋯ → Version history → Restore**, then delete the matching Battery Log row.
