# Vehicle Insurance Fraud Analysis
## This project provide an analysis into fraudulent claims in a insurance company


## Table of Content
- [Objective](#objective)
- [Problem solved](#problem-solved)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Approach](#approach)
- [Data Limitation](#data-limitation)
- [Data Source](#data-source)
- [Tools](#tools)


## Objective
The objective of this report was to analyse fraudulent claims and uncover hidden patterns that indicate fraudulent activities. The analysis focuses on identifying which factors such as marital status, vehicle price, car brand, percentage of active claimant, policyholder's age etc are mostly associated with fraudulent claims, helping insurance companies detect and prevent false claims. Most importantly, the company want to know how many fraud cases have been recorded.

## Problem solved
- The insurance company fraud rate stood at 5.99%
- More than half of the policyholders are active claimant (71.78%)

## Key Findings
- 36.73% of policyholders are first time claimants 
- A significant percentage (98.27%) of Accident cases were never reported to the police but claims were made
- low price vehicle are mostly claimed.
- Pontiac is the most claimed vehicle brand with 24.67% fraudulent claims.
- 69.16 Policyholders who made fraudulent claims are young adults

## Recommendations
- Route Collision and All Perils claims through deeper review and keep Liability claims on a faster, lighter process
- Introduce stricter valuation and condition checks for older vehicles, where claim values are harder to verify
- Put the top 7 most claim vehicle on a regular watch list, and set up brand-level reports to catch unusual claim patterns early.
- Request a police report, or documented evidence of why none exists, before settling Collision and All Perils claims above a set value.

## Approach
- The first step was to clean the dataset. Surprisingly, the data came clean. The next step, was to create additional columns such as vehicle price column to identify low price, high price, and medium price vehicle. Active claimants column to identify how many policyholders have made claim in the past. 
- For the metrics, I displayed total number of policyholders, total claims, active claimants, and fraud rate.
- To compare categories, I used a bar/column chart, arranged the categories from smallest to largest and largest to smallest. I used the IF function to display the bar/column with the highest value giving it separate colour to attract the readers attention.
- For the funnel chart, I created individual bar in the PivotTable area.
- For the heatmap, I reference the data in the PivotTable, used conditional formatting to highlight the highest and lowest values by using a 2-colour scale.

## Data Limitation
- The dataset had no data dictionary, making analysis a bit challenging 
- The dataset had no claim amount, making it difficult to identify how much the company had lost to fraud.

## Data Source:
- The data was downloaded from Kaggle

## Tools
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
