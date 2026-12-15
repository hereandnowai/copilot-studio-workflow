# Build: Training completion log

Open **Workflows**, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual** ("Start a run on demand with a button click").
   - Under **Trigger inputs**, select **Add an input**: `Training email body` (paragraph text).
   - Produces: the email text for the run.

2. **Note**
   - Text: "Extract reads the email and pulls out four fields. Incomplete records go to a coordinator."

3. **Extract**
   - Input: Training email body, from step 1.
   - Fields to extract (names and setup: verify on your screen):
     - `Learner name`
     - `Course name`
     - `Completion date`
     - `Score` (percent)
   - Produces: one value per field. A field the email does not contain comes back empty.

4. **If/Else**
   - Condition: **Completion date** is not empty **and** **Score** is not empty (if "and" is not offered, nest two conditions: verify on your screen).
   - Takes: Completion date and Score, from step 3.
   - Produces: a Yes path (step 5) and a No path (steps 6 and 7).

5. **Connector: Excel Online, Add a row into a table** (Yes path) (verify on your screen)
   - File: "Training Records" (example name). Table: "TrainingLog".
   - Columns: Learner name, Course name, Completion date, Score (all from step 3).
   - Produces: confirmation of the new row.

6. **Human review** (No path)
   - Shows the coordinator the extracted fields and the original email body.
   - Options: Approve or Reject (verify on your screen).
   - Produces: the coordinator's decision.

7. **Connector: Outlook, Send an email (V2)** (No path, after approval) (verify on your screen)
   - To: `training-coordinator@example.com`
   - Subject: "Training record needs a check: {Learner name}" (from step 3).
   - Body: lists the fields that are empty.
   - Produces: a message ID.

8. **Publish**
   - Click **Publish** in the top bar (not a node). Then open **Activity** to see each run's extracted values.
