🌍 Global Climate Economic Impact Analysis – Power BI Project
---------------------------------------------------------------------

📌 Project Overview
----------------------

This project analyzes the economic and human impact of global climate disasters from 2010 to 2025 using Power BI. The dashboard provides country-wise, year-wise, and disaster-type-wise insights to understand how climate events affect economies and populations.

📊 Key Features
-------------------

Analysis of 51 countries

12 major disaster types

6.09K+ Total Global Economic Impact

14K+ Deaths and 123K+ Injuries recorded

Top 5 countries with highest economic impact identified

Year-wise trend analysis

Country-level deep dive dashboards

🛠 Tools & Technologies
---------------------

Power BI

Power Query (Data Cleaning & Transformation)

DAX (Measures & Calculations)

CSV Dataset (Kaggle Source)

🧹 Data Preparation (Power Query)
----------------------------------------------

Imported dataset from Kaggle (CSV format) into Power BI

Removed 2,418 duplicate rows

Dropped non-informative columns:

international_aid_million_usd (contained only zero values)

total_casualties (total death + total injuries)

response_time_hours (it was not required for this project’s analysis)

aid_percentage (contained only zero values)

latitude (since analysis was done at country level)

longitude (since analysis was done at country level)

month (incorrect original values)

year (incorrect original values)

Renamed column:

event_type → disaster_type

Corrected data types (Date, Whole Number, Decimal)

Optimized data model for better performance and clarity

📈 Data Modeling & DAX Calculations
------------------------------------------

🔹 Calculated Columns

Created Month column using FORMAT()

Created Year column using FORMAT()

🔹 Calculated Table

Created Top 5 Countries table based on highest economic impact using FILTER logic

🔹 Measures Created

Total Economic Impact → SUM()

Total Disaster → DISTINCTCOUNT()

Total Countries → DISTINCTCOUNT()

Total Deaths → SUM()

Total Injuries → SUM()

Affected Population → SUM()

These measures were used to build KPI cards, trend charts, disaster-type comparisons, and country-level dashboards.

🎯 Objective
---------------------------

To analyze the relationship between climate disasters and economic losses and support data-driven decision-making for climate risk assessment and sustainable planning.
