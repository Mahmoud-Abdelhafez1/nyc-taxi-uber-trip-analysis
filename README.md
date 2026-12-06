# NYC Yellow Taxi / Uber Trip Data Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-EDA%20%26%20Cleaning-150458.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib%20%26%20Seaborn-Visualizations-orange.svg)

**Interactive Case Study:** [View on Portfolio Website](https://mahmoud-abdelhafez1.github.io/mahmoud-portfolio/projects/nyc-taxi-analysis.html)

---

## 1. Project Overview
This project performs exploratory data analysis (EDA), data cleaning, feature engineering, and KPI reporting on **100,000** ride-hailing / NYC Yellow Taxi trip records (`uber_data.csv`). The notebook validates data quality, filters invalid GPS coordinates and fares, engineers temporal and unit-economic features, and summarizes trip, payment, and rate-code patterns.

## 2. Business Problem
Raw trip logs contain invalid records—such as negative fares, zero-passenger trips, and out-of-bounds or zeroed GPS coordinates—that distort revenue and operational metrics. Decision-makers need a clean dataset and clear answers on trip volume, fare drivers, payment preferences, and rate-code revenue.

## 3. Project Objectives
1. Audit raw trip records for missing values, duplicates, invalid fares, and coordinate anomalies.
2. Clean and filter the dataset using NYC bounding-box and business-logic rules.
3. Engineer temporal (`pickup_hour`, `duration_min`) and financial (`fare_per_mile`, `tip_percentage`, `speed_mph`) features.
4. Analyze relationships between trip distance, duration, fare, payment type, and rate codes.
5. Present an executive KPI summary and visual charts.

## 4. Dataset Description
- **File:** `data/uber_data.csv` (`100,000` rows × `19` columns)
- **Reference Dictionary:** `docs/data_dictionary_trip_records_yellow.pdf` (NYC TLC Yellow Taxi Trip Records Data Dictionary)
- **Time Span Note:** Inspection of `tpep_pickup_datetime` shows this 100k-row sample covers two partial dates (**March 1, 2016** and **March 10, 2016**, hours `00:00–14:00`).
- **Key Columns:** `VendorID`, `tpep_pickup_datetime`, `tpep_dropoff_datetime`, `passenger_count`, `trip_distance`, `pickup_longitude`, `pickup_latitude`, `RatecodeID`, `dropoff_longitude`, `dropoff_latitude`, `payment_type`, `fare_amount`, `tip_amount`, `total_amount`.

## 5. Tools & Technologies
- **Python:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook

## 6. Data Cleaning & Preparation
Starting from `100,000` raw records, the cleaning pipeline removes:
- **101** records with `fare_amount <= 0`
- **3** records with `passenger_count == 0`
- **990** records with out-of-bounds NYC GPS coordinates (`latitude` outside `40.0–41.5` or `longitude` outside `-75.0` to `-73.0`)
- Zeroed coordinate and invalid duration/distance records, resulting in **`98,315` clean trips** (`98.3%` retention).

## 7. Analysis Process
1. **Data Quality Audit:** Checked nulls, duplicates (`0` exact duplicates), negative fares, and TLC code distributions.
2. **Cleaning & Feature Engineering:** Parsed pickup/dropoff datetimes and derived trip duration, speed (`mph`), fare per mile, and tip percentage.
3. **Payment & Rate Code Analysis:** Mapped numeric `payment_type` and `RatecodeID` codes using the official NYC TLC dictionary.
4. **Correlation & Geospatial Analysis:** Evaluated correlations across trip metrics and plotted pickup GPS density.
5. **Executive KPI Dashboard:** Summarized core operational and financial metrics.

## 8. Key Findings
From the **`98,315`** validated trips:
- **Total Revenue:** **`$1,604,426.87`**
- **Average Fare:** **`$13.18`** | **Average Fare per Mile:** **`$6.03`**
- **Average Distance:** **`3.04 miles`** | **Average Duration:** **`14.33 minutes`**
- **Payment Mix:** Credit cards account for **`66.7%`** of trips, with an average credit-card tip of **`20.84%`**.
- **Strongest Fare Drivers:** Trip distance (`r = 0.89`) and trip duration (`r = 0.82`) strongly correlate with `fare_amount`, whereas `passenger_count` (`r = 0.01`) has virtually no effect on fare.

## 9. Business Recommendations
- **Encourage Digital Payments:** Credit card trips consistently capture tipping data (`20.84%` avg tip) and streamline settlement compared to cash (`~33%` of trips).
- **Monitor Airport & Negotiated Rate Codes:** Track `RatecodeID` 2 (JFK) and 3 (Newark) separately from standard metered trips due to distinct flat-rate and long-distance fare structures.
- **Enforce Upstream GPS & Meter Validation:** Add ingestion checks to reject `<= 0` fares and out-of-bounds coordinates before reporting.

## 10. Dashboard Preview

### Executive KPI Overview
![Executive KPIs](images/executive_kpis.png)

### Hourly Trips & Distance vs. Fare
![Hourly Trips and Distance vs Fare](images/trips_by_hour_and_distance_fare.png)

### Payment Type & Rate Code Analysis
![Payment and Rate Code Analysis](images/payment_and_rate_analysis.png)

### Correlation Matrix & Pickup Density
![Correlation Matrix](images/correlation_matrix.png)
![Pickup Density Map](images/pickup_density_map.png)

## 11. Project Structure
```text
nyc-taxi-uber-trip-analysis/
├── data/
│   └── uber_data.csv
├── docs/
│   └── data_dictionary_trip_records_yellow.pdf
├── images/
│   ├── correlation_matrix.png
│   ├── executive_kpis.png
│   ├── payment_and_rate_analysis.png
│   ├── pickup_density_map.png
│   └── trips_by_hour_and_distance_fare.png
├── uber_trip_analysis.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 12. How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/Mahmoud-Abdelhafez1/nyc-taxi-uber-trip-analysis.git
   cd nyc-taxi-uber-trip-analysis
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open and run `uber_trip_analysis.ipynb` in Jupyter Notebook or VS Code.

## 13. Data Sources & Acknowledgments
- Dataset: NYC TLC Yellow Taxi Trip Records sample (`uber_data.csv`), accompanied by the official TLC Data Dictionary (`docs/data_dictionary_trip_records_yellow.pdf`).
