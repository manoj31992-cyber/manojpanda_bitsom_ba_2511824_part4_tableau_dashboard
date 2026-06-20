# Chart Selection Justification

This document explains the reasoning behind every major chart in the executive dashboard.

---

## 1. Sales Trend View — Line Chart

- **Question it answers:** How are sales and profit changing month over month?
- **Why this chart type:** A line chart is the standard, correct choice for showing a continuous measure (sales/profit) over a continuous time dimension (month). It makes trend direction, seasonality, and turning points immediately visible — something a bar chart would clutter at 24 months of data.
- **Fields used:** X-axis = `ORDER_DATE` (continuous, by month). Y-axis = `SUM(sales)`, with `SUM(profit)` as a second line on a dual axis. Color = measure name (Sales vs Profit).
- **Design principle applied:** Consistency of color (Sales and Profit always use the same two colors throughout the whole dashboard) and minimal clutter (only two lines, no extra gridlines).
- **Mistake avoided:** Did not use a bar chart for 24 monthly points, which would have created unnecessary visual noise and made the trend harder to read.

## 2. Regional Performance View — Map + Bar Chart

- **Question it answers:** Which regions and states generate the most sales/profit, and where is margin strongest or weakest?
- **Why this chart type:** A filled map gives leadership an instant geographic read (important for a pan-India retail business), while a supporting bar chart ranks regions precisely — maps are good for "where" but weak for precise ranking, so the two are paired.
- **Fields used:** Map: Geographic role on `STATE`, color = `SUM(profit)`. Bar chart: `REGION` on rows, `SUM(sales)` on columns, sorted descending, color = `region` (consistent across dashboard).
- **Design principle applied:** Correct chart selection for the business question (geography needs a map; ranking needs a sorted bar) and appropriate sorting (bars sorted largest to smallest, not alphabetically).
- **Mistake avoided:** Did not rely on the map alone, since color-shaded maps are notoriously hard to compare precisely between similarly-shaded states — the bar chart fixes that gap.

## 3. Category Profitability View — Bar Chart (with Sub-Category drill)

- **Question it answers:** Which categories and sub-categories drive profit, and which drag it down?
- **Why this chart type:** A horizontal bar chart sorted by profit is the clearest way to compare a small number of discrete categories (3 categories, 13 sub-categories) — better than a treemap here because the audience needs to read exact relative size, not just "bigger vs smaller."
- **Fields used:** Rows = `CATEGORY` then `SUB_CATEGORY` (drill hierarchy). Columns = `SUM(profit)`. Color = `Profit Margin %` calculated field (so low-margin bars are visually flagged even if their absolute profit looks fine).
- **Design principle applied:** Clear hierarchy (category → sub-category drill-down) and avoidance of misleading scale (axis starts at zero, not truncated).
- **Mistake avoided:** Did not use a pie chart, since comparing 13 sub-categories by angle is very difficult to read accurately; a sorted bar chart is far clearer.

## 4. Customer Segment View — Highlight Table / Bar Chart

- **Question it answers:** How do Consumer, Corporate, and Home Office segments compare on sales, margin, and return rate?
- **Why this chart type:** With only 3 segments and 3–4 metrics to compare at once, a highlight table (color-coded grid) lets leadership scan every metric for every segment in one glance, without needing multiple separate charts.
- **Fields used:** Rows = `CUSTOMER_SEGMENT`. Columns = `SUM(sales)`, `Profit Margin %`, `Return Rate %`, `AVG(customer_rating)`. Color = value intensity per column (sequential color scale).
- **Design principle applied:** Minimal clutter (one table replaces what would otherwise be 3–4 separate bar charts) and clear labels (every cell shows its number, not just color).
- **Mistake avoided:** Avoided using 3D or stacked bar charts, which would make the return-rate difference between segments harder to spot than a simple color-graded table.

## 5. Shipping Performance View — Bar Chart

- **Question it answers:** Which shipping mode is used most, and does shipping speed relate to returns or ratings?
- **Why this chart type:** A bar chart comparing `ship_mode` against both `delivery_days` and `return_rate%` (as a dual-axis or side-by-side pair) directly answers a comparison-across-categories question, which bar charts are built for.
- **Fields used:** Rows = `SHIP_MODE`. Columns = `AVG(delivery_days)` and `Return Rate %`. Color = `ship_mode` (consistent palette).
- **Design principle applied:** Readable titles and direct labeling (values labeled on bars rather than relying only on axis reading) so leadership doesn't need to estimate.
- **Mistake avoided:** Did not assume "slower shipping = more returns" and force a misleading trend line; the bar comparison honestly shows that First Class (fast) still has the highest return rate, avoiding a false narrative.

## 6. Discount vs Profit View — Scatter Plot

- **Question it answers:** How does discount level relate to profit (and where does discounting stop being profitable)?
- **Why this chart type:** A scatter plot is the correct chart for showing the relationship between two continuous numeric variables (discount % and profit) at the order level — this is exactly the textbook use case for a scatter plot, and no other chart type shows this relationship as honestly.
- **Fields used:** X-axis = `discount`. Y-axis = `profit`. Color = `category` (to show Furniture's cluster of negative-profit, high-discount points). A reference line at `profit = 0` marks the breakeven point.
- **Design principle applied:** Focus on business interpretation — the zero-profit reference line turns a raw scatter into an instantly actionable "danger zone" visual.
- **Mistake avoided:** Did not bucket discount into a bar chart for this view (that is done separately in the calculated-field summary), since bucketing here would hide the real breakeven point that the scatter plot reveals naturally.

## 7. Return Analysis View — Bar Chart

- **Question it answers:** Which category, segment, or region has the highest return risk?
- **Why this chart type:** A sorted horizontal bar chart of return rate by category (with segment/region as filter/color options) is the clearest way to rank return risk across a small number of groups.
- **Fields used:** Rows = `CATEGORY`. Columns = `Return Rate %` (calculated field). Color = return rate value (sequential red scale, darker = riskier) to visually flag Furniture immediately.
- **Design principle applied:** Consistent color usage (red reserved specifically for risk/return metrics throughout the dashboard, not used for anything else) so leadership learns the color code once and reuses it.
- **Mistake avoided:** Did not show raw return *counts* alone, since Office Supplies has more orders than Furniture but fewer returns — using the *rate* instead of the *count* avoids a misleading "Office Supplies looks risky" conclusion caused purely by higher volume.

## 8. KPI Summary Cards

- **Question it answers:** What are the headline numbers leadership needs before looking at any chart?
- **Why this format:** Big single-number KPI cards (Total Sales, Total Profit, Overall Margin%, Return Rate%, Avg Delivery Days) are the standard executive-dashboard convention — they anchor the viewer before they explore detail charts.
- **Fields used:** `SUM(sales)`, `SUM(profit)`, `Profit Margin %`, `Return Rate %`, `AVG(delivery_days)`.
- **Design principle applied:** Clear hierarchy — KPIs sit at the top of the dashboard, above all detail charts, so the eye naturally reads summary before detail.
- **Mistake avoided:** Did not include more than 4–5 KPIs, since too many big numbers at the top would compete for attention and dilute the "headline" effect.
