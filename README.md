# Delhivery Logistics: Feature Engineering, Statistical Analysis and Operational Insights

## Project Overview
This project presents a feature engineering, statistical testing, and operational analysis study on logistics data from Delhivery's data engineering pipelines[cite: 1, 40]. Using a raw dataset of **144,867 segment-level records** across **14,787 unique trips** (`26,222` merged hub-to-hub legs), the analysis cleans and aggregates multi-segment trips, engineers hub and time features, compares routing estimates against actual delivery performance, applies IQR outlier capping, and identifies key state and corridor patterns to support forecasting models and operational planning[cite: 1, 40, 41].

---

## Business Problem & Objectives
Delhivery's data and operations teams need clean, structured trip-level features and empirical insights from raw segment logs to improve delivery-time forecasting and hub/corridor capacity decisions[cite: 1, 40]:
1. **Data Cleaning & Two-Stage Aggregation:** How should multi-row segment records be sanitized, merged by hub leg (`trip_uuid`, `source_center`, `destination_center`), and rolled up to the trip level (`trip_uuid`)?[cite: 1, 40]
2. **Feature Engineering:** How can hub names, timestamps, and origin-destination durations be transformed into informative location, calendar, speed, and delay features?[cite: 1, 40]
3. **Time, Distance & Hypothesis Comparisons:** How do OD duration, warehouse scan duration, OSRM routing estimates, and summed segment metrics compare visually and statistically?[cite: 1, 40]
4. **Outlier Treatment, Encoding & Scaling:** How do IQR capping, one-hot encoding, and feature standardization/normalization prepare the trip dataset for modeling?[cite: 1, 40]

---

## Dataset Summary
* **Total Raw Records:** 144,867 segment rows (144,316 after removing rows with missing hub names; 26,222 merged legs; 14,787 unique trips)
* **Raw Features:** 24 columns covering trip/route identifiers, `route_type`, hub IDs and names, timestamps (`trip_creation_time`, `od_start_time`, `od_end_time`, `cutoff_timestamp`), scan duration (`start_scan_to_end_scan`), trip metrics (`actual_distance_to_destination`, `actual_time`, `osrm_time`, `osrm_distance`, `factor`), and segment metrics (`segment_actual_time`, `segment_osrm_time`, `segment_osrm_distance`, `segment_factor`)[cite: 1, 40, 41]
* **Data Integrity:** 0 duplicate rows; missing values occur only in `source_name` (293 rows, $0.20\%$) and `destination_name` (261 rows, $0.18\%$) and are dropped cleanly[cite: 40, 41]
* **Dataset Source:** The raw CSV file (`delhivery_data.csv`, ~54 MB) is excluded from this repository due to file size and can be downloaded from Kaggle at https://www.kaggle.com/datasets/nayanack/delhivery[cite: 1, 40]

---

## Key Findings & Statistical Insights

### 1. Distributions, Two-Stage Aggregation & Outliers
* All distance and duration variables are strongly right-skewed across both raw segment rows and aggregated trips, reflecting a mix of short local runs and long intercity hauls[cite: 40, 41].
* Applying IQR capping (`[Q1 - 1.5 * IQR, Q3 + 1.5 * IQR]`) bounds extreme upper-tail values across numerical features (such as `start_scan_to_end_scan`, `actual_time`, `osrm_time`, `osrm_distance`, and summed segment metrics) while retaining all 14,787 trip records[cite: 40, 41].

### 2. Time, Distance & Paired Hypothesis Testing
* Paired t-tests (`scipy.stats.ttest_rel` at $\alpha = 0.05$) reject $H_0$ across all five compared trip time and distance pairs ($p < 0.001$)[cite: 40, 41].
* For `actual_time` vs. `osrm_time`, the mean paired difference is **142.85 minutes** and the Mean Absolute Error (MAE) is **143.03 minutes**, showing that actual trip durations regularly run longer than OSRM estimates due to hub dwell, loading/unloading, and real-world traffic[cite: 40, 41].
* `od_time_diff_mins` vs. `start_scan_to_end_scan` shows a mean paired difference of **180.81 minutes**, highlighting differences between origin-destination timestamp spans and hub scan boundaries[cite: 40, 41].

### 3. Feature Relationships, Encoding & Scaling
* Planned and cumulative metrics (`actual_distance_to_destination`, `osrm_distance`, `osrm_time`, and summed segment fields) exhibit strong positive correlations, while `start_scan_to_end_scan` retains distinct hub-window variation[cite: 40, 41].
* One-hot encoding expands categorical columns (`route_type` and `data`), and applying `StandardScaler` and `MinMaxScaler` produces zero-mean/unit-variance and $[0, 1]$-bounded feature columns ready for downstream models[cite: 40, 41].

### 4. State & Corridor Patterns
* Origin trip volume is heavily concentrated in top states led by **Maharashtra** (2,682 trips; avg OSRM distance 130.26 km; avg actual time 234.66 min), **Karnataka** (2,229 trips; avg OSRM distance 96.15 km; avg actual time 168.10 min), and **Haryana** (1,669 trips; avg OSRM distance 279.58 km; avg actual time 439.04 min)[cite: 40, 41].
* The busiest inter-city corridor in the dataset is **Bangalore_Nelmngla -> Bengaluru_KGAirprt** (151 trips; avg distance 38.08 km; avg actual time 87.87 min vs. avg OSRM time 48.05 min), followed by **Bengaluru_Bomsndra -> Bengaluru_KGAirprt** (121 trips) and **Bengaluru_KGAirprt -> Bangalore_Nelmngla** (108 trips)[cite: 40, 41].

---

## Actionable Business Recommendations
* **Add Realistic Time Buffers to Delivery Promises:** Include route-type and corridor-specific time buffers on top of raw map routing estimates so delivery promises better match real-world transit and hub handling times[cite: 40, 41].
* **Prioritize Fleet and Hub Capacity in Top States and Corridors:** Focus vehicle allocation, sorting shifts, and dock throughput on high-volume states and top city-to-city corridors to prevent peak-load bottlenecks[cite: 40, 41].
* **Separate Planning for Full Truck Load and Carting Operations:** Manage long-haul FTL highway routes separately from short-haul Carting runs, accounting for urban traffic, frequent stops, and local handling variability[cite: 40, 41].
* **Tighten Hub Scan and Handover Discipline:** Monitor gaps between origin-destination timestamps and scan durations at busy hubs to catch pre-departure or post-arrival waiting bottlenecks[cite: 40, 41].

---

## Repository Structure
```text
├── delhivery_feature_engineering_analysis.ipynb   # Main Jupyter Notebook with code, visualizations & statistical tests
├── delhivery_feature_engineering_analysis.pdf     # Exported PDF report of the complete analysis
└── README.md                                      # Project documentation and summary of findings
