# Calendar reminder

**Teaches:** a Variable stores a date that the workflow calculates once and reuses, and an If/Else checks whether an event falls within the reminder window.

## Purpose
Each morning, the workflow reads the team's events list, stores a reminder window (today to seven days ahead) in a variable, and checks each event's date. Events in the window are posted to a Teams channel. Events with no owner are sent to the team lead by email after review.

## Who it is for
Adults who coordinate shared plant or office calendars and want to see how a stored value controls a check.

## Apps connected
- Microsoft Teams (post a message in a channel)
- Outlook (send an email)

## Prerequisites
- Copilot Studio access and a Power Platform environment.
- Sample file: [team-events.csv](./sample-data/team-events.csv). Use example names only.
- A Teams channel "Team reminders" (example name).

## Licence note
Teams and Outlook connectors generally need a Microsoft 365 licence. Copilot Studio needs a Copilot Studio or Power Platform licence. Check with your administrator (verify on your screen).

## Safety
The email to the team lead goes out only after a Human review step.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up team events
