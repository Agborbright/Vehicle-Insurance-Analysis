# Vehicle Insurance Fraud Analysis
## This project provide an analysis into fraudulent claims in XYZ insurance company


## Table of Content
- [Data Summary](#data-summary)
- [Data Source](#data-source)
- [Tools](#tools)
- [Objective](#objective)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Data Limitation](#data-limitation)
- [Approach](#approach)


## Data Summary
The dataset came in a structured format (CSV) with 15,420 rows and more than 29 columns. Some main columns includes age of policy holder, police reported filed, witness present, vehicle price, number of past claims etc. The insurance dataset was downloaded from Kaggle.


## Data Source:
The data was downloaded from Kaggle


## Tools
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)


## Objective
The objective of this report was to analyse fraudulent claims and uncover hidden patterns that indicate fraudulent activities. The analysis focuses on identifying which factors such as marital status, vehicle price, driver age, car brand, vehicle age etc are mostly associated with fraudulent claims, helping insurance companies detect and prevent false claims. Most importantly, the company want to know how many fraud cases have been recorded, total deductible amount and how many supplemental claims.


## Problem solved
- The isurance company had a total of 923 fraudulent claims
- The insurance company saw $379,100 deductible
- Policyholders made 1,973+ supplemental claims


## Key Findings
- 920 Accident cases had no witnesses present at the scene of the incident
- 907 Accident cases were never reported to the police by either the drivers or the Policyholders.
- 939 Fraudulent claims were made by married couples. Married men accounted for 576 of the fraudulent claims.
- Pontiac is the most claimed vehicle brand with 213 fraudulent claims.
- 360 Policyholders who made fraudulent claims were between the ages of 31-35
- 68 Policyholders have previously made more than four fraudulent claims
- 189 Policyholders claimed vehicle worth more than $69,000 with two claimants aged 18 - 20.


## Recommendations
-  Route Collision and All Perils claims through deeper review and keep Liability claims on a faster, lighter process
-  <img width="682" height="32" alt="image" src="https://github.com/user-attachments/assets/d99ec7d2-e993-4aea-9bcf-9f4944ca8c8c" />

- Introduce stricter valuation and condition checks for older vehicles, where claim values are harder to verify
- <img width="652" height="32" alt="image" src="https://github.com/user-attachments/assets/27e22523-9dc0-4cb4-aee8-02e045ab3325" />

- Put these brands on a regular watch list, and set up brand-level reports to catch unusual claim patterns early.
- <img width="665" height="32" alt="image" src="https://github.com/user-attachments/assets/c9a81b02-dc74-4273-8a18-283f8c7aae7f" />

- Request a police report, or documented evidence of why none exists, before settling Collision and All Perils claims above a set value.

<img width="802" height="32" alt="image" src="https://github.com/user-attachments/assets/cb25e49a-d9e4-4cec-8bfd-410d060cfd7f" />

- Provide additional fraud detection training for internal agents and randomly check their decisions.


## Data Limitation
The dataset had no data dictionary, making analysis a bit challenging 


## Approach
The dataset was imported into MySQL for cleaning. To ensure quick data refresh, some redundant columns were dropped. After the cleaning process, an ETL was performed.  loaded the data directly into Power BI using the ODBC in the get data tool.
In Power BI, data transformation was carried out to ensure data is in it right format. Data modeling was created for faster data refresh.
