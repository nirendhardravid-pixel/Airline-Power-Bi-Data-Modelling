# DAX Measures and Summary Tables

Model: 6 tables (`airlines`, `airports`, `aircraft`, `passengers`, `flights`, `bookings`).
Relationships are one-to-many, from the dimension (one side) to the fact (many side).

## 1. KPI measures
```DAX
Total Passengers = DISTINCTCOUNT(passengers[passenger_id])

Total Flights = DISTINCTCOUNT(flights[flight_id])

Total Bookings = DISTINCTCOUNT(bookings[booking_id])

Total Revenue = SUM(bookings[fare_amount])

Avg Fare = DIVIDE([Total Revenue], [Total Bookings])
```

## 2. Flight performance measures
```DAX
Delayed Flights =
CALCULATE(COUNTROWS(flights), flights[status] = "Delayed")

Cancelled Flights =
CALCULATE(COUNTROWS(flights), flights[status] = "Cancelled")

On-Time % =
DIVIDE(
    CALCULATE(COUNTROWS(flights), flights[status] = "On Time"),
    COUNTROWS(flights)
)

Cancellation Rate =
DIVIDE([Cancelled Flights], COUNTROWS(flights))
```
Format `On-Time %` and `Cancellation Rate` as Percentage.

## 3. Passengers with more than one booking
```DAX
Repeat Passengers =
COUNTROWS(
    FILTER(
        passengers,
        CALCULATE(COUNTROWS(bookings)) > 1
    )
)
```

## 4. Role-playing dimension (Airports)
`flights[origin_airport_id]` is the active relationship to `airports`.
`flights[dest_airport_id]` is the inactive relationship, used only through a measure:
```DAX
Arrivals =
CALCULATE(
    COUNTROWS(flights),
    USERELATIONSHIP(flights[dest_airport_id], airports[airport_id])
)
```

## 5. Summary tables (SUMMARIZE)
Summary tables are static and do not respond to slicers, so use them for reporting. Use measures for dynamic KPIs.

**Airline Revenue Summary**
```DAX
Airline Revenue Summary =
SUMMARIZE(
    bookings,
    airlines[airline_name],
    bookings[seat_class],
    "Total Revenue", SUM(bookings[fare_amount]),
    "Total Bookings", COUNT(bookings[booking_id])
)
```

**Airline Performance Summary**
```DAX
Airline Performance Summary =
SUMMARIZE(
    flights,
    airlines[airline_name],
    "Total Flights", COUNT(flights[flight_id]),
    "Delayed Flights", CALCULATE(COUNTROWS(flights), flights[status] = "Delayed"),
    "Cancelled Flights", CALCULATE(COUNTROWS(flights), flights[status] = "Cancelled"),
    "On-Time %", DIVIDE(
        CALCULATE(COUNTROWS(flights), flights[status] = "On Time"),
        COUNT(flights[flight_id])
    )
)
```

**Flight Status**
```DAX
Flight Status =
SUMMARIZE(
    flights,
    flights[status],
    "Count", COUNT(flights[flight_id])
)
```

## 6. Checks
| Check | Expected value |
|---|---|
| Total Revenue | 30,109,470 |
| Total Bookings | 1,500 |
| Total Flights | 400 |
| Flight Status | On Time 269, Delayed 108, Cancelled 23 |
