# Test cases: Feedback survey summary

The sample file has 8 responses, average score 3.25. Low scores (2 or less): R-002 (Liam, 2), R-004 (Kenji, 1) and R-007 (Mateo, 2).

| # | Input | Expected branch | Expected output |
|---|-------|-----------------|-----------------|
| 1 | Form response ID: R-001; Area owner email: sofia@example.com | No path, then Human review, Approve | Forms returns Amara, Training, 5, "Clear and practical". Excel adds one row to "Responses". After approval, Teams posts "Response R-001 logged for Training. Score 5." No email. |
| 2 | Form response ID: R-004; Area owner email: canteen.owner@example.com | Yes: Human review, Approve | Forms returns Kenji, Canteen, 1, "Food was cold at lunch". Excel adds the row. The reviewer approves. An email goes to canteen.owner@example.com with subject "Low feedback score in Canteen". No Teams post on this path. |
| 3 | Form response ID: R-006; Area owner email: shift.owner@example.com | No path, then Human review, Reject | Forms returns Noah, Shift planning, 5, "Very helpful update". Excel adds the row. The reviewer rejects, so Teams posts nothing. No email. |

Check: the sample average is 26 ÷ 8 = 3.25 (verified with Python).
