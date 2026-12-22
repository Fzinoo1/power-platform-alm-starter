# Flow specification: Approve client report request

Built as a solution-aware cloud flow in Power Automate, so it travels with the solution
through the pipeline.

## Trigger

**Dataverse: when a row is added, modified or deleted**

- Change type: Added or Modified
- Table: Client Report Requests
- Filter rows: `cti_status eq <Submitted>`
- Select columns: `cti_status`, so that editing the notes does not start a second run

## Steps

| # | Action | Detail |
|---|---|---|
| 1 | Get the client | Dataverse "Get a row by ID" on the request's Client lookup |
| 2 | Condition: client active? | If `cti_Active` is No, go to the Rejected branch with the reason "Client is inactive" |
| 3 | Work out the approver | Regional approver's email if set, otherwise the `cti_FallbackApproverEmail` environment variable. Set "Fallback approver used" to match |
| 4 | Check for an existing decision | List rows in Approval Decisions for this request. If one exists, end the run. This makes a repeated run safe |
| 5 | Start and wait for an approval | Approve/Reject, first to respond. Title, client, report type, needed by, notes and a link to the record |
| 6 | Reminder (parallel branch) | Delay for `cti_ReminderAfterDays`, then if the request is still Submitted, send the approver a reminder |
| 7a | Approved | Update the request: Status Approved, Decided on now. Add an Approval Decision row. Post to the client service Teams channel |
| 7b | Rejected | Update the request: Status Rejected, Decided on now. Add an Approval Decision row with the comment |
| 8 | Tell the requester | Email or Teams message with the outcome and any comment |

## Error handling

- Steps 1 to 8 sit in a **Try** scope. A **Catch** scope runs only if Try fails or times out.
- Catch writes the run id, the failed action and the error message to the request's Notes,
  and emails the flow owner. The request stays Submitted so nothing is lost.
- Dataverse actions use a retry policy of four attempts with exponential backoff for
  temporary failures.
- The approval times out after 14 days. A timed-out request is left Submitted and flagged in
  the report as overdue.

## Controls

| Control | How it is met |
|---|---|
| Nothing is approved without a person | The flow has no auto-approve branch |
| Every decision is traceable | One Approval Decision row per request, with who, when and the comment |
| No duplicate decisions | Step 4, and the trigger only fires on a change to Status |
| Least privilege | The flow runs under connection references, bound per environment by the pipeline |
| Only approved connectors | Dataverse, Approvals, Office 365 Outlook and Teams, all in the Business group of the data loss prevention policy |
| No client data leaves the tenant | No HTTP or third-party connectors are used |
| Settings differ by environment, the solution does not | Fallback approver and reminder delay are environment variables |
