# Executive Sales Dashboard — Part 4: Tableau Dashboard & Data Storytelling

## Business Problem Summary

A retail leadership team needs a single executive dashboard to monitor sales performance, profitability, customer segment behaviour, category performance, shipping performance, discount impact, and return patterns — in order to identify business risks and opportunities and support data-driven decisions.

## Dataset Description

**File:** `data/dashboard_sales_data.xlsx`
**Rows:** 4,200 orders | **Columns:** 20 | **Period covered:** January 2024 – December 2025

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| order_date | Date order was placed |
| ship_date | Date order was shipped |
| customer_id | Customer identifier |
| customer_segment | Consumer, Corporate, or Home Office |
| region | Business region (North, South, East, West) |
| state | State |
| city | City |
| category | Product category (Furniture, Office Supplies, Technology) |
| sub_category | Product sub-category (13 total) |
| product_name | Product name |
| ship_mode | Shipping mode (Standard Class, Second Class, First Class, Same Day) |
| sales | Sales amount (₹) |
| quantity | Units sold |
| discount | Discount as a decimal (0–0.35) |
| profit | Profit amount (₹) |
| return_flag | 1 if the order was returned, else 0 |
| delivery_days | Difference between order date and ship date |
| customer_rating | Customer rating, 1–5 |
| campaign_channel | Acquisition/campaign channel (Organic, Paid, Social, Email, Referral) |

The workbook also includes a `data_dictionary` sheet describing every column, used as the source of the table above.

## Tableau Workbook Description

**File:** `tableau/executive_dashboard.twbx`

A packaged Tableau workbook containing:
- 7 individual analysis sheets (one per required view: sales trend, regional performance, category profitability, customer segment, shipping performance, discount vs profit, return analysis)
- 5 calculated fields (detailed below)
- 1 executive dashboard combining all views with KPI cards, filters, and an inter-chart filter action

## Calculated Fields Created

| Calculated Field | Formula | Purpose |
|---|---|---|
| **Profit Margin %** | `SUM([profit]) / SUM([sales])` | Profitability efficiency, independent of order size |
| **Cost** | `[sales] - [profit]` | Implied cost of goods/operations per order |
| **Average Order Value (AOV)** | `SUM([sales]) / COUNTD([order_id])` | Typical order size, for comparing segments/regions fairly |
| **Return Rate %** | `SUM([return_flag]) / COUNTD([order_id])` | Share of orders returned, the standard return-risk metric |
| **Shipping Delay Bucket** | `IF [delivery_days] <= 1 THEN "0-1 days (Fast)" ELSEIF [delivery_days] <= 3 THEN "2-3 days (Normal)" ELSEIF [delivery_days] <= 5 THEN "4-5 days (Slow)" ELSE "6+ days (Very Slow)" END` | Groups delivery time into readable bands for comparison against returns/ratings |

Full reasoning for each is in `outputs/business_insights.md`; exact build steps are documented inline in the workbook as sheet descriptions.

## Dashboard Components

- **KPI Cards (5):** Total Sales, Total Profit, Overall Profit Margin %, Overall Return Rate %, Average Delivery Days
- **Charts (7):** Sales trend (line), regional performance (map + bar), category/sub-category profitability (bar), customer segment comparison (highlight table), shipping performance (bar), discount vs profit (scatter), return analysis by category (bar)
- **Dashboard title:** "Executive Sales & Profitability Dashboard — FY2024-25"

## Filters and Interactions Used

- **Filters (4):** Region, Category, Customer Segment, Date Range (Year/Quarter)
- **Action filter (1):** Clicking a region on the map filters all other charts on the dashboard to that region (dashboard action: Filter, source = map sheet, target = all other sheets)

## Key Business Insights

Full detail with evidence is in `outputs/business_insights.md`. Headline findings:
- Technology drives ~84% of total profit at an 18%+ margin; Furniture earns under 7% margin on comparable sales.
- Discount level has a strong negative relationship with margin (correlation ≈ -0.60); discounts above ~30% are typically loss-making.
- 93% of all loss-making orders are in the Furniture category, and they carry roughly double the average discount of profitable orders.
- Home Office customers return products more often (5.67%) than Consumer (3.91%) or Corporate (4.00%) customers despite similar spend and satisfaction.

## Dashboard Story Summary

Full narrative is in `outputs/dashboard_story.md`. In short: the business is healthy and growing modestly (4.27% YoY sales growth), but nearly all of its loss exposure is concentrated in one fixable pattern — deep discounting on Furniture. Capping Furniture discounts is the single highest-leverage action available to leadership.

## Assumptions and Limitations

- `delivery_days` is treated as the days between order and ship date (per the data dictionary), used as a proxy for delivery/shipping speed since no separate delivery-confirmation date exists in the dataset.
- `return_flag` only indicates whether a return occurred — return *reason* is not captured, so root-cause analysis of returns (e.g., damage vs. sizing vs. quality) is recommended as a follow-up, not something this dashboard can answer directly.
- 24 `customer_rating` values and 24 `campaign_channel` values are missing (null) out of 4,200 rows (~0.6%); these are excluded automatically by Tableau's default aggregation and do not materially affect any headline metric.
- Currency is assumed to be Indian Rupees (₹) based on order value magnitudes and regional/state naming conventions in the dataset.
- The dataset spans exactly two calendar years (2024–2025); seasonal patterns described in the insights are observed only over this window and have not been validated against a longer history.

## Screenshots Included

| File | Shows |
|---|---|
| `screenshots/full_dashboard.png` | Complete executive dashboard |
| `screenshots/sales_trend_view.png` | Sales trend line chart |
| `screenshots/regional_performance_view.png` | Regional/state-level performance map and bar chart |
| `screenshots/category_profitability_view.png` | Category/sub-category profitability bar chart |
| `screenshots/filter_interaction_view.png` | Evidence of the region filter action affecting other charts |

## Repository Structure

```
part4_tableau_dashboard/
├── data/
│   └── dashboard_sales_data.xlsx
├── tableau/
│   └── executive_dashboard.twbx
├── outputs/
│   ├── dashboard_story.md
│   ├── business_insights.md
│   └── chart_selection_justification.md
├── screenshots/
│   ├── full_dashboard.png
│   ├── sales_trend_view.png
│   ├── regional_performance_view.png
│   ├── category_profitability_view.png
│   └── filter_interaction_view.png
└── README.md
```
