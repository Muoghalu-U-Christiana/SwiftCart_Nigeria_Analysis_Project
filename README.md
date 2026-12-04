# SwiftCart_Nigeria_Analysis_Project

# SwiftCart Nigeria: From Data to Decisions

A business analysis of 9,900 e-commerce orders (January to December 2025), built with **Python** for data cleaning and **Power BI** for analysis and reporting.

**TECH4Youth Data Analysis Cohort 1 | Capstone Project**

---

## Business Problem

SwiftCart Nigeria is a fictional e-commerce business. Management has noticed fluctuating sales, customer complaints about delivery delays, and rising returned and cancelled orders, but has no clear view of what drives them. This project investigates the order data to explain performance and recommend actions.

## Objectives

1. Measure sales performance over 2025.
2. Identify the top categories, locations and channels.
3. Understand customer purchasing and repeat behaviour.
4. Assess delivery performance, returns and cancellations.
5. Recommend practical, prioritised actions.

## Dataset

| Item | Detail |
|---|---|
| File | `SwiftCart_Nigeria_Raw_Orders_10000.csv` |
| Records | 10,000 raw orders, 9,900 after cleaning |
| Period | January to December 2025 |
| Fields | 18 (orders, customers, products, payments, channels, delivery) |
| Note | Synthetic data with deliberately introduced quality issues |

## Tools

- **Python** (pandas, NumPy, Matplotlib, Seaborn) to inspect, clean, validate and prepare the data
- **Power BI** (DAX, date table) to analyse and visualise the cleaned data
- **PowerPoint** to present findings

## Repository Structure

```
├── raw/            Original dataset (unchanged)
├── cleaned/        SwiftCart_Cleaned.csv, the analysis-ready dataset
├── notebook/       Python notebook: inspection, cleaning, validation
├── powerbi/        Power BI report (.pbix)
├── presentation/   Slide deck
├── images/         Dashboard screenshots
└── README.md
```

## Data Cleaning Summary

All work was done on a copy. The raw file was never modified.

| Issue | Rows | Treatment |
|---|---|---|
| Exact duplicate orders | 100 | Removed |
| 21 category spellings for 5 categories | Many | Standardised |
| Missing category | 59 | Recovered from product ID |
| Quantity entered as text ("two") | 29 | Recovered from order total |
| Unit price recorded as "not recorded" | 19 | Recovered from order total |
| Missing customer ID | 79 | Labelled Unknown, excluded from customer measures |
| Missing payment method / city | 118 / 79 | Labelled Unknown |
| Shipped orders with no delivery time | 188 | Flagged, not imputed |

**Key decisions**

- **Dates:** two formats (`YYYY-MM-DD` and `DD/MM/YYYY`) were parsed separately. A single day-first setting swapped day and month on thousands of rows.
- **Recovered values:** order total equals `quantity x unit_price x (1 - discount)` on every complete row, so missing quantities and prices were calculated from it. Replacing "two" with 2 would have been wrong on most of those rows.
- **Revenue definition:** net revenue counts **Delivered orders only**. Returned orders are treated as refunded.
- **Validation:** no duplicates, all dates in 2025, 5 categories, 6 states, and 0 mismatches between recorded and recalculated totals.

## Key Findings

| KPI | Value |
|---|---|
| Total orders | 9,900 |
| Net revenue | ₦1.07bn (gross order value ₦1.37bn) |
| Average order value | ₦138.53K |
| Unique customers | 2,362 |
| Repeat customer rate | 93.61% |
| Cancellation rate | 9.5% |
| Return rate | 8.6% |
| Late delivery rate | 44.4% (4.30 days actual vs 3.98 promised) |

- **Sales:** revenue peaked in July (₦102M), dipped in February (₦76M), and shows no year-end surge.
- **Concentration:** Electronics earns 38% of net revenue. Lagos and Abuja contribute about 50%.
- **Customers:** the customer base is loyal, so retention is not the main problem.
- **Delivery:** every state delivers slower than promised, so the issue is company-wide.
- **Returns:** late orders were returned 17.9% of the time, against 3.6% for on-time orders (about 5x). This is an association, not proven cause.
- **Lost value:** about 22% of order value (roughly ₦302M) was lost to cancelled, returned and pending orders.

## Recommendations

| Priority | Action |
|---|---|
| High | Review carriers and routes, and set delivery promises that can be met |
| High | Record cancellation and return reasons |
| Medium | Follow up the 386 pending orders |
| Medium | Reduce reliance on Electronics and plan year-end campaigns |
| Low | Capture customer ID, city and delivery time reliably |

## Dashboard Preview

![Executive Overview](images/executive_overview.png)
![Customer and Market](images/customer_market.png)
![Delivery and Returns](images/delivery_returns.png)

## How to Run

1. Clone the repository.
2. Install the Python libraries: `pip install pandas numpy matplotlib seaborn jupyter`
3. Open the notebook in `notebook/` and run it from top to bottom. It reads the raw file from `raw/` and writes the cleaned file to `cleaned/`.
4. Open the `.pbix` file in `powerbi/` with Power BI Desktop. If the data source path has changed, update it under **Transform data > Data source settings**.

## Limitations

- Synthetic data covering one year only.
- No cost or margin data, so no profit analysis.
- Reasons for cancellations and returns are not recorded.
- 79 orders have no customer ID and 188 shipped orders have no delivery time, so customer and delivery measures exclude them.
- Lateness is linked to returns, but the data cannot show cause.

## Author

**Muoghalu Ukamaka C.**
TECH4Youth Data Analysis Cohort 1
