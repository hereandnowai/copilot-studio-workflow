# Leave request approval

**Teaches:** a Function step calculates a value (working days between two dates) that an If/Else then uses to choose a path.

## Purpose
An employee submits a leave request with a start date and an end date. A Function counts the working days (Monday to Friday). Requests longer than 5 working days need a manager's approval through Human review. Shorter ones are logged to SharePoint with no email.

## Who it is for
Adults who handle time-off requests and want to see how a calculation can drive an approval rule.

## Apps connected
- SharePoint (create item)
- Outlook (send an email)

## Prerequisites
- Copilot Studio access and a Power Platform environment.
- A SharePoint list "Leave Log" (example name) with columns Employee, Start, End, Working days, Reason.
- Sample file: [leave-requests.csv](./sample-data/leave-requests.csv). Addresses use `example.com`.

## Licence note
SharePoint and Outlook connectors generally need a Microsoft 365 licence. Copilot Studio needs a Copilot Studio or Power Platform licence. The Function step is part of the workflow canvas (verify on your screen for any licence requirement). Check with your administrator.

## Safety
The confirmation email goes out only after the manager approves in a Human review step.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up leave requests
