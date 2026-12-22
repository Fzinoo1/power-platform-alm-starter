# Build guide: client report requests

About three hours in the dev environment. Do everything inside the **Request Hub** solution
so it is exported with the rest.

## 1. Tables (40 min)

1. make.powerapps.com → dev environment → Solutions → Request Hub → New → Table.
2. Create **Client** and **Client Report Request** with the columns in
   [data-model.md](data-model.md). Use the same display names so the schema names match.
3. On Client, add an alternate key on Client reference.
4. On Approval Decision, add the lookup to Client Report Request.
5. Add a business rule on Client Report Request: if Needed by is before today, show the
   error "Needed by cannot be in the past". Scope: Entity.

## 2. Security roles and environment variables (15 min)

1. Edit **Request Hub Requester** and **Request Hub Approver** as in data-model.md.
2. Add environment variables `cti_FallbackApproverEmail` (Text) and `cti_ReminderAfterDays`
   (Number). Leave the current value empty so each environment sets its own.

## 3. Sample data (10 min)

1. Open the Client table → Import → Import data from Excel.
2. Import `data/client-report-requests/clients.csv`.
3. Set the regional approver on a few clients by hand. Leave at least one without, for UAT
   scenario 4.

## 4. Apps (40 min)

1. **Canvas app:** add a screen "Client report request" with a form on the new table. Set
   Requested by to the signed-in user in the form's OnSuccess, as on the existing screen.
   Add the new requests to "My requests".
2. **Model-driven app:** add Client and Client Report Request to the site map, with a view
   "Awaiting decision" filtered to Status = Submitted.

## 5. Flow (60 min)

Build "Approve client report request" exactly as in [flow-spec.md](flow-spec.md). Create it
from inside the solution so it uses connection references.

Test with UAT scenarios 1 to 4 before moving on.

## 6. Power BI (40 min)

1. Power BI Desktop → Get data → Dataverse → pick the two tables.
2. Add the Date table and the measures from [power-bi.md](power-bi.md).
3. Build the page, publish to a workspace, and save the `.pbix` to `reports/` in this repo.

## 7. Export and promote (15 min)

1. Run the **Export from dev** workflow. Review the pull request: you should see two new
   entity folders, one new workflow JSON and two environment variable definitions.
2. Add the two new environment variable values to `deployment-settings/test.json` and
   `prod.json`.
3. Merge. The pipeline deploys to test. Run the UAT checklist there, then approve prod.

## 8. Screenshots for the README

Crop the browser tabs off each one.

- The canvas form with a request filled in
- The approval as the approver sees it
- A flow run with the Try scope green
- The inactive-client rejection
- The Power BI page
- The pull request diff showing the new tables as source

## 9. Then update the docs

Remove the "designed, not yet built" note from `docs/client-report-requests/README.md`, add
the screenshots, and fill in the UAT results with real dates.
