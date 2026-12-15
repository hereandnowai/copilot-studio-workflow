# Test cases: Meeting follow-up

The sample notes list 3 action items: Liam (check the tool cart layout by 18 December 2026), Sofia (update the checklist, no due date) and one item with no owner (the die storage shelf, raised by Amara).

| # | Input (meeting notes) | Expected branch | Expected output |
|---|-----------------------|-----------------|-----------------|
| 1 | The sample file as it is. | Yes: Human review, then Outlook | The agent drafts 3 action items. The organizer approves. An email goes to the three attendees with subject "Follow-up: Line 2 changeover review". Activity shows the draft text. |
| 2 | "Good discussion. Everyone agreed the current process works. No actions." | No path | The agent replies None. The If/Else takes the No path. No review and no email. Activity shows the run ended after If/Else. |
| 3 | The sample file as it is. | Yes: Human review, Reject | The organizer rejects the draft. No email is sent. Activity shows the run ended at Human review. |
