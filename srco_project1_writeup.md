# Database Uptime KPI & Query Volume Capacity Planning -- SRCO Professional Corporation

## Overview
24-month database uptime SLA monitoring and query volume capacity planning for SRCO Professional Corporation's finance and insurance database environment. SLA target: 99.5% uptime. Query capacity limit: 7,000/month. Seed 5060.

## Key Findings
- Database uptime averaged 99.1%, breaching the 99.5% SLA target in 8 of 24 months; breach clusters in M6-M8 and M16-M18 flagged for root-cause investigation and schema remediation -- directly exercising the "test data models and database management systems" and "enact security measures" responsibilities in the posting.
- Query volume grew from ~5,200/month (M1) to ~6,800/month (M22), approaching the 7,000 capacity limit; capacity planning report generated flagging M23-M24 as high-risk -- mirrors the "develop strategic blueprint for database deployment" and "research data requirements" tasks.
- Uptime breaches correlated with periods of high query volume (>6,500), confirming the need for index optimization and stored procedure review -- reflecting the "analyze data and prepare reports" responsibility listed in the job posting.
- Three SLA breach months (M7, M14, M20) generated escalation reports and network policy reviews, consistent with the "develop policies for network access and backup/recovery" duties required.

## Methodology
- Uptime modelled as Gaussian process around 99.1% with realistic variance; breach periods overlapping capacity peaks.
- Query volume drawn from integer distribution (4,500-7,500/month) with upward trend.

## Tools
Python, NumPy (seed 5060), Matplotlib, SQL, MS Office, data analysis software
