# Build: Overdue task digest

Open **Workflows**, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual** ("Start a run on demand with a button click").
   - Under **Trigger inputs**, select **Add an input** one time:
     - `Report date` (date, verify on your screen for the input type), for example 2026-12-15.
   - Produces: the date the overdue check uses.

2. **Note**
   - Text: "A Loop checks each task once. Overdue means the due date is before the report date and the status is not Done."

3. **Connector: Excel Online, List rows present in a table** (verify on your screen)
   - Workbook: "Planner Export". Table: "Tasks" (example names).
   - Produces: the list of task rows (Task, Assignee, Due Date, Status).

4. **Loop** (verify on your screen for the Loop node's labels)
   - Repeats steps 5 and 6 for each row from step 3.
   - Takes: the list of rows.
   - Produces: one row at a time for the steps inside the loop.

5. **If/Else** (inside the loop)
   - Condition: Due Date is before Report date, and Status is not `Done` (verify on your screen for the "and" operator).
   - Takes: the current row and Report date from step 1.
   - Produces: a Yes path (step 6) and a No path (the loop continues).

6. **Variable** (Yes path, inside the loop) (verify on your screen for the Variable node's labels)
   - Name: `Digest lines`, a text value.
   - Value: the task name, assignee and due date for this row, added to the list.
   - Produces: the list of overdue lines, built up over the loop.

7. **Human review** (after the loop ends)
   - Message: "Overdue tasks to post: {Digest lines}. Post to Teams?"
   - Options: Approve or Reject (verify on your screen).
   - Produces: the decision.

8. **Connector: Microsoft Teams, Post message in a chat or channel** (after approval) (verify on your screen)
   - Channel: "Shop floor tasks" (example name).
   - Message: "Overdue tasks as of {Report date}: {Digest lines}."

9. **Publish**
   - Click **Publish** in the top bar (not a node). Then open **Activity** to see each loop round.
