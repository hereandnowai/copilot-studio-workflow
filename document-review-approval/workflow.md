# Build: Document review approval

Open **Workflows**, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual** ("Start a run on demand with a button click").
   - Under **Trigger inputs**, select **Add an input** three times:
     - `Document title` (text)
     - `Document link` (text)
     - `Owner email` (text)
   - Produces: three values for the run.

2. **Note**
   - Text: "A reviewer must decide before any Teams post or email. Requests for changes go back to the owner."

3. **Human review**
   - Message to the reviewer: "Please review {Document title}: {Document link}."
   - Options: Approve or Request changes (verify on your screen), plus a comment box (verify on your screen).
   - Takes: Document title and Document link from step 1.
   - Produces: the decision and the comment text.

4. **If/Else**
   - Condition: the decision **is** `Approve` (verify on your screen).
   - Takes: the decision, from step 3.
   - Produces: a Yes path (step 5) and a No path (step 6).

5. **Connector: Microsoft Teams, Post message in a chat or channel** (Yes path) (verify on your screen)
   - Channel: "Document approvals" (example name).
   - Message: "Approved: {Document title}. {Document link}" (from step 1).
   - Produces: a message ID.

6. **Connector: Outlook, Send an email (V2)** (No path) (verify on your screen)
   - To: Owner email from step 1.
   - Subject: "Changes requested: {Document title}".
   - Body: the reviewer's comment from step 3.
   - Produces: a message ID.

7. **Publish**
   - Click **Publish** in the top bar (not a node). Then open **Activity** and see which reviewer decision led to which step.
