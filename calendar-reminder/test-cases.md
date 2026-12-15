# Test cases: Calendar reminder

Reminder window: the run date through 7 days later. Verified with Python: on 2026-12-17, 5 of the 5 sample events fall in the window (17, 18, 18, 21 and 22 December 2026). The sample events all have an owner, so the sample run takes the No path for every event.

| # | Input | Expected branch | Expected output |
|---|-------|-----------------|-----------------|
| 1 | Today: 2026-12-17; the sample events | No path for all 5 events | After the reviewer approves, Teams "Team reminders" receives 5 messages, one per event, for example "Reminder: Maintenance window Line 1 on 2026-12-17, owner Liam." No email. |
| 2 | Today: 2026-12-17; the sample events with Owner for "Safety walk Line 2" cleared | Yes: Human review, Approve (for that event) | The reviewer approves. Outlook sends "Event with no owner: Safety walk Line 2" to the team lead. The other 4 events are posted to Teams. |
| 3 | Today: 2026-12-25; the sample events | No events in window | Nothing is posted and no email is sent. Activity shows the event list is empty or all events are outside the window (verify on your screen for how the empty list is shown). |
