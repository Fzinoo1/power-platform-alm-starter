# Data model

Two new tables in the Request Hub solution (publisher prefix `cti`). The existing
`cti_Request` and `cti_ApprovalDecision` tables are not changed, apart from one new lookup
on Approval Decision.

```mermaid
erDiagram
    cti_Client ||--o{ cti_ClientReportRequest : "has"
    cti_ClientReportRequest ||--o{ cti_ApprovalDecision : "decided by"
    SystemUser ||--o{ cti_ClientReportRequest : "requested by"
    SystemUser ||--o{ cti_Client : "approver for region"
```

## Client (`cti_Client`)

| Column | Type | Notes |
|---|---|---|
| Name (`cti_Name`) | Text, required | Primary column |
| Client reference (`cti_ClientReference`) | Text, required, alternate key | Stands in for the CRM id |
| Region (`cti_Region`) | Choice: UK, Europe, Middle East, Asia | |
| Segment (`cti_Segment`) | Choice: Institutional, Wholesale, Wealth | |
| Regional approver (`cti_RegionalApprover`) | Lookup to User | Who approves requests for this client |
| Active (`cti_Active`) | Yes/No, default Yes | Inactive clients cannot have requests approved |

## Client Report Request (`cti_ClientReportRequest`)

| Column | Type | Notes |
|---|---|---|
| Title (`cti_Title`) | Text, required | Primary column |
| Client (`cti_Client`) | Lookup to Client, required | |
| Report type (`cti_ReportType`) | Choice: Performance, Holdings, Responsible investment, Fees, Other | |
| Needed by (`cti_NeededBy`) | Date only, required | Business rule: not in the past |
| Notes (`cti_Notes`) | Multiline text | |
| Requested by (`cti_RequestedBy`) | Lookup to User | Set by the app to the signed-in user |
| Status (`cti_Status`) | Choice: Submitted, Approved, Rejected, Delivered | Default Submitted |
| Decided on (`cti_DecidedOn`) | Date and time | Written by the flow |
| Delivered on (`cti_DeliveredOn`) | Date and time | Set when an analyst marks it Delivered |
| Fallback approver used (`cti_FallbackUsed`) | Yes/No | Written by the flow |

## Approval Decision (`cti_ApprovalDecision`), one addition

| Column | Type | Notes |
|---|---|---|
| Client report request (`cti_ClientReportRequest`) | Lookup | Empty for the original generic requests |

## Security

| Role | Client | Client Report Request |
|---|---|---|
| Request Hub Requester | Read (organisation) | Create, read and write own records |
| Request Hub Approver | Read (organisation) | Read and write (organisation) |

## Environment variables

| Name | Purpose | Test | Prod |
|---|---|---|---|
| `cti_FallbackApproverEmail` | Used when a client has no regional approver | set per environment | set per environment |
| `cti_ReminderAfterDays` | Working days before a reminder | 1 | 2 |
