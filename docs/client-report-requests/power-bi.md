# Power BI page: Client report requests

One page, built in the Power BI service over Dataverse with the Dataverse connector in import
mode. Built and checked against the sample data on 22 December 2026.

## Model

One flat table, **Requests**, shaped in Power Query. It reads `cti_clientreportrequest`, joins
`cti_client` to bring in Region and Segment, drops the build-time TEST rows, and adds the
calculated columns below. The report was built in the browser, so the calculations are done
in Power Query rather than as DAX measures.

| Column | How it is worked out |
|---|---|
| Created, Needed by, Decided, Delivered | The Dataverse date and time columns as dates |
| Month | First day of the month of Created |
| Working days to deliver | Weekdays from Created to Delivered, not counting the first day. Blank if not delivered. Bank holidays are not excluded |
| Hours to decision | Hours from Created on to Decided on. Blank if undecided |
| Open | 1 if Status is Submitted or Approved |
| Delivered count | 1 if Status is Delivered |
| Late | 1 if the request is open and past its Needed by date, or was delivered after it |
| Late or on time | Late as text, for filtering |

Rejected requests are never counted as late.

## Layout

| Visual | Answers |
|---|---|
| Card with four figures: Open requests, Delivered, Avg working days to deliver, Late requests | How are we doing right now? |
| Stacked bar: count of requests by region, split by status | Where is the queue? |
| Bar: average working days to deliver by report type | Which reports take longest? |
| Line: count of requests by month | Is demand rising? |
| Table: open requests past their needed-by date | What needs chasing today? |

Clicking a region, report type or month in any chart filters the rest of the page.

## Differences from the original design

- Late is shown as a count, not a percentage.
- There are no separate slicers; the charts cross-filter instead.
- There is no Date table, because the working-day count is done in Power Query.

A version built in Power BI Desktop could restore all three with the DAX measures from the
original design.

## Check against the sample data

The four card figures were recalculated from `data/client-report-requests/requests.csv` with
a separate script on 22 December 2026 and match the report.

| Figure | Report | Recalculated |
|---|---|---|
| Open requests | 15 | 15 |
| Delivered | 32 | 32 |
| Avg working days to deliver | 4.94 | 4.94 |
| Late requests | 28 | 28 |

Late requests depends on today's date, so that figure moves as time passes.
