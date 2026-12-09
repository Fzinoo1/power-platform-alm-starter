# Step-by-step: Request Hub on Power Platform, with a real ALM pipeline

What you end up with: a Canvas app and a Model-driven app over a Dataverse data model you
designed, an approval flow, role-based security, the whole thing exported as source into
this repo, and GitHub Actions that build a managed solution and promote it dev → test →
prod with an approval gate. Every line of that is something you can demo and defend.

Time: a weekend. Cost: £0 (Power Apps Developer Plan).

---

## Part A: accounts (30 min)

The Developer Plan needs a **work or school account**, not a personal Outlook/Gmail one.
If you don't have one, make a tenant of your own:

1. Sign in to portal.azure.com with the account from the Foundry build. Search
   **Microsoft Entra ID** → Overview → note the primary domain, e.g. `fredilesanmi.onmicrosoft.com`.
2. Users → New user → Create user: name `fred`, so the login is `fred@<yourtenant>.onmicrosoft.com`.
   Tick "auto-generate password", copy it. Under Assignments, give yourself the **Global
   Administrator** role (it's your tenant).
3. Open a private browser window, sign in as that user, change the password.
4. Go to **powerapps.microsoft.com/developerplan** → Get started → sign up with the new
   user. This creates a **developer environment** with Dataverse. Takes a few minutes.
5. Create two more developer environments named `Fred - Test` and `Fred - Prod` (the plan
   allows three). The admin centre's "New environment" panel may refuse developer
   environments; the CLI works regardless:
   ```bash
   pac auth create --tenant <tenant-id>
   pac admin create --name "Fred - Test" --type Developer --macro-region europe-uk --currency GBP --language 1033
   pac admin create --name "Fred - Prod" --type Developer --macro-region europe-uk --currency GBP --language 1033
   pac admin list
   ```
   Note each environment's URL (looks like `https://org1234abcd.crm11.dynamics.com`).

You now have dev, test and prod. **Screenshot the environments list.**

## Part B: build Request Hub in the dev environment (3–4 hours)

Open make.powerapps.com, pick the dev environment (top right).

### B1. Publisher and solution
Solutions → New solution → Display name `Request Hub`, Name `RequestHub`, Publisher → New:
display `CTI Consulting`, name `cti`, prefix `cti`. Everything you build lives inside this
solution; nothing goes in the default solution.

### B2. Dataverse tables
Inside the solution, New → Table:

**Request** (`cti_request`)
| Column | Type | Notes |
|---|---|---|
| Title | Text (primary) | |
| Description | Multiline text | |
| Category | Choice | Equipment / Software / Travel / Training / Other |
| Amount | Currency | |
| Justification | Multiline text | required when Amount > threshold (business rule below) |
| Status | Choice | Draft / Submitted / Approved / Rejected (default Draft) |
| Requested by | Lookup → User | set automatically by the app |
| Decided by | Lookup → User | set by the flow |
| Decision comment | Multiline text | set by the flow |

**Approval Decision** (`cti_approvaldecision`) — one row per decision, so you have history
| Column | Type |
|---|---|
| Name (primary) | Text |
| Request | Lookup → Request |
| Outcome | Choice: Approved / Rejected |
| Comment | Multiline text |

Then **Request → Business rules → New**: *If Amount > 1000 then Justification is required
and show error "Requests over £1,000 need a justification"*. Activate it. (Later, the
environment variable makes the threshold configurable per environment; the business rule is
the belt-and-braces user-facing check.)

### B3. Environment variables
Inside the solution, New → More → Environment variable:
`cti_ApprovalThreshold` (Decimal, default 1000) and `cti_NotificationsEnabled` (Yes/No).
These are what `deployment-settings/*.json` sets per environment.

### B4. Security roles
Solution → New → Security → Security role:
- **Request Hub Requester**: Request table — Create, Read, Write at **User** level (own
  records only). Approval Decision — Read at User level.
- **Request Hub Approver**: Request — Read, Write at **Organisation** level. Approval
  Decision — Create, Read at Organisation level.
Assign yourself both in Settings → Users.

### B5. Canvas app (requester's view)
Solution → New → App → Canvas app, phone layout, name `Request Hub`. Three screens:
1. **My Requests**: gallery over `Filter(Requests, 'Requested by'.User = User().Email)`,
   sorted newest first, a status pill coloured by Status, and a "+ New" button.
2. **New Request**: an Edit form over Requests with Title, Description, Category, Amount,
   Justification. On submit: `Patch(Requests, Defaults(Requests), {Title: ..., Status:
   'Status (Requests)'.Submitted, 'Requested by': LookUp(Users, 'Primary Email' = User().Email)})`.
   Show the Justification card only when `Value(txtAmount.Text) > 1000`.
3. **Detail**: a display form plus the related Approval Decisions in a small gallery.
Save and **publish**.

### B6. Model-driven app (approver's view)
Solution → New → App → Model-driven app, name `Request Hub Approvals`. Add the Request
table with a view "Submitted requests" (filter Status = Submitted, columns: Title,
Requested by, Amount, Category, Created on) and the main form. Add a dashboard with a chart
"Requests by status". Publish.

### B7. Approval flow
Solution → New → Automation → Cloud flow → Automated:
- Trigger: **When a row is added, modified or deleted** (Dataverse) — Change type: Modified,
  Table: Requests, Select columns: `statuscode`, Filter rows: `statuscode eq <Submitted value>`.
- **Start and wait for an approval** (Approvals) — type Approve/Reject, first to respond;
  title `Request: @{triggerOutputs()?['body/cti_title']} (£@{...amount})`; assigned to you.
- **Condition** on `Outcome` = Approve →
  - Yes: **Update a row** Requests: Status = Approved, Decided by = responder, Decision
    comment = comments. **Add a new row** Approval Decision: Outcome Approved.
  - No: same with Rejected.
- **Send an email (V2)** to the requester if `cti_NotificationsEnabled` is yes.
The three connectors (Dataverse, Approvals, Office 365 Outlook) become **connection
references** in the solution; keep their names matching `deployment-settings/*.json`
(`cti_sharedcommondataserviceforapps`, `cti_sharedapprovals`, `cti_sharedoffice365`).

Submit a request from the Canvas app, approve it from Teams or the Approvals centre, watch
the status flip. **Screenshot the Canvas app, the Model-driven view and a flow run.**

## Part C: get the solution into source control (45 min)

On your Mac:
```bash
brew install dotnet-sdk
dotnet tool install --global Microsoft.PowerApps.CLI.Tool
pac auth create --environment "https://<dev-env>.crm11.dynamics.com"   # browser sign-in
pac solution export --name RequestHub --path out/RequestHub.zip --managed false
pac solution export --name RequestHub --path out/RequestHub_managed.zip --managed true
pac solution unpack --zipfile out/RequestHub.zip --folder solutions/RequestHub/src \
  --packagetype Both
git add solutions && git commit -m "Initial export of RequestHub" && git push
```
Or skip the local step and run **Export solution from dev** from the Actions tab once Part D
is done; it does the same and opens a PR. Either way `solutions/RequestHub/src` then holds
the tables, forms, views, roles, flows (as JSON) and environment variables as reviewable
text. The Canvas app stays packed as an `.msapp`. Open the folder and look; this is what
"solution as source" means in a JD.

## Part D: service principal for the pipeline (30 min)

The workflows authenticate as an app, not as you.

1. Azure portal → Microsoft Entra ID → App registrations → New: `github-requesthub-deployer`.
   Note **Application (client) ID** and **Directory (tenant) ID**. Certificates & secrets →
   New client secret → copy the value.
2. admin.powerplatform.microsoft.com → for **each** of dev, test, prod: Environment →
   Settings → Users + permissions → **Application users** → New app user → pick the app →
   Business unit = root → Security roles: **System Administrator**.
3. GitHub repo → Settings → Secrets and variables → Actions:
   - Secrets: `PP_CLIENT_ID`, `PP_CLIENT_SECRET`, `PP_TENANT_ID`
   - Variables: `PP_DEV_URL`, `PP_TEST_URL`, `PP_PROD_URL`
4. Settings → Environments → create `test` and `prod`; on **prod** tick Required reviewers
   and add yourself.

## Part E: run the pipeline (20 min)

1. Actions → **Export solution from dev** → Run workflow. It exports, unpacks and opens a
   PR. Merge it.
2. The merge triggers **Build and deploy**: pack as managed → solution checker → import to
   test → **waits for your approval** → import to prod. Approve it.
3. Open the test and prod environments: Request Hub is there as a **managed** solution,
   with the threshold set to 1000 in test and 5000 in prod from the settings files.
   **Screenshot the workflow run with the approval, and the managed solution in prod.**

Then make a visible change in dev (add a column, tweak the app), rerun the export, review
the diff in the PR, merge, approve. That cycle is the demo.

## What you can now say, truthfully

- Designed a Dataverse data model (two related tables, choices, business rule, environment
  variables) and built both a Canvas app and a Model-driven app over it with role-based
  security (user-level vs organisation-level access).
- Built a Power Automate approval flow with connection references.
- Set up Power Platform ALM: solutions unpacked to source in Git, managed builds, solution
  checker, and GitHub Actions promoting dev → test → prod with deployment settings per
  environment and a human approval gate before production.
- Authenticated CI/CD with a service principal registered as an application user in each
  environment.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Developer plan sign-up says "personal accounts not supported" | Use the `@<tenant>.onmicrosoft.com` user from Part A |
| `pac admin create` says "The tenant does not have a CRM license" | No Power Apps Developer Plan on the tenant yet. M365 admin centre → Marketplace → search "Power Apps for Developer" (£0) → Buy, then assign it to your user. The first developer environment is created for you a minute later |
| `pac admin create --region unitedkingdom` fails with "macroRegion ... is not valid" | CLI 2.16 validates `--region` against the macro-region list for Developer type. Use `--macro-region europe-uk` and omit `--region` |
| `pac` on Mac says "You must install .NET" after `brew install dotnet` | `export DOTNET_ROOT=/opt/homebrew/opt/dotnet/libexec; export DOTNET_ROLL_FORWARD=Major` (add to `~/.zprofile`) |
| Export fails with `AADSTS7000215: Invalid client secret` | The secret stored in GitHub is the Secret **ID**, not the **Value**, or has a stray space. Make a new client secret, copy its Value, update `PP_CLIENT_SECRET` |
| Build fails with "Solution package type did not match requested type" | A managed package can only be packed from source unpacked from both forms. The export workflow exports managed and unmanaged and unpacks with `solution-type: Both` |
| Import fails with "Some dependencies are missing … connectionreference" | The flow uses a connection reference that isn't in the solution (often created with the default `new_` prefix when a trigger was re-added). Solution → Add existing → More → Connection reference, then re-export |
| Flow arrives in test/prod switched off | Expected on first deploy: those environments have no connections yet. Create the connections there, add their ids to `deployment-settings/*.json`, redeploy |
| `pac auth create` opens the wrong account | `pac auth clear` then retry in a private window |
| Import fails on connection references | The `ConnectionId` in `deployment-settings/*.json` must be a connection owned by the app user in that environment: create the connections in test/prod while signed in as yourself, share them with the app user, paste the ids |
| Solution checker fails the build | Open the report in the Actions log; most findings are Canvas formula warnings you can fix in minutes. Set `fail-on-analysis-error: false` temporarily if you need to unblock |
