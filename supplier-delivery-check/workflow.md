# Build: Supplier delivery check

Open **Workflows** in Copilot Studio, create a workflow and open the **Build** tab.

1. **Start** (the trigger node)
   - Trigger type: **Manual** ("Start a run on demand with a button click").
   - Under **Trigger inputs**, select **Add an input** three times:
     - `Delivery note text` (paragraph text)
     - `Supplier name` (text)
     - `PO number` (text)
   - Produces: three values for the run.

2. **Note**
   - Text: "Classify sorts each delivery. Short shipments and late deliveries need a buyer check before any email."

3. **Classify**
   - Input: Delivery note text, from step 1.
   - Categories (verify on your screen for the exact setup):
     - `On time`: received on or before the expected date and the full quantity arrived.
     - `Late`: received after the expected date.
     - `Short shipment`: the received quantity is below the ordered quantity. This rule wins over Late.
   - Produces: one category name for the run.

4. **If/Else**
   - Condition: **Category** is `On time` (operator names: verify on your screen).
   - Takes: Category, from step 3.
   - Produces: a Yes path (steps 5) and a No path (steps 6 and 7).

5. **Connector: Excel Online, Add a row into a table** (Yes path) (verify on your screen)
   - File: "Supplier Log" (example name). Table: "DeliveryLog".
   - Columns: PO number and Supplier name from step 1, and Category from step 3.
   - Produces: confirmation of the new row.

6. **Human review** (No path)
   - Shows the buyer the supplier, PO number and category.
   - Options: Approve or Reject (verify on your screen).
   - Produces: the buyer's decision.

7. **Connector: Outlook, Send an email (V2)** (No path, after approval) (verify on your screen)
   - To: `buyer@example.com`
   - Subject: "Delivery issue: {PO number}" (dynamic content from step 1).
   - Body: "Supplier {Supplier name} delivery is {Category}." (Category from step 3.)
   - Produces: a message ID.

8. **Publish**
   - Click **Publish** in the top bar (not a node). Then open **Activity** and check which path each run took.
