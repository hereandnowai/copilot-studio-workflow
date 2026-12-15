# Test cases: Weekly production report

Sample totals (all 8 rows): good units 9,194, scrapped units 235, overall scrap rate 2.49%. Line 1 scrap rate 1.54% (4,864 units, 75 scrapped). Line 2 scrap rate 3.50% (4,330 units, 160 scrapped). The overall rate is below 3%, but Line 2 is above it, so the flag must be ALERT.

| # | Input | Expected branch | Expected output |
|---|-------|-----------------|-----------------|
| 1 | Week 51, production-week-51.csv (all 8 rows) | Yes: Human review, then Outlook | The Copilot reply starts with ALERT and names Line 2 at 3.50%. The manager approves. An email goes to the manager with subject "Scrap alert: Week 51". Overall 2.49% must not be used as the flag. |
| 2 | Week 51, a copy of the file with only the Line 1 rows | No: OneDrive | The Copilot reply starts with OK and gives Line 1 at 1.54%. A file "Week 51 summary.txt" is created in "Reports". No email is sent. |
| 3 | Week 51, a file name that does not exist in the library | Stops at the SharePoint step | The SharePoint step fails. Activity shows the error at that step, and no Copilot, review or email step runs. |
