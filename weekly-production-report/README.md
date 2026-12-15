# Weekly production report

**Teaches:** a Copilot node turns a data file into a short written status, and an If/Else uses a one-word flag from that text to choose a path.

## Purpose
Each week a production file is saved in SharePoint. The workflow reads it, asks Copilot for totals and a scrap rate for each line, and starts its reply with ALERT or OK. An ALERT goes to the plant manager after review. An OK summary is saved to OneDrive.

## Who it is for
Adults who produce regular reports and want to see how a prompt and a flag can drive a decision.

## Apps connected
- SharePoint (get file content)
- Copilot node (in-workflow prompt)
- OneDrive (create file)
- Outlook (send an email)

## Prerequisites
- Copilot Studio access and a Power Platform environment.
- A SharePoint document library "Production" with the file [production-week-51.csv](./sample-data/production-week-51.csv) (example names).
- A OneDrive folder "Reports" (example name).

## Licence note
SharePoint, OneDrive and Outlook connectors generally need a Microsoft 365 licence. The Copilot node needs a Copilot Studio or Power Platform licence. Check with your administrator (verify on your screen).

## Safety
The alert email goes out only after a Human review step.

## Files
- [workflow.md](./workflow.md): the build, step by step
- [test-cases.md](./test-cases.md): three test runs with expected results
- [sample-data/](./sample-data/): made-up production week
