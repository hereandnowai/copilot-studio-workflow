# Build: Feedback survey summary

Open **Workflows**, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual** ("Start a run on demand with a button click").
   - Under **Trigger inputs**, select **Add an input** two times:
     - `Form response ID` (text), for example "R-004"
     - `Area owner email` (text)
   - Produces: two values for the run.

2. **Connector: Microsoft Forms, Get response details** (verify on your screen)
   - Form: "Site Feedback" (example name). Response ID: Form response ID from step 1.
   - Produces: Respondent, Area, Score and Comment.

3. **Connector: Excel Online, Add a row into a table** (verify on your screen)
   - Workbook: "Survey Log". Table: "Responses".
   - Columns take the values from step 2 (Respondent, Area, Score, Comment).
   - Produces: a confirmation that the row was added.

4. **If/Else**
   - Condition: **Score** from step 2 is less than or equal to `2` (verify on your screen for the operator wording).
   - Takes: Score, from step 2.
   - Produces: a Yes path (steps 5 and 6) and a No path (steps 7 and 8).

5. **Human review** (Yes path)
   - Message: "Low score {Score} from {Respondent} in {Area}. Send to the area owner?"
   - Options: Approve or Reject (verify on your screen).
   - Produces: the decision.

6. **Connector: Outlook, Send an email (V2)** (after approval) (verify on your screen)
   - To: Area owner email from step 1.
   - Subject: "Low feedback score in {Area}".
   - Body: the Comment from step 2.

7. **Human review** (No path)
   - Message: "Post the summary for {Form response ID} to the Feedback channel?"
   - Options: Approve or Reject (verify on your screen).
   - Produces: the decision.

8. **Connector: Microsoft Teams, Post message in a chat or channel** (after approval) (verify on your screen)
   - Channel: "Feedback" (example name).
   - Message: "Response {Form response ID} logged for {Area}. Score {Score}."

9. **Publish**
   - Click **Publish** in the top bar (not a node). Then open **Activity** to see each connector's output.
