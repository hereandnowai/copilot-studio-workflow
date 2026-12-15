# Build: Meeting follow-up

Open **Workflows**, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual** ("Start a run on demand with a button click").
   - Under **Trigger inputs**, select **Add an input** three times:
     - `Meeting title` (text)
     - `Meeting notes` (paragraph text)
     - `Organizer email` (text)
   - Produces: three values for the run.

2. **Note**
   - Text: "An agent drafts action items. The organizer approves them before any email is sent."

3. **Agent**
   - Instructions (verify on your screen for the agent setup): "Read the meeting notes. List each action item as Owner | Task | Due date. If there are no action items, reply with None."
   - Input: Meeting notes, from step 1.
   - Produces: a text list of action items, or None.

4. **If/Else**
   - Condition: **Action items** is not equal to `None` (operator names: verify on your screen).
   - Takes: Action items, from step 3.
   - Produces: a Yes path (steps 5 and 6). The No path ends the run.

5. **Human review** (Yes path)
   - Shows the organizer the meeting title and the draft action items.
   - Options: Approve or Reject (verify on your screen).
   - Produces: the organizer's decision.

6. **Connector: Outlook, Send an email (V2)** (after approval) (verify on your screen)
   - To: `amara@example.com; liam@example.com; sofia@example.com` (the sample attendees).
   - Subject: "Follow-up: {Meeting title}" (from step 1).
   - Body: the approved action items from step 3.
   - Produces: a message ID.

7. **Publish**
   - Click **Publish** in the top bar (not a node). Then open **Activity** and compare each run's draft with the notes.
