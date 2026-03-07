# 🌞 Solar & Wind Energy Production Dashboard

## 📊 Project Overview
This project analyzes **solar and wind energy production data** and presents the insights using an **interactive Excel dashboard**.

The aim of the project is to transform **raw renewable energy data** into meaningful insights that help identify:

- Energy production patterns
- Best production seasons
- Best production time of the day
- Differences between **solar and wind energy output**

---

# 🎯 Problem Statement

Renewable energy data often contains large time-series records that are difficult to interpret directly.

The challenge was to:
- Clean and structure the raw production data
- Identify **low production and peak production periods**
- Compare **solar vs wind performance**
- Present insights in a **clear visual dashboard**

---

# 📂 Dataset Overview

**Source:** Kaggle Renewable Energy Dataset  

**Data Type:** Solar and Wind energy production records

Dataset includes more than **50,000 rows**.

### Key Columns

- **Source** – Solar or Wind
- **Production** – Energy generated in kWh
- **Timestamp**
- **Hour**
- **Season**
- **DayName**

This dataset helps analyze **energy generation patterns across time**.

---

# 🧹 Data Cleaning

The dataset required cleaning before analysis.

### Handling Missing Values
The **Production column contained NULL values**.

These values were replaced using the **Mean Production Value**.

---

# ⚙️ Feature Engineering

To improve analysis, new columns were created.

### New Columns

**Hour**
- Extracted from timestamp
- Used to analyze peak production times

**HourBucket**
- Groups hours into:
  - Morning
  - Afternoon
  - Evening
  - Night

**Season**
- Months converted into seasons
  - Winter
  - Spring
  - Summer
  - Autumn

---

---

# 📈 Dashboard Features

The Excel dashboard includes:

### KPI Metrics
- Total Energy Production
- Average Production
- Average Solar Production
- Average Wind Production
- Maximum Production
- Minimum Production

### Visualizations

- Source wise energy production
- Season wise production comparison
- Hour bucket production analysis
- Day wise production trends

### Interactive Elements

- Source filter (Solar / Wind)
- Season filter
- Hour bucket filter

---

# 🔍 Key Insights

Some important findings from the analysis:

- **Total Energy Production:** ~16.7 million kWh
- **Average Daily Production:** ~2,792 kWh
- **Maximum Production:** 17,220 kWh
- **Minimum Production:** 0 kWh

### Energy Comparison
- Wind energy generates **much more power than solar overall**
- Average Wind Production ≈ **4,516 kWh**
- Average Solar Production ≈ **1,069 kWh**

### Seasonal Insights
- **Winter** has the highest total production
- **Summer** is the best season for solar energy

### Hourly Insights
- **Afternoon** has the highest production
- **Morning** has the lowest production

---

# 📊 Dashboard

The project includes an **interactive Excel dashboard** that allows users to explore production patterns across:

- Seasons
- Hours of the day
- Energy sources

---

# 💡 Conclusion

This project demonstrates how **data cleaning, feature engineering, and visualization** can turn raw renewable energy data into meaningful insights.

The analysis shows that:

- **Wind energy contributes significantly more than solar**
- **Season and time strongly influence energy generation**
- Interactive dashboards help decision makers understand energy trends quickly

---

# 🛠 Tools Used

- Microsoft Excel
- Pivot Tables
- Pivot Charts
- Slicers
- Data Cleaning Techniques
- Feature Engineering

---
# 📊 Dashboard Preview

## Main Dashboard
![Solar Wind Dashboard](https://github.com/SANA956792/Wind-and-Solar-Energy-Production-Analysis/blob/main/solar%20and%20wind/Screenshot%202026-02-11%20113608.png)

## Hourly Production Analysis
![Hourly Production](https://github.com/SANA956792/Wind-and-Solar-Energy-Production-Analysis/blob/main/solar%20and%20wind/Screenshot%202026-02-11%20114854.png)

# 👩‍💻 Author

**Sana Sherin**

Solar & Wind Energy Production Dashboard Project
