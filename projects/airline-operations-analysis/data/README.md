# Data files

This folder contains the source datasets used by the Airline Operations & Flight Performance Power BI report.

| File | Rows / size | Purpose |
|---|---:|---|
| `flights.csv.zip` | Approximately 10.6 MB compressed | Flight-level fact data |
| `airlines.csv` | 11 rows | Airline code-to-name lookup |
| `airports.csv` | 8 rows | Airport code, name, city, state, and departure reference counts |
| `cancellation_codes.csv` | 4 rows | Cancellation-code descriptions |

Extract `flights.csv.zip` before using the standalone flight-level CSV in another analysis tool. The Power BI report already contains the `flights` table in its model.
