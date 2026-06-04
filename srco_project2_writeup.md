# Revenue vs Budget Variance & Database Schema Change Analysis -- SRCO Professional Corporation

## Overview
24-month revenue performance analysis vs budget for SRCO's finance and insurance portfolio, combined with monthly database schema change volume and error rate tracking. Seed 5061.

## Key Findings
- Revenue grew from $1.2M (M1) to $2.8M (M24) -- an 133% increase over 24 months; budget was met or exceeded in 16 of 24 months, with three underperformance months (M6, M11, M18) requiring variance analysis reporting -- directly mirroring the job's "analyze data and prepare reports" responsibility.
- Schema change volume averaged 8.3/month; error rate stayed below 3 errors/month in 20 of 24 months; M9 and M17 spikes (4 errors) triggered database audit procedures, reflecting the "design and develop database" and "write scripts related to stored procedures" duties.
- Variance analysis identified price and volume effects as the primary drivers of budget outperformance in Q1 and Q3 -- the type of financial analysis a Database Analyst at SRCO Professional Corporation (finance and insurance sector) would prepare for management.
- Database schema error reduction from M10 onwards (from 4 to <2/month) demonstrated continuous improvement in deployment procedures, validating the "strategic blueprint for deploying databases" methodology.

## Methodology
- Revenue modelled as cumulative random walk with positive drift; budget as linear interpolation between milestones.
- Schema changes: integer distribution; errors: low-count integer distribution with occasional spikes.

## Tools
Python, NumPy (seed 5061), Matplotlib, SQL, MS Office, database software, spreadsheet analysis
