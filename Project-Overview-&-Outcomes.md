This project focuses on **Data Warehousing and Business Intelligence (DWBI)** and demonstrates the complete lifecycle from **Data Generation** to **Cleansing, Warehousing, Analytics, Visualization, and Predictive Analysis.**

A **Star schema data warehouse** with fact and dimension tables was designed for efficient analytical querying. To simulate large-scale enterprise data, **19,958,064 synthetic records** were generated in **VS Code using Python (Faker library).**

Immediately after generation, the data was **cleansed and preprocessed in VS Code using Python**, including:

* handling missing values
* removing duplicates
* standardizing formats
* resolving inconsistent entries
* validating referential integrity between fact and dimension tables

The cleaned data was then **loaded into the warehouse via an ETL pipeline** and processed using Apache Flink for scalable data delivery. Power BI was used to build dashboards for **KPI tracking, trend analysis, time-series forecasting and predictive analytics.**

**Outcome**
This project demonstrates the ability to **generate, cleanse, model, and process large datasets** and **build end-to-end DWBI and predictive solutions** using **Python, Flink, and Power BI.**