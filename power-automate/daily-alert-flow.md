# Daily Teams alert flow (Power Automate)

**Status: to be built.** Until this flow exists, no alerts are sent.

Every morning at 08:00 (Sri Lanka time) it finds batteries that are amber, red, quarantined or at end of life and sends **one direct Teams message** to each address in *Recipient Emails*. Nothing is posted to channels. If everything is green, or alerts are switched off on the dashboard, nothing is sent. Uses only standard connectors (SharePoint, Teams), so it is covered by Microsoft 365.

## Build steps

1. **make.powerautomate.com → + Create → Scheduled cloud flow.** Name: `Battery daily check`. Repeat every 1 day → **Create**.
2. **Recurrence** → advanced parameters: Time zone *(UTC+05:30) Sri Jayawardenepura*, At these hours `8`, At these minutes `0`.
3. **SharePoint → Get item**, rename *Get settings*. Site: Engineering Hub. List: Battery Alert Settings. Id: `1`.
4. **SharePoint → Get items**, rename *Get batteries*. Site: Engineering Hub. List: Batteries. Filter Query:

   ```
   (WarnDate le '@{utcNow()}' or BatteryState eq 'Quarantine' or AlertStatus eq 'End of life') and BatteryState ne 'Retired'
   ```

5. **Data Operation → Select**, rename *Build lines*. From: `body('Get_batteries')?['value']`. Map (text mode):

   ```
   concat('<b>', item()?['Title'], '</b> - ', if(equals(item()?['BatteryState']?['Value'], 'Quarantine'), 'QUARANTINE', if(equals(item()?['AlertStatus']?['Value'], 'End of life'), 'END OF LIFE', if(less(ticks(coalesce(item()?['DueDate'], '9999-12-31T00:00:00Z')), ticks(utcNow())), 'OVERDUE', 'DUE SOON'))), ': ', coalesce(item()?['NextAction'], ''), ' (due ', formatDateTime(convertFromUtc(coalesce(item()?['DueDate'], utcNow()), 'Sri Lanka Standard Time'), 'dd MMM HH:mm'), ')')
   ```

6. **Control → Condition**:
   - `length(body('Get_batteries')?['value'])` is greater than `0`
   - **And** `outputs('Get_settings')?['body/AlertsEnabled']` is equal to `true`
7. In **True**: **Apply to each** over `split(outputs('Get_settings')?['body/RecipientEmails'], ';')`, containing **Microsoft Teams → Post message in a chat or channel**:
   - Post as: Flow bot
   - Post in: Chat with Flow bot
   - Recipient: `trim(item())`
   - Message:

     ```
     concat('<p><b>Battery check: ', string(length(body('Get_batteries')?['value'])), ' battery(ies) need attention</b></p><p>', join(body('Build_lines'), '<br>'), '</p><p><a href="https://xavieraico.sharepoint.com/sites/EngineeringHub/Lists/Batteries/AllItems.aspx">Open the Batteries list</a></p>')
     ```

8. Leave **False** empty. **Save**.

## Testing

All batteries green → a test run correctly sends nothing. To test: set a test battery's *Warn From* to yesterday in SharePoint, run **Test → Manually**, check Teams, then put the date back.
