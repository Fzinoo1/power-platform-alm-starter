# Power BI page: Client report requests

One page, built over Dataverse with the Dataverse connector in import mode.

## Model

| Table | Source | Key columns |
|---|---|---|
| Requests | `cti_ClientReportRequest` | Status, Report type, Created on, Decided on, Delivered on, Needed by |
| Clients | `cti_Client` | Region, Segment |
| Date | Calculated table | Date, Month, Is working day |

Relationships: Clients 1 to many Requests on Client. Date 1 to many Requests on Created on.

## Measures

```DAX
Requests = COUNTROWS ( Requests )

Open Requests =
CALCULATE ( [Requests], Requests[Status] IN { "Submitted", "Approved" } )

Delivered Requests =
CALCULATE ( [Requests], Requests[Status] = "Delivered" )

Avg Working Days To Deliver =
AVERAGEX (
    FILTER ( Requests, NOT ISBLANK ( Requests[Delivered on] ) ),
    CALCULATE (
        COUNTROWS ( 'Date' ),
        DATESBETWEEN ( 'Date'[Date], Requests[Created on], Requests[Delivered on] ),
        'Date'[Is working day] = TRUE ()
    ) - 1
)

Avg Hours To Decision =
AVERAGEX (
    FILTER ( Requests, NOT ISBLANK ( Requests[Decided on] ) ),
    DATEDIFF ( Requests[Created on], Requests[Decided on], HOUR )
)

Late Requests =
CALCULATE (
    [Requests],
    FILTER (
        Requests,
        ( Requests[Status] <> "Delivered" && Requests[Needed by] < TODAY () )
            || ( Requests[Status] = "Delivered" && Requests[Delivered on] > Requests[Needed by] )
    )
)

Late % = DIVIDE ( [Late Requests], [Requests] )
```

## Layout

| Visual | Answers |
|---|---|
| Four cards: Open, Delivered, Avg working days to deliver, Late % | How are we doing right now? |
| Stacked bar: requests by status and region | Where is the queue? |
| Bar: average working days to deliver by report type | Which reports take longest? |
| Line: requests per month | Is demand rising? |
| Table: open requests past their needed-by date | What needs chasing today? |

Slicers: Region, Report type, Month.

## Check before sharing

Pick ten requests from the sample data, work out their turnaround by hand and confirm the
report shows the same figures. Record the check in the UAT checklist, scenario 8.
