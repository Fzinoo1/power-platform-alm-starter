# Power Platform ALM starter: Request Hub

A request-and-approval app built on Dataverse (Canvas app for requesters, Model-driven app
for approvers, Power Automate approval flow, role-based security) with **proper ALM**: the
solution lives in this repo as unpacked source, GitHub Actions build a managed solution,
run the solution checker and promote it dev → test → prod with per-environment settings and
a human approval gate before production.

![Deploy](https://github.com/fzinoo1/power-platform-alm-starter/actions/workflows/deploy.yml/badge.svg)

```
maker portal (dev) ──export-from-dev.yml──▶ PR with solutions/RequestHub/src diff
                                                   │ merge
                                   deploy.yml: pack managed ▶ solution checker ▶ import TEST
                                                   │ required reviewer on "prod"
                                                                       ▶ import PROD
```

## Status

Built and run end to end in December 2026 on a free Power Apps Developer Plan tenant with
three environments (dev, test, prod). The app was built in dev, exported to source through
a pull request, and promoted as a managed solution to test and then prod by the pipeline,
with a recorded approval before prod. Nothing was imported into test or prod by hand.

The approval flow arrives in test and prod switched off, because those environments have no
connections yet. Binding them is a per-environment admin step: create the connections, put
their ids in `deployment-settings/*.json`, redeploy.

### The pipeline

Export, review, build, test, approve, prod. The prod job waits for a named reviewer; the
approval and its comment are kept with the run.

![Build and deploy run: build, deploy-test and deploy-prod green, with the prod approval and comment](docs/pipeline-run.png)

The export opens a pull request with the solution as reviewable source: tables, forms,
views, roles, the flow definition and the app modules, as plain files.

![Pull request from the export workflow showing the solution as source](docs/pr-solution-source.png)

After the run, Request Hub sits in the test environment as a **managed** solution from the
CTI Consulting publisher.

![Request Hub listed as a managed solution in the test environment](docs/managed-in-test.png)

### The app

Requesters use a Canvas app. Each request is created already Submitted and linked to the
signed-in user.

![Canvas app: My requests](docs/canvas-my-requests.png)

A business rule on the Request table blocks anything over £1,000 without a justification.
It runs in Dataverse, so it applies to every app and integration, not only this form.

![Business rule rejecting a £1,500 request with no justification](docs/business-rule.png)

Approvers work in a Model-driven app over the same tables.

![Model-driven app: active requests for approvers](docs/model-driven-approver.png)

### The approval flow

A Dataverse trigger fires when a request is Submitted, sends a Power Automate approval with
the amount and justification, then writes the outcome back to the request and adds a row to
Approval Decisions so there is a history.

![Flow run: trigger, approval, approve branch updating the request and logging the decision](docs/flow-run.png)

![Approval history: two approved, one rejected](docs/approvals-history.png)

## What is in here

| Path | What it does |
|---|---|
| `GUIDE.md` | Zero to running pipeline in a weekend, including getting a free developer tenant, the data model, the two apps, the flow, PAC CLI, service principal setup, and the screenshots worth taking. |
| `.github/workflows/export-from-dev.yml` | Manual: export the solution from dev in both managed and unmanaged form, unpack to source, open a PR. |
| `.github/workflows/deploy.yml` | On merge to main: pack managed from source, solution checker (fails the build on errors), import to test, then import to prod behind a GitHub environment approval. |
| `deployment-settings/test.json`, `prod.json` | Per-environment settings applied at import. The approval threshold is 1000 in test and 5000 in prod with no app change. Connection references are added here once connections exist in each environment. |
| `solutions/RequestHub/src/` | The solution as source: tables, forms, views, roles, business rule, flow, environment variables, apps. |
| `docs/` | Screenshots from the live run. |

## Design decisions

- **Source is the system of record, environments are disposable.** Nothing is edited in
  test or prod; they only ever receive managed imports. If prod is lost, the pipeline
  rebuilds it from main.
- **Managed in test and prod, unmanaged only in dev.** Managed solutions can be upgraded and
  cleanly removed; unmanaged ones leave components behind.
- **Solution checker in the build.** Static analysis of formulas, flows and customisations
  before anything is imported anywhere.
- **Deployment settings per environment.** Thresholds and connections differ between test
  and prod; the solution does not.
- **Service principal, not a user.** The pipeline signs in as an application user with its
  own security role in each environment, so it does not depend on anyone's password or MFA.
- **Human approval before prod.** A GitHub environment with a required reviewer; the run
  pauses until someone clicks approve, and that click is logged.
- **Both solution forms in source.** A managed package can only be packed from source that
  was unpacked from both the managed and unmanaged exports, so the export takes both.
- **Known limitation: the Canvas app is stored packed.** It sits in source as an `.msapp`
  file, so a formula change shows as a changed file rather than a line-by-line diff. Every
  other component diffs as text.

## Related

Same ALM shape as the Azure side in
[azure-ai-foundry-starter](https://github.com/fzinoo1/azure-ai-foundry-starter): source in
Git, what-if or checker on PR, approval gate on main.
