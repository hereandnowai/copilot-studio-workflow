# Document review approval

**Teaches:** a Human review step pauses the run so a named reviewer chooses Approve or Request changes, and only then does the workflow post or send the result.

## Purpose
A document owner submits a title, a link and an email address. A reviewer decides. An approval is posted to a Teams channel. A request for changes is emailed to the owner with the reviewer's comment.

## Who it is for
Adults who review shared documents such as checklists, work instructions and audit summaries.

## Apps connected
- Microsoft Teams (post a message in a channel)
- Outlook (send an email)

## Prerequisites
- Copilot Studio access and a Power Platform environment.
- A Teams channel "Document approvals" (example name).
- Sample file: [review-requests.csv](./sample-data/review-requests.csv). Links use `example.com`.

## Licence note
Teams and Outlook connectors generally need a Microsoft 365 licence. Copilot Studio needs a Copilot Studio or Power Platform licence. Check with your administrator (verify on your screen).

## Safety
Both the Teams post and the email are sent only after the reviewer's Human review step.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up review requests
