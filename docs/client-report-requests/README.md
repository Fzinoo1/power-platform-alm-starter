# Client report requests: a second process on Request Hub

> **Status: designed, not yet built in the tenant.** This folder holds the analysis and the
> build specification. The tables, flow and Power BI page are built in the dev environment by
> following [BUILD.md](BUILD.md), then exported through the same pipeline as the rest of the
> solution. This note comes out once that is done and the screenshots are in.
>
> All data is synthetic. Harbourgate Asset Management is a fictional firm and every client
> name is made up.

Request Hub already handles a generic request and approval. This extension adds a second,
more specific process on the same solution: a sales or client service colleague asks for a
bespoke client report, an approver signs it off, and the team can see turnaround times.

It is the kind of work a sales and distribution team at an asset manager does by email and
spreadsheet today.

| Document | What it covers |
|---|---|
| [process-map.md](process-map.md) | The manual process today and the automated process, side by side |
| [user-stories.md](user-stories.md) | Five user stories with acceptance criteria |
| [data-model.md](data-model.md) | Two new Dataverse tables and how they relate to the existing ones |
| [flow-spec.md](flow-spec.md) | The Power Automate flow step by step, with error handling and controls |
| [power-bi.md](power-bi.md) | The report page, its measures and what each one answers |
| [uat-checklist.md](uat-checklist.md) | Eight test scenarios to run with users before release |
| [BUILD.md](BUILD.md) | Click-by-click build guide for the dev environment |
| [schools-variant.md](schools-variant.md) | The same pattern as a staff request service for a group of schools, with a Copilot Studio agent |

Sample data for testing is in [`data/client-report-requests/`](../../data/client-report-requests).

## What changes for the team

| | Today | With the flow |
|---|---|---|
| How a request arrives | Email to whoever is around | One form, one table |
| Who approves | Whoever replies first | The named approver for that client's region |
| Where the status lives | Someone's inbox | The request record, visible to the requester |
| Chasing | Manual | Reminder after two working days |
| Turnaround time | Unknown | Measured from submitted to delivered |
