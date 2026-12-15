# Shop-floor issue triage

**Teaches:** a Manual trigger with trigger inputs lets a person type the details into a run, and every later step reads those values.

## Purpose
An operator reports a machine problem. The workflow asks for the machine ID, the issue and the reporter's name. A stopped machine goes to a supervisor for approval and then to a Teams channel. Any other issue becomes a Planner task.

## Who it is for
Adults new to Copilot Studio who want a simple, safe first workflow with a branch.

## Apps connected
- Microsoft Teams (post a message in a channel)
- Microsoft Planner (create a task)

## Prerequisites
- Access to Copilot Studio and a Power Platform environment where you can create a workflow.
- A Teams channel for shop-floor messages and a Planner plan named "Shop floor" (example names).
- Sample file: [shop-floor-issues.csv](./sample-data/shop-floor-issues.csv).

## Licence note
Teams and Planner connectors generally need a Microsoft 365 licence. Copilot Studio needs a Copilot Studio or Power Platform licence in your tenant. Check with your administrator (verify on your screen).

## Safety
The Teams message is posted only after a Human review step.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up issue list
