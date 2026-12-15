# Training completion log

**Teaches:** Extract pulls named fields (learner, course, date, score) out of a free-text email, and an If/Else sends incomplete records to a person.

## Purpose
A training system sends an email when a course is finished. The workflow extracts the details and writes complete records to an Excel log. If the date or score is missing, a coordinator reviews the record before an email goes out.

## Who it is for
Adults who need to turn emails into records and want a simple example of checking data quality.

## Apps connected
- Excel Online (add a row to a table)
- Outlook (send an email)

## Prerequisites
- Copilot Studio access and a Power Platform environment.
- An Excel workbook "Training Records" with a table "TrainingLog" (example names).
- Sample file: [training-emails.txt](./sample-data/training-emails.txt), three email bodies.

## Licence note
Excel Online and Outlook connectors generally need a Microsoft 365 licence. Copilot Studio needs a Copilot Studio or Power Platform licence. Check with your administrator (verify on your screen).

## Safety
The email to the training coordinator is sent only after a Human review step.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up training emails
