# Smart Indoor Air Quality Monitoring & Analytics Dashboard

## Project Overview

This project focuses on designing a **Smart Indoor Air Quality Monitoring & Analytics Dashboard** that transforms raw IoT sensor data into actionable insights using cloud-based analytics and interactive dashboards.

Indoor Air Quality (IAQ) significantly impacts **occupant health, comfort, and productivity** in office environments, commercial buildings, and public spaces. However, organizations often collect large volumes of sensor data without having a centralized platform to analyze and monitor it effectively.

This project solves that challenge by building an **end-to-end analytics pipeline and Power BI dashboard** that enables real-time monitoring, historical analysis, and data-driven decision-making.

---

# Business Problem

Organizations deploy indoor air quality sensors across buildings, floors, and workspaces. However, raw sensor readings alone do not provide meaningful insights.

Key challenges include:

* Lack of centralized visibility across multiple locations
* Difficulty identifying air quality risks in real time
* Limited ability to analyze trends and correlations
* No executive-level dashboards for decision makers

The solution is an **interactive analytics platform that converts raw sensor data into business insights**.

---

# Project Objectives

The main objectives of this project are:

* Monitor indoor air quality parameters in real time
* Analyze historical trends and environmental patterns
* Compare air quality across buildings, floors, zones, and spaces
* Identify correlations between environmental parameters
* Provide executives with actionable insights through dashboards

---

# Key Air Quality Parameters

The analytics system monitors the following environmental metrics:

| Parameter   | Unit  | Description                      |
| ----------- | ----- | -------------------------------- |
| Temperature | °C    | Measures thermal comfort         |
| Humidity    | %     | Indicates moisture levels        |
| CO          | ppm   | Toxic gas indicator              |
| TVOC        | ppb   | Volatile organic compounds       |
| PM10        | µg/m³ | Particulate matter concentration |
| Odor        | Index | Air freshness indicator          |
| AQI         | Index | Overall air quality score        |

---

# Data Architecture

The system uses a **modern cloud analytics architecture** to ingest, process, and analyze IoT sensor data.

Pipeline Flow:

1. IoT sensors collect indoor air quality readings
2. Raw sensor data is stored in **AWS S3**
3. **AWS Lambda** performs data transformation and processing
4. Cleaned data is loaded into **Snowflake Data Warehouse**
5. **Power BI** connects to Snowflake for analytics and dashboard visualization

This architecture enables:

* scalable data ingestion
* reliable cloud storage
* efficient data transformation
* real-time analytical insights

---

# Dashboard Features

The Power BI dashboard provides multiple analytical views.

### Executive Overview

Provides a high-level snapshot of indoor air quality conditions.

Features:

* KPI cards for key parameters
* color-coded thresholds
* global filters for time and location

---

### Air Quality Insights

Analyzes trends in environmental parameters over time.

Features:

* time-series visualizations
* daily, monthly, and quarterly aggregations
* min, max, and average values

---

### Location Performance

Compares air quality across different spaces.

Features:

* building-level analysis
* floor-level comparison
* zone and workspace insights

---

### Correlation Analysis

Helps identify relationships between environmental parameters.

Features:

* correlation matrix
* scatter plot analysis
* interactive filtering

---

### Sensor Activity Log

Provides granular monitoring of sensor readings.

Features:

* tabular sensor data view
* conditional formatting
* anomaly detection capability

---

# Technologies Used

| Category           | Tools              |
| ------------------ | ------------------ |
| Data Visualization | Power BI           |
| Data Modeling      | Star Schema Design |
| Data Warehouse     | Snowflake          |
| Cloud Storage      | AWS S3             |
| Data Processing    | AWS Lambda         |
| Analytics          | DAX, Power BI      |
| Version Control    | Git & GitHub       |

---

# Business Impact

This solution delivers multiple operational benefits:

* Improves occupant comfort and health
* Enables early detection of air quality risks
* Supports data-driven facility management
* Reduces manual monitoring efforts
* Provides leadership with real-time visibility into environmental conditions

---

# Project Structure

```
architecture/
dashboard/
data_model/
data/
sql/
report/
dashboard_images/
README.md
insights.md
```

---

# Future Enhancements

Potential improvements for the project include:

* predictive analytics for air quality forecasting
* automated alerts and notifications
* machine learning-based anomaly detection
* integration with HVAC control systems
* outdoor air quality integration

---

# Author

**Naveen Ponde**

Data Analytics & Business Intelligence Project

