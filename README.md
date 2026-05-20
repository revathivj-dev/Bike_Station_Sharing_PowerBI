# 🚲 Smart City Bike Sharing Analysis

A Power BI project analyzing bike station data across European cities to evaluate infrastructure utilization, identify operational risks, and provide actionable insights for urban mobility planning.

---

## 📌 Objectives
- Assess network health by comparing bike capacity vs. availability.
- Identify return bottlenecks (empty/full stations).
- Analyze temporal trends (hourly, daily, yearly usage).
- Compare city-level utilization to highlight underperforming regions.
- Provide operational insights for rebalancing and promotional strategies.

---

## 🛠 Methodology
### Data Preparation
- Imported raw datasets into Power BI.
- Cleaned station names, removed unnecessary fields.
- Split latitude/longitude, standardized date/time formats.
- Removed duplicates for integrity.

### Data Modeling
- Designed **Star Schema**:
  - **Fact_BikeAvailability** – bike counts, stands, timestamps.
  - **Dim_Station** – station details, capacity.
  - **Dim_City** – city-level grouping.
  - **Dim_DateTime** – hourly, daily, yearly trends.
- Established active relationships across tables.

### DAX Measures
- `TotalCapacity` – SUM of bike stands per station.
- `TotalAvailableBikes` – SUM of available bikes.
- `Utilization_ByCity` – Ratio of available bikes to total capacity.
- `OccupiedStands
