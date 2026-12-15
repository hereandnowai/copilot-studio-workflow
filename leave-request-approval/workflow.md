# Build: Leave request approval

Open **Workflows**, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual** ("Start a run on demand with a button click").
   - Under **Trigger inputs**, select **Add an input** four times:
     - `Employee` (text)
     - `Start date` (date, verify on your screen for the input type)
     - `End date` (date)
     - `Reason` (text)
   - Produces: four values for the run.

2. **Note**
   - Text: "A Function counts working days. Requests over 5 working days need manager approval."

3. **Function** (verify on your screen for the Function step's name and syntax)
   - Purpose: count the Monday-to-Friday days from Start date to End date, both included.
   - Takes: Start date and End date from step 1.
   - Produces: a whole number, Working days.
   - Note: the sample results do not include public holidays.

4. **If/Else**
   - Condition: Working days is greater than `5` (verify on your screen for the operator wording).
   - Takes: Working days, from step 3.
   - Produces: a Yes path (steps 5 and 6) and a No path (step 7).

5. **Human review** (Yes path)
   - Message: "{Employee} asks for {Working days} working days, {Reason}. Approve?"
   - Options: Approve or Reject (verify on your screen).
   - Produces: the manager's decision.

6. **Connector: Outlook, Send an email (V2)** (after approval) (verify on your screen)
   - To: Employee address (for example, employee.name@example.com).
   - Subject: "Leave approved: {Employee}".

7. **Connector: SharePoint, Create item** (verify on your screen)
   - List: "Leave Log" (example name).
   - Columns: Employee, Start date, End date, Working days (from step 3), Reason.
   - Produces: the new item ID.

8. **Publish**
   - Click **Publish** in the top bar (not a node). Then open **Activity** to check each Function result.

> Note: the Human review step covers the long-leave path only. Short requests go straight to SharePoint and show the record without any email. The request is logged without an approval step, so the list is the record.
