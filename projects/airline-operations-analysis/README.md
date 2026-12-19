# Airline Operations & Flight Performance Analysis

An interactive **Microsoft Power BI** project exploring airline operations, flight cancellations, delays, and airport performance. The report was built with Power BI Desktop using a flight-level fact table and supporting lookup/date tables.

## Project overview

The objective is to turn flight-operation records into an interactive report that helps explore flight volume, cancellation patterns, airline-level delays, and airport-level performance.

## Report pages

The supplied `.pbix` contains four report pages:

### 1. Landing Page
- Aviation-themed banner image
- Page navigation to the report sections

### 2. Summary
- KPI cards for **Total Flights**, **Cancellation Rate**, **Cancelled Flights**, and **Completed Flights**
- Flight volume trend using the date hierarchy from `Date_master`
- Total flights by airline
- Origin-airport and destination-airport slicers

### 3. Details
- Average departure delay by airline
- Average arrival delay by airline
- Cancelled flights by airline
- Cancellation reasons (Carrier, Weather, National Air System, Security)
- Origin-city and destination-city slicers

### 4. Airport
- Total flights by origin airport
- Total flights by destination airport
- Cancellation rate by origin airport
- Cancellation rate by destination airport
- Date and airline slicers

## Data model

The report model contains these tables:

| Table | Role |
|---|---|
| `flights` | Flight-level fact table used for counts, cancellation metrics, and delay measures |
| `airlines` | Airline lookup table |
| `cancellation_codes` | Cancellation-code lookup table |
| `Date_master` | Date dimension used for date-based analysis |
| `Origin airports` | Airport lookup used in the departure/origin role |
| `Destination airports` | Airport lookup used in the arrival/destination role |

The airport lookup is represented twice in the model so origin and destination can be analysed independently. This is a role-playing-dimension approach.

## Measures visible in the report

- Total flights
- Cancelled flights
- Completed flights
- Cancellation rate
- Average departure delay
- Average arrival delay

## Files

- `Airline.pbix` — Power BI report, including the model and report pages (included in the downloadable project package).
- `data/airlines.csv` — airline codes and names (11 rows).
- `data/airports.csv` — airport codes, airport names, cities, states, and route departure reference counts (8 rows).
- `data/cancellation_codes.csv` — cancellation codes and descriptions (4 rows).
- `assets/airline-dashboard-banner.png` — aviation banner used in the report design.

**Flight-level data note:** The standalone `flights.csv` was not present among the separately uploaded source files available for this packaging step. The PBIX contains the `flights` model table used by the report. I have not fabricated or substituted a different flight dataset.

## Tools and skills demonstrated

- Microsoft Power BI Desktop
- Power Query data preparation
- Data modelling with fact, lookup, and date tables
- Separate origin and destination airport dimensions
- DAX measures and KPI cards
- Interactive slicers and report navigation
- Comparative analysis by airline, cancellation reason, and airport

## GitHub binary-file note

The Power BI `.pbix` and PNG banner are included in the downloadable project package. The connected GitHub publishing action used for this update can commit text files but cannot upload binary files directly. Use `GITHUB_UPLOAD_GUIDE.md` to add the PBIX and banner to this folder through GitHub web upload.

## How to open

1. Download `Airline.pbix` from the project folder after the binary upload step.
2. Open it in Microsoft Power BI Desktop.
3. Use the page navigator on the landing page to move between Summary, Details, and Airport.
4. Use the slicers to filter the report.

## Data provenance

The CSV files in this project were supplied for this analysis. The original dataset publisher and licence information were not included with the supplied files. Verify the source terms and add the original attribution/licence before redistributing the underlying data publicly.

---

*Portfolio project: Airline Operations & Flight Performance Analysis.*
