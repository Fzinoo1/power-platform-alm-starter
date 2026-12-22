# Flow specification: Approve client report request

Built as a solution-aware cloud flow in Power Automate, so it travels with the solution
through the pipeline.

## Trigger

**Dataverse: when a row is added, modified or deleted**

- Change type: Added or Modified
- Table: Client Report Requests
- Filter rows: `cti_status eq <Submitted>`
- Select columns: `cti_status`, so that editing the notes does not start a second run
- Submitted is choice value `770640000`

## Steps

| # | Action | Detail |
|---|---|---|
| 1 | Get the client | Dataverse "Get a row by ID" on the request's Client lookup |
| 2 | Condition: client active? | If Active is No, set Status to Rejected, stamp Decided on, and add "Rejected: client is inactive" to Notes. No approval is sent |
| 3 | Condition: has a regional approver? | If yes, get that user. If no, set "Fallback approver used" to Yes |
| 4 | Start and wait for an approval | Approve/Reject, first to respond. Assigned to the regional approver, or to the `cti_FallbackApproverEmail` environment variable. Shows the client, report type, needed by and notes |
| 5a | Approved | Update the request: Status Approved, Decided on now. Add an Approval Decision row with the approver's comment |
| 5b | Rejected | Update the request: Status Rejected, Decided on now. Add an Approval Decision row with the comment |

The requester sees the outcome on the request record. The flow uses only the Dataverse and
Approvals connectors, so it runs on a tenant with no mailbox or Teams licence.

### Not built yet

- **Reminder after `cti_ReminderAfterDays`.** The environment variable exists; the parallel reminder branch does not.
- **Email or Teams notification to the requester.** Needs a mail or Teams connection in each environment.

### Why there is no duplicate-decision check

An earlier draft listed existing Approval Decisions and stopped if one was found. That would
block a legitimate resubmission after a rejection. The trigger only fires when Status changes
to Submitted, which is enough to stop repeat runs from other edits.

## Error handling

- Steps 1 to 5 sit in a **Try** scope. A **Catch** scope runs only if Try fails or times out.
- Catch writes the run id to the request's Notes. The request stays Submitted so nothing is lost.
- Dataverse actions use the connector's default retry policy for temporary failures.
- If the approval times out, Catch runs and the request is left Submitted, where the report shows it as late.

## Controls

| Control | How it is met |
|---|---|
| Nothing is approved without a person | The flow has no auto-approve branch |
| Every decision is traceable | One Approval Decision row per request, with who, when and the comment |
| No repeat runs from unrelated edits | The trigger only fires on a change to Status |
| Least privilege | The flow runs under connection references, bound per environment by the pipeline |
| Only approved connectors | Dataverse and Approvals |
| No client data leaves the tenant | No HTTP or third-party connectors are used |
| Settings differ by environment, the solution does not | Fallback approver and reminder delay are environment variables |
