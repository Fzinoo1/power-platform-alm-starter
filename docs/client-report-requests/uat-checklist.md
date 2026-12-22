# UAT checklist

Run in the test environment with one requester, one regional approver and the fallback
approver. Record the result, the date and who ran it.

| # | Scenario | Steps | Expected | Result |
|---|---|---|---|---|
| 1 | Happy path | Submit a Performance report request for an active UK client. Approver approves. | Status Approved. Requester notified. One Approval Decision row. Teams post in client service channel. | |
| 2 | Rejected with comment | Submit a request. Approver rejects with a comment. | Status Rejected. Comment visible on the record and in the requester's notification. | |
| 3 | Inactive client | Submit a request for a client marked Inactive. | Status Rejected with reason "Client is inactive". No approval sent. | |
| 4 | No regional approver | Submit a request for a client with no regional approver. | Approval goes to the fallback approver. "Fallback approver used" is Yes. | |
| 5 | Needed by in the past | Try to submit with yesterday's date. | The form blocks it with a clear message. No record created. | |
| 6 | Reminder | Submit a request and leave it. | Approver gets one reminder after the configured delay. Status still Submitted. | |
| 7 | Repeated run | Edit the notes on a decided request, then set Status back to Submitted and save. | No second Approval Decision row for the first decision. A new approval starts only for the new submission. | |
| 8 | Report accuracy | Compare ten sample requests with the Power BI page. | Turnaround and late figures match the hand calculation. | |

## Sign-off

| Role | Name | Date | Signed off |
|---|---|---|---|
| Requester representative | | | |
| Approver representative | | | |
| Solution owner | | | |
