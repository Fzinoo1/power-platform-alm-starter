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

The two workflows, the deployment settings and the full build guide are here. The solution
source under `solutions/RequestHub/src` is populated by the first run of **Export solution
from dev** once the app has been built in a developer environment (see `GUIDE.md`, Parts A–C).

## What is in here

| Path | What it does |
|---|---|
| `GUIDE.md` | Zero to running pipeline in a weekend, including getting a free developer tenant, the data model, the two apps, the flow, PAC CLI, service principal setup, and the screenshots worth taking. |
| `.github/workflows/export-from-dev.yml` | Manual: export unmanaged from dev, unpack (Canvas apps to YAML), open a PR. |
| `.github/workflows/deploy.yml` | On merge to main: pack managed from source, solution checker (fails the build on errors), import to test, then import to prod behind a GitHub environment approval. |
| `deployment-settings/test.json`, `prod.json` | Environment variables and connection references per environment. Approval threshold is 1000 in test and 5000 in prod, set at deploy time, no app change. |
| `solutions/RequestHub/src/` | The solution as source: tables, roles, apps, flows, environment variables. |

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
- **Canvas apps unpacked to YAML.** `.msapp` is a binary; unpacked, a change to a formula
  shows up as a one-line diff in the PR.

## Related

Same ALM shape as the Azure side in
[azure-ai-foundry-starter](https://github.com/fzinoo1/azure-ai-foundry-starter): source in
Git, what-if or checker on PR, approval gate on main.
