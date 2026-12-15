# Copilot Studio workflows: 10 classroom builds

## What a workflow is

A workflow is a set of steps that runs in order, one after another, without you clicking through each app yourself. Think of a kitchen line: one cook takes the order, another checks it, a third plates it, and each cook only does one job with what the previous cook handed over. In Copilot Studio, each box on the canvas is a step called a node. A node takes some input (a form value, a file, a message), does one job, and produces an output that later nodes can reuse through dynamic content. You build the line in the Build tab, run it, and read what happened in the Activity tab.

## The 10 workflows

| # | Folder | Apps connected | Concept it teaches |
|---|--------|----------------|--------------------|
| 1 | [shop-floor-issue-triage](./shop-floor-issue-triage/README.md) | Teams, Planner | Manual trigger with trigger inputs: a person types details into a run and every later step reads them. |
| 2 | [supplier-delivery-check](./supplier-delivery-check/README.md) | Excel Online, Outlook | Classify: sorting free text into fixed categories such as On time, Late or Short shipment. |
| 3 | [training-completion-log](./training-completion-log/README.md) | Excel Online, Outlook | Extract: pulling named fields such as name, date and score out of a free-text email. |
| 4 | [meeting-follow-up](./meeting-follow-up/README.md) | Outlook | Agent node: an agent reads meeting notes and drafts action items with owners. |
| 5 | [weekly-production-report](./weekly-production-report/README.md) | SharePoint, OneDrive, Outlook | Copilot node: a prompt turns a weekly production file into a short status line and summary. |
| 6 | [document-review-approval](./document-review-approval/README.md) | Teams, Outlook | Human review: a reviewer approves or requests changes before anything is sent. |
| 7 | [feedback-survey-summary](./feedback-survey-summary/README.md) | Microsoft Forms, Excel Online, Teams | Connector steps: one workflow moving data across several apps. |
| 8 | [leave-request-approval](./leave-request-approval/README.md) | SharePoint, Outlook | Function: calculating a value (working days) from dates before a decision. |
| 9 | [calendar-reminder](./calendar-reminder/README.md) | Outlook, Teams | Variable: storing a value (the event count) and reusing it in a message. |
| 10 | [overdue-task-digest](./overdue-task-digest/README.md) | Excel Online, Teams | Loop: repeating the same check for every row of a task list. |

Every workflow also uses an **If/Else** node, a **Note** node and a final **Publish** step, so the set covers the full list of canvas nodes: Agent, Classify, Extract, Copilot, Human review, Connector, Function, Variable, If/Else, Loop and Note, plus the Manual trigger and Publish and Activity.

## Conventions

- Every person in the samples has an international first name. Every address ends in `example.com`. All data is made up.
- Any workflow that sends an email or posts a message has a Human review step before the send.
- Canvas labels that are not in the Add panel list are marked **(verify on your screen)**. Microsoft's documentation may name some connector actions differently.
- Connection sign-in happens in the Microsoft sign-in window the first time you add a connection. Never type passwords or keys into a workflow.
