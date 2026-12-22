# UAT checklist

Run with one requester, one regional approver and the fallback approver. Record the result,
the date and where it was run. Results so far are from the dev environment, run by the
solution owner acting in every role; they still need repeating in test with separate users.

| # | Scenario | Steps | Expected | Result |
|---|---|---|---|---|
| 1 | Happy path | Submit a Performance report request for an active UK client. Approver approves. | Status Approved. Decided on set. One Approval Decision row with the comment. | Pass, dev, 22 Dec 2026 |
| 2 | Rejected with comment | Submit a request. Approver rejects with a comment. | Status Rejected. Comment saved on the Approval Decision row. | Pass, dev, 22 Dec 2026 (run together with scenario 4) |
| 3 | Inactive client | Submit a request for a client marked Inactive. | Status Rejected with reason "Client is inactive". No approval sent. | Pass, dev, 22 Dec 2026 |
| 4 | No regional approver | Submit a request for a client with no regional approver. | Approval goes to the fallback approver. "Fallback approver used" is Yes. | Pass, dev, 22 Dec 2026 |
| 5 | Needed by in the past | Try to submit with yesterday's date. | The save is refused with "Needed by cannot be in the past". No record created. | Pass, dev, 22 Dec 2026 (through the Web API; form not yet checked) |
| 6 | Reminder | Submit a request and leave it. | Approver gets one reminder after the configured delay. Status still Submitted. | Not run: reminder not built yet |
| 7 | Edit without resubmitting | Edit the notes on a decided request and save. Then set Status back to Submitted and save. | The notes edit starts no run. The resubmission starts one new approval. | |
| 8 | Report accuracy | Compare ten sample requests with the Power BI page. | Turnaround and late figures match the hand calculation. | Pass, dev, 22 Dec 2026. All four card figures recalculated from the sample file for all 60 requests |

## Sign-off

| Role | Name | Date | Signed off |
|---|---|---|---|
| Requester representative | | | |
| Approver representative | | | |
| Solution owner | | | |
