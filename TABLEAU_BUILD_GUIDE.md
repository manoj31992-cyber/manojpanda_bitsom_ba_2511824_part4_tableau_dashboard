# Tableau Build Guide — Follow This Step by Step

This is YOUR action checklist. Everything else (data, write-ups, folder structure) is already done.
Total time: roughly 45–75 minutes if you go slowly. Take a screenshot after each "📸" marker — don't wait till the end.

---

## STEP 0 — Install Tableau Public (10 min, one-time)

1. Go to **https://public.tableau.com/en-us/s/download**
2. Enter your name and email, click **Download the App**
3. Run the installer, click through (Next → Next → Install)
4. Open Tableau Public once installed, create a free account if asked (just an email + password)

---

## STEP 1 — Connect to the Data

1. Open Tableau Public
2. Under "Connect" on the left, click **Microsoft Excel**
3. Browse to and select `data/dashboard_sales_data.xlsx` (the file I already placed for you)
4. On the next screen, drag the **`dashboard_sales_data`** sheet into the canvas area (NOT the `data_dictionary` sheet — that's just notes, not data)
5. Click the tab at the bottom that says **Sheet 1** to start building

**Quick check before moving on:** at the top of the data pane (left side), Tableau auto-detects field types. Confirm:
   - `order_date` and `ship_date` have a calendar icon (date)
   - `sales`, `profit`, `quantity`, `discount`, `delivery_days`, `customer_rating` have a `#` icon (number)
   - Everything else (`region`, `category`, etc.) has an "Abc" icon (text)

   If anything looks wrong (e.g. `discount` shows as text), right-click the field name in the left pane → **Change Data Type** → fix it.

---

## STEP 2 — Create the 5 Calculated Fields

Right-click in the empty space at the bottom of the **Data pane** (left side) → **Create Calculated Field** for each one below. Copy-paste the formula exactly, then click OK.

**Field 1: Profit Margin %**
```
SUM([profit]) / SUM([sales])
```
After creating it, right-click the new field in the Data pane → **Default Properties → Number Format** → choose Percentage, 2 decimal places.

**Field 2: Cost**
```
[sales] - [profit]
```

**Field 3: Average Order Value (AOV)**
```
SUM([sales]) / COUNTD([order_id])
```

**Field 4: Return Rate %**
```
SUM([return_flag]) / COUNTD([order_id])
```
Set this one to Percentage format too (same steps as Field 1).

**Field 5: Shipping Delay Bucket**
```
IF [delivery_days] <= 1 THEN "0-1 days (Fast)"
ELSEIF [delivery_days] <= 3 THEN "2-3 days (Normal)"
ELSEIF [delivery_days] <= 5 THEN "4-5 days (Slow)"
ELSE "6+ days (Very Slow)"
END
```

You now have 5 calculated fields. They'll appear in the Data pane with a small equals-sign (=) icon.

---

## STEP 3 — Build Each Sheet (one tab per chart)

For each chart below: right-click the sheet tab at the bottom → **Rename** to the name given, then build it.

### Sheet: "Sales Trend"
1. Drag `order_date` to **Columns**. Right-click the green pill it creates → make sure it says **Month** (not Year), and it should be continuous (green, not blue).
2. Drag `sales` to **Rows**
3. Drag `profit` and drop it on the chart area until you see a small highlighted target showing **"Dual Axis"** — drop it there
4. Right-click the right-hand axis → **Synchronize Axis** (optional, makes both lines comparable)
5. Click the "Show Me" panel (top right) and confirm it's a **line chart** for both
6. 📸 Not a required screenshot on its own, but you'll need this for `sales_trend_view.png` later.

### Sheet: "Regional Performance"
1. Drag `state` to the canvas — Tableau auto-creates a map if it recognizes Indian state names. If it shows "unknown" markers, right-click the unrecognized ones → **Edit Locations** → set Country to India.
2. Drag `profit` to **Color**
3. Below or beside the map, build a second view: drag `region` to **Rows**, `sales` to **Columns**, click the sort icon (small bars icon above the axis) to sort descending
4. Drag `region` to **Color** on the bar chart too, for consistency

### Sheet: "Category Profitability"
1. Drag `category` to **Rows**, then drag `sub_category` and drop it just to the right of `category` (still in Rows) to create the drill hierarchy
2. Drag `profit` to **Columns**
3. Drag `Profit Margin %` (your calculated field) to **Color**
4. Click the sort icon above the Columns axis to sort bars descending by profit

### Sheet: "Customer Segment"
1. Drag `customer_segment` to **Rows**
2. Drag `sales`, `Profit Margin %`, `Return Rate %`, and `customer_rating` (set to Average — right-click the pill → Measure → Average) all into **Text/Columns** one at a time — Tableau will build a table
3. Click "Show Me" → choose **Highlight Table** to add the color-coded grid look
4. Drag `Return Rate %` to **Color** as well, so the riskiest segment is visually flagged

### Sheet: "Shipping Performance"
1. Drag `ship_mode` to **Rows**
2. Drag `delivery_days` (set to Average) to **Columns**
3. Drag `Return Rate %` and drop it to create a second axis (Dual Axis, same trick as Step 3's Sales Trend sheet)
4. Drag `ship_mode` to **Color**

### Sheet: "Discount vs Profit"
1. Drag `discount` to **Columns**
2. Drag `profit` to **Rows**
3. Make sure "Show Me" has selected **scatter plot** (it should auto-detect this)
4. Drag `category` to **Color**
5. Right-click the chart background → **Annotate → Line...** or use **Analytics pane (left side, next to Data) → drag "Reference Line" onto the chart** → set value to 0 on the Profit axis, label it "Breakeven"

### Sheet: "Return Analysis"
1. Drag `category` to **Rows**
2. Drag `Return Rate %` to **Columns**
3. Drag `Return Rate %` to **Color** too (use a red color scheme: click the color legend → Edit Colors → choose "Red" palette)
4. Sort descending

---

## STEP 4 — Build the Executive Dashboard

1. Click the **New Dashboard** icon at the bottom (next to the sheet tabs) — looks like a small grid icon
2. Set dashboard size: top left dropdown → choose **Automatic** or a fixed size like 1366×768
3. Double-click the title area at top, type: **Executive Sales & Profitability Dashboard — FY2024-25**
4. From the left panel, drag each of your 7 sheets onto the dashboard canvas one at a time, arranging them in a grid (drag the edges to resize)
5. **Add KPI cards:** Create one more new sheet, name it "KPI Sales". Drag `sales` to the Text shelf (Marks card), and use **Show Me → Text Table**, then make the font huge (Format → Font, set to 36pt+) so it reads like a big number card. Repeat for Total Profit, Profit Margin %, Return Rate %, and Avg Delivery Days (5 small sheets total). Drag all 5 onto the top of the dashboard.
6. **Add filters:** Click on the Regional Performance sheet inside the dashboard once to select it → a small filter icon appears top-right of that sheet → click it → **Filters → region** → then right-click the resulting filter card → **Apply to Worksheets → All Using This Data Source**. Repeat for `category`, `customer_segment`, and `order_date`.
7. **Add the filter action:** Dashboard menu (top menu bar) → **Actions → Add Action → Filter**. Source sheet = your map (Regional Performance), Target sheets = all other sheets, Run action on = **Select**. Click OK.
8. Clean up: drag chart edges so nothing overlaps, make sure every chart has a visible title, and check colors are consistent (e.g., same color for "Sales" everywhere).

---

## STEP 5 — Take the 5 Required Screenshots

Use your normal screenshot tool (Windows: `Win+Shift+S`, Mac: `Cmd+Shift+4`). Save each one directly into the `screenshots/` folder I've already created, with these EXACT filenames:

| Take a screenshot of... | Save as |
|---|---|
| The whole dashboard, zoomed out so everything is visible | `full_dashboard.png` |
| Just the Sales Trend sheet (click its tab, screenshot that view) | `sales_trend_view.png` |
| Just the Regional Performance sheet/map | `regional_performance_view.png` |
| Just the Category Profitability sheet | `category_profitability_view.png` |
| The dashboard AFTER clicking one region on the map, showing other charts have filtered/changed | `filter_interaction_view.png` |

For the last one: click a region on your map inside the dashboard, wait for the other charts to visibly update, THEN take the screenshot — it needs to show evidence of the interaction, not just the dashboard sitting idle.

---

## STEP 6 — Save the Tableau Workbook

1. File menu → **Save** (or **Export Packaged Workbook** if using Tableau Public — Tableau Public auto-saves to your online profile, but for this assignment you need a local `.twbx` file)
2. If using Tableau Public: File → **Save a Copy** → choose a local folder
3. Make sure the file extension is `.twbx` (packaged workbook — this bundles the data inside the file, which is required so the workbook opens correctly for anyone who downloads it)
4. Rename the saved file to exactly: `executive_dashboard.twbx`
5. Move/copy it into the `tableau/` folder I've already created for you

---

## STEP 7 — Push Everything to GitHub

You said you already know how to create repos, so just the specifics for this one:

1. Create a new repo named exactly (replace with your real name/ID):
   ```
   yourname_yourid_part4_tableau_dashboard
   ```
   (lowercase, underscores, no spaces — e.g. `manojpanda_12345_part4_tableau_dashboard`)
2. Clone it locally, or use GitHub Desktop / the web upload feature
3. Copy in the entire `part4_tableau_dashboard/` folder (with `data/`, `tableau/`, `outputs/`, `screenshots/`, `README.md` all inside it) so your repo structure matches exactly what's required
4. Commit and push
5. Open the repo link in an incognito/private browser tab to confirm it's public and everything renders (the final checklist item in the assignment)

---

## Where Everything Already Stands

I've already created and filled in for you:
- ✅ `data/dashboard_sales_data.xlsx` — placed correctly
- ✅ `outputs/business_insights.md` — 8 insights, all backed by real numbers from your dataset
- ✅ `outputs/dashboard_story.md` — leadership-level narrative connecting all the charts
- ✅ `outputs/chart_selection_justification.md` — reasoning for every chart type
- ✅ `README.md` — full documentation matching the rubric requirements

You only need to do Steps 0–7 above: install Tableau, build the workbook following my exact instructions, screenshot it, and push to GitHub.
