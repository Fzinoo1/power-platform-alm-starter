# Process map: client report requests

## As-is (manual)

```mermaid
flowchart TD
    A[Client asks salesperson<br/>for a bespoke report] --> B[Salesperson emails<br/>client service team]
    B --> C{Does anyone<br/>pick it up?}
    C -->|no| D[Salesperson chases<br/>by email or chat]
    D --> C
    C -->|yes| E[Analyst checks client<br/>details in the CRM by hand]
    E --> F[Analyst asks a manager<br/>for sign-off by email]
    F --> G{Approved?}
    G -->|no reply| H[Analyst chases manager]
    H --> G
    G -->|no| I[Salesperson told by email]
    G -->|yes| J[Report produced<br/>and sent to salesperson]
    J --> K[Status kept in a<br/>shared spreadsheet, if at all]
```

**Where the time goes**

1. Requests sit unread because nobody owns the inbox.
2. Client details are looked up and retyped each time.
3. Approval has no named owner and no reminder.
4. Nobody can say how long a request takes, so nothing improves.

## To-be (automated)

```mermaid
flowchart TD
    A[Salesperson submits<br/>Client Report Request] --> B[Flow: look up client<br/>in the Client table]
    B -->|not found or inactive| C[Request set to Rejected<br/>requester told why]
    B -->|found| D[Flow: find approver<br/>for the client's region]
    D --> E{Approval}
    E -->|no response in<br/>two working days| F[Reminder to approver]
    F --> E
    E -->|rejected| G[Status Rejected<br/>comment saved, requester told]
    E -->|approved| H[Status Approved<br/>client service notified in Teams]
    H --> I[Analyst marks Delivered]
    I --> J[Turnaround time recorded]
    G --> K[(Approval Decisions)]
    H --> K
```

## What stays manual, on purpose

- **Producing the report.** The flow routes and tracks the request. It does not write the report.
- **The approval decision.** A named person decides. The flow never approves on its own.
