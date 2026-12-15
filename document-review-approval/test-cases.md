# Test cases: Document review approval

The sample file has 4 review requests (Night Shift Handover Checklist, Torque Settings for Press 4, Visitor Safety Briefing v3, Supplier Audit Summary Q4).

| # | Input | Expected branch | Expected output |
|---|-------|-----------------|-----------------|
| 1 | Document title: Night Shift Handover Checklist; Document link: https://example.com/docs/handover-checklist; Owner email: olivia@example.com | Approve: Yes | The reviewer chooses Approve. The Teams channel "Document approvals" receives "Approved: Night Shift Handover Checklist." with the link. No email is sent. |
| 2 | Document title: Torque Settings for Press 4; Document link: https://example.com/docs/press-4-torque; Owner email: noah@example.com | Request changes: No | The reviewer chooses Request changes and comments "Add the tool number." An email goes to noah@example.com with subject "Changes requested: Torque Settings for Press 4" and that comment. Nothing is posted to Teams. |
| 3 | Document title: Supplier Audit Summary Q4; Document link: https://example.com/docs/audit-q4; Owner email: kenji@example.com | Human review left without a decision | Nothing is posted or sent. Activity shows the run waiting at Human review or ending there, depending on how your Human review step is set up (verify on your screen). |
