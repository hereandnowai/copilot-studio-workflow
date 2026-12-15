# Test cases: Shop-floor issue triage

The sample file has 6 rows. Two issues contain the word "stopped" (M-101 and M-207), so two rows take the Yes path.

| # | Input (Machine ID / Issue / Reported by) | Expected branch | Expected output |
|---|------------------------------------------|-----------------|-----------------|
| 1 | M-207 / Machine stopped, emergency button pressed / Noah | Yes: Human review, then Teams | The supervisor approves. The Teams channel receives "Machine M-207 stopped: Machine stopped, emergency button pressed. Reported by Noah." Activity shows the Teams step after the approval. |
| 2 | M-305 / Display shows error code E12 / Sofia | No: Planner | A task titled "Check M-305: Display shows error code E12" is created in the "Shop floor" plan. No Teams message is posted. |
| 3 | M-101 / Conveyor belt stopped after jam at station 3 / Amara | Yes: Human review, then Teams | The supervisor rejects. No Teams message is posted. Activity shows the run ended at Human review. |
