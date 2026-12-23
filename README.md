# Call Center Performance Dashboard | Tableau

## Disclaimer / Data Transparency

- This project uses synthetic, made-up data for portfolio and learning purposes only.
- The data was generated with AI assistance and Excel RAND / RANDBETWEEN functionality to simulate realistic call center data. It does not contain real company, client, customer, or employee data and does not represent the performance of any actual organization.

## Project Overview

This project showcases an interactive Tableau dashboard
designed to monitor and analyze call center operational
performance.

The dashboard provides visibility into call volumes,
service level performance, and abandonment trends.

It enables users to analyze performance across different
queues and reporting periods.

## Dashboard Preview

<img width="975" height="961" alt="image" src="https://github.com/user-attachments/assets/cb5a261e-fbc9-4a55-876e-93fc752550ad" />

## Key Performance Indicators

The dashboard monitors five key operational metrics:

- Service Level (%)
- Calls Offered
- Calls Handled
- Abandoned Calls
- Abandon Rate (%)

## Dashboard Features

### 1. KPI Summary

Provides an overview of call center performance using
five KPI cards.

### 2. Daily Service Level Trend

Visualizes daily Service Level performance against
an initial target of 85%.

The target serves as a benchmark for identifying
periods of underperformance.

### 3. Daily Call Volume Trend

Compares Calls Offered and Calls Handled to
identify changes in incoming workload and
call handling performance.

### 4. Abandoned Calls and Abandon Rate

Uses a dual-axis combination chart to visualize:

- Daily abandoned call volume
- Daily abandonment percentage

### 5. Interactive Filters

Users can analyze operational performance by:

- Date Range
- Queue

Filters are applied across the dashboard to
maintain consistent reporting.

## Data Model

The Tableau data model includes dimension
and fact tables.

### Dimension Tables

- Dim_Date
- Dim_Queue
- Dim_Agent

### Fact Tables

- Fact_Queue_Performance
- Fact_Agent_Performance

The model supports operational performance
analysis across different reporting dimensions.

## Key Calculations

### Abandon Rate

Abandon Rate = Abandoned Calls / Calls Offered

### Service Level

Service Level is calculated using the
service level numerator and denominator
defined in the reporting model.

Calculations are aggregated to support
reporting across selected dates and queues.

## Data Validation

Data accuracy was a key consideration during development.

Tableau calculations were compared against
Excel-based manual calculations to verify
reporting consistency.

Validation included:

- Calls Offered
- Calls Handled
- Abandoned Calls
- Abandon Rate
- Service Level

Additional checks were performed to confirm
that dashboard filters correctly update
the relevant KPIs and visualizations.

## Tools and Technologies

- Tableau
- Microsoft Excel
- Calculated Fields
- Dimensional Data Modeling
- Data Visualization
- Data Validation

## Skills Demonstrated

- Business Intelligence Dashboard Development
- Data Modeling
- KPI Development
- Data Analysis
- Interactive Dashboard Design
- Data Accuracy and Validation
- Operational Reporting
- Data Storytelling

## Future Enhancements

Potential improvements include:

- Workforce Performance Dashboard
- Average Handle Time Analysis
- Occupancy Analysis
- Schedule Adherence Analysis
- Additional Performance Benchmarking

## Project Purpose

This project was developed as part of my
Business Intelligence portfolio to demonstrate
my experience in operational reporting,
data analysis, dashboard development,
and data validation.
