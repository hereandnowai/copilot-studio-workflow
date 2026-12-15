# Test cases: Training completion log

The sample file has 3 emails. Two are complete (Amara Osei, Liam Carter) and one is missing the date and score (Sofia Rossi).

| # | Input (email body) | Expected extracted values and branch | Expected output |
|---|--------------------|--------------------------------------|-----------------|
| 1 | Amara Osei completed "Safe Lifting Basics" on 2026-12-08 with a score of 92%. | Learner: Amara Osei; Course: Safe Lifting Basics; Date: 2026-12-08; Score: 92. Yes path. | One row is added to "TrainingLog". No email is sent. |
| 2 | Liam Carter finished "Forklift Refresher" on 2026-12-09. Score: 85%. | Learner: Liam Carter; Course: Forklift Refresher; Date: 2026-12-09; Score: 85. Yes path. | One row is added to "TrainingLog". No email is sent. |
| 3 | Sofia Rossi completed "Quality Checks Level 1". The completion date was not recorded and no score was returned. | Learner: Sofia Rossi; Course: Quality Checks Level 1; Date and Score empty. No path. | The coordinator approves. An email goes to training-coordinator@example.com with subject "Training record needs a check: Sofia Rossi". No row is added. |
