# Supplier delivery check

**Teaches:** Classify turns a free-text delivery note into one of a few fixed categories, and an If/Else uses that category to choose the path.

## Purpose
A delivery note arrives as text. The Classify node labels it On time, Late or Short shipment. On-time deliveries are logged in Excel. Late and short deliveries go to a buyer for review, then an email goes to the buyer.

## Who it is for
Adults who want to see how a workflow makes a decision from unstructured text.

## Apps connected
- Excel Online (add a row to a table)
- Outlook (send an email)

## Prerequisites
- Copilot Studio access and a Power Platform environment.
- An Excel workbook named "Supplier Log" with a table named "DeliveryLog" (example names), stored in OneDrive or SharePoint.
- Sample file: [supplier-deliveries.csv](./sample-data/supplier-deliveries.csv). Turn one row into a sentence such as "PO-5002 from Blue Harbor Plastics, expected 2026-12-11, received 2026-12-14, 300 of 300."

## Licence note
Excel Online and Outlook connectors generally need a Microsoft 365 licence. Copilot Studio needs a Copilot Studio or Power Platform licence. Check with your administrator (verify on your screen).

## Safety
The email to the buyer is sent only after a Human review step.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up delivery list
