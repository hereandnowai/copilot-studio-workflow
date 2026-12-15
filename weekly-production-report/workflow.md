# Build: Weekly production report

Open **Workflows**, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual** ("Start a run on demand with a button click").
   - Under **Trigger inputs**, select **Add an input** three times:
     - `Week label` (text), for example "Week 51"
     - `File name` (text), for example "production-week-51.csv"
     - `Plant manager email` (text)
   - Produces: three values for the run.

2. **Note**
   - Text: "Copilot reads the production file. Its first word is ALERT or OK. ALERT needs a manager review."

3. **Connector: SharePoint, Get file content** (verify on your screen)
   - Site and library: "Production" (example name).
   - File: File name from step 1.
   - Produces: the file's content as text.

4. **Copilot**
   - Prompt (verify on your screen for the field name): "Read this production data. Give total good units, total scrapped units and the scrap rate for each line. On the first line, reply ALERT if any line's scrap rate is above 3 percent, otherwise reply OK."
   - Input: file content from step 3.
   - Produces: the summary text.

5. **If/Else**
   - Condition: the Copilot output **starts with** `ALERT` (verify on your screen; if that operator is missing, use "contains ALERT").
   - Takes: the summary from step 4.
   - Produces: a Yes path (steps 6 and 7) and a No path (step 8).

6. **Human review** (Yes path)
   - Shows the manager the summary.
   - Options: Approve or Reject (verify on your screen).
   - Produces: the manager's decision.

7. **Connector: Outlook, Send an email (V2)** (after approval) (verify on your screen)
   - To: Plant manager email from step 1.
   - Subject: "Scrap alert: {Week label}".
   - Body: the summary from step 4.

8. **Connector: OneDrive, Create file** (No path) (verify on your screen)
   - Folder: "Reports" (example name). File name: "{Week label} summary.txt".
   - Content: the summary from step 4.

9. **Publish**
   - Click **Publish** in the top bar (not a node). Then open **Activity** and read the Copilot output for each run.
