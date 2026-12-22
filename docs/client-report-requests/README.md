# Client report requests: a second process on Request Hub

> **Status: built, tested in dev and deployed to test and prod on 22 December 2026.** The two
> tables, the approval flow, the business rule, the canvas screen, the security role changes
> and the menu entries were exported to source and promoted as a managed solution through the
> pipeline. Both approval flows are switched on in test and prod. The Power BI page is built
> in the Power BI service over the dev data.
>
> A smoke test in prod on 22 December 2026 ran one request end to end: submitted, approved by
> the regional approver, status updated and the decision logged. Not done yet: the reminder
> branch, and an end-to-end run in test.
>
> After the first import into a new environment, the two connection references need a
> connection before the flows will turn on. That was done by hand in test and prod.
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

## Evidence from the dev build

Three test requests were submitted on 22 December 2026. All three flow runs succeeded: one
approved, one rejected by the fallback approver, and one rejected automatically because the
client was inactive.

![Flow run history showing three successful runs](screenshots/flow-run-history.png)

The new screen in the Request Hub canvas app. Submitting it creates the request and starts
the approval:

![New report request screen in the canvas app](screenshots/canvas-new-report-request.png)

A request after the regional approver approved it, with Status set by the flow:

![Request approved by the regional approver](screenshots/request-approved.png)

The inactive-client request, rejected by the flow with the reason written to Notes and no
approval sent:

![Request rejected automatically for an inactive client](screenshots/inactive-client-rejected.png)

The Power BI page over the 60 sample requests. How each figure is worked out, and the check
against the sample file, is in [power-bi.md](power-bi.md):

![Power BI page for client report requests](screenshots/power-bi-page.png)

The same flow in the prod environment after deployment, with one smoke-test request approved.
The owner is the pipeline's service principal, which shows the flow arrived through the
pipeline and was not built by hand:

![Successful flow run in the prod environment](screenshots/prod-flow-run.png)

Results for each scenario are in [uat-checklist.md](uat-checklist.md).

## What changes for the team

| | Today | With the flow |
|---|---|---|
| How a request arrives | Email to whoever is around | One form, one table |
| Who approves | Whoever replies first | The named approver for that client's region |
| Where the status lives | Someone's inbox | The request record, visible to the requester |
| Chasing | Manual | Reminder after two working days |
| Turnaround time | Unknown | Measured from submitted to delivered |
