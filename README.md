 Airline Data Modelling and Analytics in Power BI

A Power BI project that turns six related airline tables into a clean data model, then answers business questions on revenue, passenger behaviour and flight punctuality using DAX.

Note: The dataset is synthetic. I generated it for practice, so the insights describe this dataset and not real airlines.

 Business questions answered
1. Which airlines earn the most revenue?
2. Which seat classes drive bookings?
3. How reliable are the airlines (on-time, delayed, cancelled)?
4. Which origin cities handle the most flights?
5. Which passengers book repeatedly?
6. How reliable is the data itself (nulls, outliers, orphan records)?

 Data model
| Table | Type | Rows | Primary key |
|---|---|---|---|
| airlines | Dimension | 12 | airline_id |
| airports | Dimension | 20 | airport_id |
| aircraft | Dimension | 120 | aircraft_id |
| passengers | Dimension | 300 | passenger_id |
| flights | Fact (events) | 400 | flight_id |
| bookings | Fact (transactions) | 1,500 | booking_id |

Relationships (all one-to-many, single direction filters):
- airlines (airline_id) to flights
- aircraft (aircraft_id) to flights
- airports (airport_id) to flights on origin_airport_id (active)
- airports (airport_id) to flights on dest_airport_id (inactive)
- flights (flight_id) to bookings
- passengers (passenger_id) to bookings

Modelling decisions:
- flights points to airports twice (origin and destination). This is a role-playing dimension. Origin is the active relationship, and destination is activated inside a measure with USERELATIONSHIP.
- airlines connects directly to flights. A second path through aircraft is not used, because two active paths would make filters ambiguous.
- flights acts as a bridge, so airlines, aircraft and airports filter bookings through it.

 Key insights
| Finding | Value |
|---|---|
| Total revenue | INR 30.1M from 1,500 bookings |
| Highest revenue airline | Etihad Airways (INR 3.38M) |
| Economy share of bookings | 67.1% (First class: 2.7%) |
| Flights on time / delayed / cancelled | 67.3% / 27.0% / 5.75% (269 / 108 / 23 flights) |
| Best on-time rate | Lufthansa (82.9%) |
| Worst on-time rate | Etihad Airways (54.8%) |
| Busiest origin city | Abu Dhabi (31 flights) |
| Booking behaviour | 290 of 300 passengers booked more than once (average 5 bookings each) |

 DAX highlights
```DAX
On-Time % =
DIVIDE(
    CALCULATE(COUNTROWS(flights), flights[status] = "On Time"),
    COUNTROWS(flights)
)

Arrivals =
CALCULATE(
    COUNTROWS(flights),
    USERELATIONSHIP(flights[dest_airport_id], airports[airport_id])
)

Repeat Passengers =
COUNTROWS(
    FILTER(passengers, CALCULATE(COUNTROWS(bookings)) > 1)
)
```
All measures and the three SUMMARIZE tables are in dax_measures.md.

 Data quality checks
| Issue | Example | Treatment |
|---|---|---|
| Blank actual_dep | Cancelled flights | Valid, so excluded from delay calculations |
| Missing fare | B0011 | Left null, not filled with 0 |
| Negative fare | B0026 | Treated as an error and flagged |
| Outlier fare | B0041 (980,000, Vistara) | Flagged. Vistara's revenue is inflated by it |
| Missing / impossible baggage | B0056 / B0071 (120 kg) | Set to null |
| Orphan passenger_id | P999 (B0086) | Shows as a blank name in visuals |

Revenue figures above use the raw fare values and include these records.

 Skills demonstrated
- Fact and dimension design, cardinality and filter direction
- Role-playing dimensions with USERELATIONSHIP
- DAX measures: CALCULATE, DIVIDE, FILTER, DISTINCTCOUNT, SUMMARIZE
- Power Query: header promotion and data profiling
- Data quality checks and honest reporting of limitations

 Repository structure
- data/ : 6 CSV files
- charts/ : chart images
- dax_measures.md : measures and SUMMARIZE tables
- airline_model.pbix : Power BI file
- README.md

 How to use
1. Clone or download the repository.
2. Open airline_model.pbix in Power BI Desktop.
3. If the data does not load, update the source path to the data/ folder in Power Query.

Next improvements
- Add a Calendar table linked to departure_date (active) and booking_date (inactive).
- Clean the outlier and negative fares in Power Query and compare revenue before and after.
- Add delay minutes from scheduled_dep and actual_dep.
