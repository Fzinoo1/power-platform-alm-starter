# User stories

## 1. Submit a request

As a **salesperson**, I want to request a client report from one form, so that I do not have
to find out who to email.

- Given I open Request Hub, when I choose "Client report request", then I can pick a client,
  a report type and a date needed by.
- The date needed by cannot be in the past.
- When I submit, the request is saved with status Submitted and my name as requester.
- I see the new request in "My requests" within five seconds.

## 2. Stop requests for unknown or inactive clients

As a **client service manager**, I want requests for inactive clients stopped early, so that
analysts do not start work that should not be done.

- When a request names a client marked Inactive, the flow sets the status to Rejected.
- The requester gets a message saying the client is inactive and who to contact.
- No approval is sent to an approver for that request.

## 3. Route to the right approver

As an **approver**, I want to receive only requests for my region, so that I am not asked to
decide things I do not own.

- The approval goes to the approver set on the client's region.
- The approval shows the client, report type, date needed by and the requester's notes.
- If no approver is set for the region, the request goes to the fallback approver held in an
  environment variable and the run is logged as "fallback used".

## 4. Know what happened to my request

As a **salesperson**, I want to see the decision and the reason, so that I can go back to the
client with an answer.

- When a request is approved or rejected, I get a notification within one minute of the decision.
- The request record shows who decided, when, and any comment.
- Every decision adds one row to Approval Decisions. A repeated run never adds a second row.

## 5. See how long requests take

As a **head of client service**, I want to see turnaround time by report type and region, so
that I can find where requests get stuck.

- The Power BI page shows open requests by status, and average working days from Submitted
  to Delivered.
- I can filter by region, report type and month.
- The figures match the Dataverse records when checked against ten sample requests.
