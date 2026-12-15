# Build: Calendar reminder

Open **Workflows**, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual** ("Start a run on demand with a button click").
   - Under **Trigger inputs**, select **Add an input** two times:
     - `Today` (date, verify on your screen for the input type)
     - `Team lead email` (text)
   - Produces: two values for the run.

2. **Variable** (verify on your screen for the Variable node's labels)
   - Name: `Window end`.
   - Value: Today plus 7 days (use the date expression for your screen, verify on your screen).
   - Produces: a date that later steps read.

3. **Connector: Outlook, Get events (V4)** (verify on your screen)
   - Calendar: the team's shared calendar (example name "Team Calendar").
   - Date range: from Today to Window end.
   - Produces: the event list (Title, Start, Owner).

   > Note: the sample file is a CSV. For a classroom run, paste the rows from [team-events.csv](./sample-data/team-events.csv) into a test calendar, or use the same columns in a Planner list (verify on your screen for the exact connector).

4. **If/Else**
   - Condition: the event's **Owner** is empty (verify on your screen for the empty-check operator).
   - Takes: the event fields from step 3.
   - Produces: a Yes path (steps 5 and 6) and a No path (steps 7 and 8).

5. **Human review** (Yes path)
   - Message: "{Title} on {Start} has no owner. Send to the team lead?"
   - Options: Approve or Reject (verify on your screen).
   - Produces: the decision.

6. **Connector: Outlook, Send an email (V2)** (after approval) (verify on your screen)
   - To: Team lead email from step 1.
   - Subject: "Event with no owner: {Title}".

7. **Human review** (No path)
   - Message: "Post these reminders to Team reminders?"
   - Options: Approve or Reject (verify on your screen).
   - Produces: the decision.

8. **Connector: Microsoft Teams, Post message in a chat or channel** (after approval) (verify on your screen)
   - Channel: "Team reminders" (example name).
   - Message: "Reminder: {Title} on {Start}, owner {Owner}."

9. **Publish**
   - Click **Publish** in the top bar (not a node). Then open **Activity** to see which events were in the window.
