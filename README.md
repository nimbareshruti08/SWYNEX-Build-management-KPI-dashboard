# SWYNEX Technologies — Task 03: Build Management KPI Dashboard

## Overview
An interactive retail profitability KPI dashboard built for **Swynex Technologies Data Analyst Internship (Curriculum V2 / Task 03)** using a synthetic 525-row retail sales dataset (`retail-sales-raw.csv`).

The dashboard provides **Month** and **Region** filters, a **Reset Filters** control, four core KPI cards, a monthly trend line chart, category profitability comparison, regional sales comparison, and a zero-denominator no-data state—fully reconciled against **Task 02** totals.

## Deliverables
| File | Description |
| :--- | :--- |
| `retail-sales-raw.csv` | Original synthetic input dataset (525 rows, 8 columns). |
| `management-kpi-dashboard.html` | Standalone interactive HTML/Chart.js dashboard (opens directly in any browser). |
| `dashboard-validation-completed.xlsx` | Completed validation workbook (`Template`, `Subset_Reconciliation`, and `Validation` tabs). |
| `validation-results-task03.csv` | Formal validation log covering normal, empty/no-data, and constraint-violation cases. |
| `README.md` | Project documentation, KPI definitions, reconciliation, and reproduction steps. |

## Data Cleaning & KPI Definitions
* **Source rows:** 525 raw records (`retail-sales-raw.csv`)
* **Task 01 cleaning applied:** Removed 25 exact duplicates (`keep="first"`), quarantined 17 records with invalid dates or missing `unit_price`, leaving **483 valid clean transactions** (444 non-returned, 39 returned).
* **Date range:** January 2026 – May 2026 | **Currency / Units:** USD ($), transaction counts.
* **Net sales** = $\sum(\text{quantity} \times \text{unit\_price})$ for valid non-returned rows (`returned = 0`)
* **Gross profit** = $\text{net sales} - \sum(\text{quantity} \times \text{unit\_cost})$ for the same rows
* **Gross margin %** = $\text{gross profit} / \text{net sales}$ (`N/A` if net sales is zero)
* **Return rate** = returned valid transactions / all valid transactions

## Overall KPI Totals (Reconciled to Task 02)
| Metric | Value |
| :--- | ---: |
| **Valid Transactions** | 483 (444 non-returned, 39 returned) |
| **Net Sales** | $699,180.00 |
| **Gross Profit** | $244,662.88 |
| **Gross Margin %** | 34.99% |
| **Return Rate** | 8.07% |

## Subset Reconciliation Summary
| Filter | Valid Tx | Expected Net Sales | Actual Net Sales | Difference | Status |
| :--- | ---: | ---: | ---: | ---: | :---: |
| All | 483 | 699,180.00 | 699,180.00 | 0.00 | PASS |
| North | 126 | 177,930.00 | 177,930.00 | 0.00 | PASS |
| South | 113 | 142,400.00 | 142,400.00 | 0.00 | PASS |
| East | 137 | 183,530.00 | 183,530.00 | 0.00 | PASS |
| West | 107 | 195,320.00 | 195,320.00 | 0.00 | PASS |
| North \| 2026-03 | 34 | 57,480.00 | 57,480.00 | 0.00 | PASS |

## Validation Summary (`T01`–`T03`)
* **T01 — Normal input (All & Reset Filters):** PASS — Matches Task 02 totals exactly (`$699,180.00` net sales, `$244,662.88` gross profit, `34.99%` margin, `8.07%` return rate) and `North` filter (`$177,930.00`, diff `0.00`).
* **T02 — Missing or empty input (No-data state):** PASS — Zero-row subset displays `0.00` sales/profit, `N/A` for margin and return rate, and a no-data banner without `ZeroDivisionError`.
* **T03 — Constraint violation (Negative quantity):** PASS — Injected `quantity = -5` raises `ValueError` and blocks aggregation.

## How to Reproduce
1. Clone or download this repository.
2. Open `management-kpi-dashboard.html` in any modern web browser.
3. Use the **Month** and **Region** dropdowns to inspect filtered slices, then click **Reset Filters** to verify return to the full 483-row baseline.
4. Review `dashboard-validation-completed.xlsx` and `validation-results-task03.csv` for full audit evidence.

## Assumptions & Limitations
* Synthetic practice dataset only; no real customer or production credentials are included.
* Currency is displayed in USD ($) for reporting consistency.
* Returned orders (`returned = 1`) are excluded from net sales and cost calculations per Task 01–03 guidelines.
