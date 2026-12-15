# Build: Shop-floor issue triage

Open Copilot Studio, go to **Workflows**, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual**, described as "Start a run on demand with a button click".
   - Under **Trigger inputs**, select **Add an input** three times:
     - `Machine ID` (text)
     - `Issue` (text)
     - `Reported by` (text)
   - Takes: nothing from earlier steps; the operator types the values when they press Run.
   - Produces: three values for each run.
   - Later steps: pick Machine ID, Issue and Reported by from the dynamic content picker (verify on your screen).

2. **Note**
   - Text: "Routes shop-floor issues. A stopped machine goes to a supervisor before Teams."
   - Takes and produces nothing. It explains the workflow to the next person who opens it.

3. **If/Else**
   - Condition: **Issue** contains `stopped` (operator and field names: verify on your screen).
   - Takes: Issue, from step 1.
   - Produces: a Yes path and a No path.

4. **Human review** (Yes path)
   - Message to the supervisor: "Machine {Machine ID} stopped: {Issue}. Reported by {Reported by}."
   - Options: Approve or Reject (verify on your screen).
   - Takes: Machine ID, Issue and Reported by from step 1.
   - Produces: the reviewer's decision. Later steps run only after approval.

5. **Connector: Teams, Post message in a chat or channel** (Yes path, after the approval) (verify on your screen)
   - Channel: "Shop floor" (example name).
   - Message: uses Machine ID and Issue from step 1 through dynamic content.
   - Takes: the approved message text.
   - Produces: a message ID (not used later).

6. **Connector: Planner, Create a task** (No path) (verify on your screen)
   - Plan: "Shop floor" (example name).
   - Title: "Check {Machine ID}: {Issue}".
   - Details: "Reported by {Reported by}."
   - Takes: Machine ID, Issue and Reported by from step 1.
   - Produces: a task ID.

7. **Publish**
   - Click **Publish** in the top bar. This is not a node.
   - Then open the **Activity** tab and read the run. Each step shows its input and output.

Result: a stopped machine waits for a person to approve before anything is posted, and other issues become tasks.
