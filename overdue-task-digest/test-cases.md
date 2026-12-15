# Test cases: Overdue task digest

Report date 2026-12-15. Verified with Python: 5 tasks are overdue and not Done: Replace filter on compressor 2 (Liam, due 10 December), Update changeover checklist (Sofia, 12 December), Audit cleaning log Line 1 (Amara, 9 December), Check guard interlocks (Mateo, 11 December) and Calibrate torque tool 4 (Kenji, 8 December). Done tasks and tasks due on or after 15 December are excluded.

| # | Input | Expected branch | Expected output |
|---|-------|-----------------|-----------------|
| 1 | Report date: 2026-12-15; the full 10-row export | Loop: 5 Yes results, 5 No results | Human review lists 5 overdue tasks. The reviewer approves. Teams "Shop floor tasks" receives one digest with those 5 lines. |
| 2 | Report date: 2026-12-15; the export with every status set to Done | Loop: 0 Yes results | The digest is empty. Human review shows no lines (verify on your screen how an empty value shows). Nothing is posted if the reviewer rejects, or an empty digest is posted if the workflow has no empty check. Add a check before the post as an extra exercise. |
| 3 | Report date: 2026-12-05; the full export | Loop: 0 Yes results | Only tasks due before 5 December are overdue. The export has none, so the digest is empty and nothing is posted. |

Check: the 5-task count and the names were verified with Python before writing this table.
