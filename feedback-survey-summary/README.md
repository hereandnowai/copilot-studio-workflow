# Feedback survey summary

**Teaches:** Connector steps chain three apps together: Microsoft Forms supplies responses, a Connector step reads them, Excel Online stores a row for each one, and Teams posts a summary.

## Purpose
After a survey closes, the workflow reads one response, saves it to an Excel workbook, then either emails the area owner (a score of 2 or less) or posts a summary to a Teams channel. A person approves each email or post first.

## Who it is for
Adults who run staff or customer surveys and want to see how apps pass data along a chain.

## Apps connected
- Microsoft Forms (get response details)
- Excel Online (add a row into a table, list rows)
- Microsoft Teams (post a message in a channel)
- Outlook (send an email, for low scores)

## Prerequisites
- Copilot Studio access and a Power Platform environment.
- A Microsoft Forms survey "Site Feedback" (example name) with the columns in [form-responses.csv](./sample-data/form-responses.csv).
- An Excel Online workbook "Survey Log" with a table "Responses" (example names).
- A Teams channel "Feedback" (example name).

## Licence note
Microsoft Forms, Excel Online, Teams and Outlook connectors generally need a Microsoft 365 licence. Copilot Studio needs a Copilot Studio or Power Platform licence. Check with your administrator (verify on your screen).

## Safety
Each Teams post and each email waits for a Human review step first. Posts show only the response ID, area and score.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up survey responses
