# SmartStream Technologies – Power BI Analytics Dashboard

## Project Overview
A four-page Microsoft Power BI dashboard that analyzes revenue, costs, reconciliation performance, support tickets and workforce data for a reconciliation and data management software company.

The scenario is based on SmartStream Technologies. All data is synthetic, and the project was built to practise data analytics and business intelligence skills.

## Dashboard Pages

| Page | What it covers |
|---|---|
| Executive Overview | Revenue, gross profit, clients, contract value, transaction value, SLA and operations health |
| Finance & Revenue | Revenue and expense trends, gross margin, payment status and outstanding payments |
| Operations | Reconciliation runs, match rate, settlement rate and exceptions |
| Support & HR | Support tickets, resolution time and employee distribution |

## Dataset
Synthetic, India-focused data with amounts reported in INR. About **4.63 lakh rows** across 10 data tables, plus a date table.

| Table | Rows |
|---|---:|
| transactions | 320,000 |
| reconciliation_runs | 70,000 |
| reconciliation_exceptions | 30,000 |
| accounts | 15,000 |
| billing_records | 12,000 |
| support_tickets | 8,000 |
| client_contracts | 5,000 |
| clients | 2,200 |
| employees | 1,200 |
| services | 8 |

Billing data covers June 2019 to August 2026. Client and employee records are fictional.

## Data Model
- Clients → Contracts → Billing records
- Clients → Accounts → Transactions and Reconciliation runs
- Reconciliation runs → Exceptions
- Clients, Services and Employees → Support tickets
- Services → Contracts and Reconciliation runs
- A date table for time-based analysis

## Tools and Techniques
- **Power Query:** CSV import, header promotion and data types
- **DAX:** KPIs, ratios and time intelligence
- **Data modeling:** related tables with one-to-many relationships
- **Report design:** KPI cards, charts, slicers, page navigation and reset-filter bookmarks

## Project Files
- `.pbix` – Power BI dashboard
- `Screenshots/` – dashboard page previews

## Disclaimer
This project uses synthetic data for educational and portfolio purposes. It is not affiliated with or endorsed by SmartStream Technologies.
