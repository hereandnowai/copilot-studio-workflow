# Test cases: Leave request approval

Working days are Monday to Friday, with no public holidays. Verified with Python: Amara 4, Liam 10, Sofia 2, Kenji 1, Olivia 5, Noah 7. The "more than 5" branch takes Liam and Noah.

| # | Input | Expected branch | Expected output |
|---|-------|-----------------|-----------------|
| 1 | Employee: Amara; Start 2026-12-21; End 2026-12-24; Reason: Family travel | No path (4 days) | Function returns 4. The SharePoint item is created in "Leave Log". No Human review and no email. |
| 2 | Employee: Liam; Start 2026-12-28; End 2027-01-08; Reason: Planned holiday | Yes: Human review, Approve (10 days) | Function returns 10. The manager approves. Outlook sends "Leave approved: Liam" to Liam's address. The SharePoint item is created. |
| 3 | Employee: Olivia; Start 2027-01-11; End 2027-01-15; Reason: Course attendance | No path (5 days) | Function returns 5. The rule is "more than 5", so 5 is not over the limit. The SharePoint item is created. No Human review. |

Check: the day counts are computed in Python, not by hand, and the 5-day boundary case (Olivia) confirms the "greater than" operator is used rather than "greater than or equal".
