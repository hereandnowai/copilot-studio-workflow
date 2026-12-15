# Meeting follow-up

**Teaches:** an Agent node reads unstructured meeting notes and drafts action items, and a Human review step checks the draft before anything is sent.

## Purpose
After a meeting, the organizer pastes the notes. An agent lists the action items with an owner, a task and a due date. If there are action items, the organizer reviews the draft and then an email goes to the attendees.

## Who it is for
Adults who run meetings and want a practical example of an agent that drafts text and a person who approves it.

## Apps connected
- Outlook (send an email)

## Prerequisites
- Copilot Studio access and a Power Platform environment.
- Sample file: [meeting-notes.txt](./sample-data/meeting-notes.txt).
- Attendee addresses in the sample use `example.com`.

## Licence note
The Outlook connector generally needs a Microsoft 365 licence. The Agent node needs a Copilot Studio or Power Platform licence that includes agent features. Check with your administrator (verify on your screen).

## Safety
The email to attendees is sent only after the organizer approves the draft in a Human review step.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up meeting notes
