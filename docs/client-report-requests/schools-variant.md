# The same pattern for a group of schools

The request, named approver, decision history and turnaround report are not specific to
asset management. This is how the same build maps onto staff requests across a
multi-academy trust.

> Designed, not built. Fictional trust, synthetic data.

## Mapping

| Asset manager version | Schools version |
|---|---|
| Client | Academy |
| Region | Phase (Primary, Secondary, Sixth form) |
| Regional approver | Academy business manager |
| Client Report Request | Staff Request |
| Report type | Request type: IT equipment, Data report, Room change, Trip approval, Other |
| Client service Teams channel | Academy operations Teams channel |

No pupil data is held. A Staff Request records the member of staff, the academy and what is
being asked for.

## Copilot Studio agent: "Request Hub assistant"

An agent in Microsoft Teams so staff can ask about requests without opening the app.

| Part | Design |
|---|---|
| Knowledge | A SharePoint library holding the request policy and the "how to" guide. Answers cite the page they came from |
| Topic: Check my request | Asks which request, then calls a Power Automate flow that returns the status, approver and decision comment for requests where the signed-in user is the requester |
| Topic: Start a request | Collects academy, request type and date needed by, confirms back to the user, then calls a flow that creates the Staff Request |
| Topic: Who approves this? | Returns the business manager for the user's academy |
| Fallback | If the agent cannot answer, it gives the service desk contact and does not guess |

## Controls

- The agent uses the signed-in user's identity, so staff only see their own requests.
- It can create a request but can never approve one.
- Generative answers are limited to the SharePoint library. General knowledge is switched off.
- The agent and its flows are in the Request Hub solution, so they move through the same
  pipeline and approval gate.

## Test conversations

| # | Staff member says | Expected |
|---|---|---|
| 1 | "Where is my laptop request?" | Status and approver for their own request |
| 2 | "Where is Sam's request?" | Declines: can only show your own requests |
| 3 | "I need a data report for Year 9 attendance by Friday" | Collects the academy, confirms, creates the request |
| 4 | "Approve my request" | Explains only the business manager can approve |
| 5 | "What is the policy on trip approvals?" | Answer from the policy page, with the source |
