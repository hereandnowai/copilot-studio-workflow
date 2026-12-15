# Overdue task digest

**Teaches:** a Loop goes through every task in a list, one at a time, and an If/Else decides whether each task is overdue and not done.

## Purpose
Each morning, the workflow reads a Planner export held in an Excel Online table. A Loop checks each task. Overdue tasks that are not Done are collected and posted to a Teams channel as a digest. The digest is for review, so a Human review step comes before the post.

## Who it is for
Adults who track team tasks in a shared plan and want to see how a loop works over a list.

## Apps connected
- Excel Online (list rows present in a table)
- Microsoft Teams (post a message in a channel)

## Prerequisites
- Copilot Studio access and a Power Platform environment.
- An Excel Online workbook "Planner Export" with a table "Tasks" (example names), using the columns in [planner-tasks-export.csv](./sample-data/planner-tasks-export.csv).
- A Teams channel "Shop floor tasks" (example name).

## Licence note
Excel Online and Teams connectors generally need a Microsoft 365 licence. Copilot Studio needs a Copilot Studio or Power Platform licence. The Loop node is part of the workflow canvas (verify on your screen for any licence requirement). Check with your administrator.

## Safety
The Teams digest is posted only after a Human review step.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up Planner export
