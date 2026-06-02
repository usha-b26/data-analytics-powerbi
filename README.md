# India Traffic Accident & Safety Analysis Dashboard (Power BI)

An interactive business intelligence and data analytics dashboard built in Power BI using the `India_Traffic_Master_Dataset`. This project cleans, transforms, and models historical traffic accident data to isolate safety hotspots, evaluate risk trends, and provide actionable spatial-temporal insights for public infrastructure safety optimization.

---

## Key Dashboard Features & Visualizations

* 🖼️ **Executive Overview:** High-level KPIs tracking total accident incidents, casualties, and severity index.
* 📍 **Geospatial Hotspot Analysis:** Spatial mapping identifying regions and cities with high-frequency traffic risks.
* ⏰ **Temporal Trends:** Time-series charts detailing accident distribution across hours of the day, days of the week, and seasonal peaks.
* 🚗 **Causal Factors Analysis:** Breakdown of incidents mapped against contributing variables such as road conditions, vehicle types, weather patterns, and speed limits.

---

## Preview & Interface Screenshots

*Replace these placeholders with your actual exported report screenshots once uploaded to your `/Screenshots` folder!*

### Page 1: Executive Safety Performance Matrix


### Page 2: Deep-Dive Causal & Risk Factor Metrics
<img width="1642" height="1006" alt="image" src="https://github.com/user-attachments/assets/e4a54613-30cf-4153-a680-363debc4a0a2" />

---

## Data Engineering & Modeling Workflow

### 1. Data ETL (Power Query)
* **Data Cleansing:** Standardized regional locations, handled null values within demographic fields, and removed duplicate transaction anomalies.
* **Data Transformation:** Merged temporal buckets into discrete morning/evening/night intervals and bucketed numeric variables for clean categorical distribution.

### 2. Data Model (Star Schema)
The system architecture transitions the flat dataset into a performance-optimized reporting schema:
* **Fact Table:** `Fact_Accidents` (captures metrics, casualties, and core transaction IDs).
* **Dimension Tables:** `Dim_Date`, `Dim_Geography`, `Dim_Environmental_Conditions`, and `Dim_Vehicle_Profile`.

### 3. DAX Calculations (Data Analysis Expressions)
Advanced custom measures created to isolate analytical performance points:
```dax
// Example Metric: Traffic Accident Severity Rate
Accident_Severity_Index = 
DIVIDE(
    SUM(India_Traffic_Master_Dataset[Fatal_Casualties]), 
    COUNT(India_Traffic_Master_Dataset[Accident_ID]), 
    0
)
