# Adidas US Sales Dashboard

**9,648 sales records | Jan 2020 – Dec 2021 | $899.9M Total Sales**

---

## Files Included

| File | For | Description |
|------|-----|-------------|
| `Adidas_Dashboard.xlsx` | **Excel** | Ready-to-use dashboard with KPIs, charts, cleaned data, pivot summaries |
| `Adidas_Sales_Dashboard.pbix` | **Power BI** | Dashboard file with model structure, measures, and report pages |
| `data/adidas_sales_cleaned.csv` | **Power BI/Excel** | All 9,648 cleaned records (1.7 MB) |
| `data/adidas_monthly.csv` | **Power BI** | Monthly aggregated sales |
| `data/adidas_summary.csv` | **Power BI** | Region × Product summary |

---

## Excel Dashboard

Open `Adidas_Dashboard.xlsx` — 5 sheets, all auto-updating:

| Sheet | Contents |
|-------|----------|
| DASHBOARD | 4 KPI cards + 5 charts (monthly trend, region pie, product bar, retailer column, method doughnut) |
| DATA | 9,648 cleaned records with auto-filters — co-workers can filter by retailer/region/product |
| ANALYSIS | Pivot summaries: Region×Product, Retailer Performance, Monthly Trend, Method Analysis |
| TOP PRODUCTS | 6 products ranked by sales, profit, margin |
| STATE ANALYSIS | 50 states with region, sorted by sales |

---

## Power BI Dashboard

### 1. Open the file
Double-click `Adidas_Sales_Dashboard.pbix` to open in Power BI Desktop.

### 2. Import data
In Power BI:
1. **Home → Get Data → CSV**
2. Select `data/adidas_sales_cleaned.csv`
3. Click **Load**

Then import `adidas_monthly.csv` and `adidas_summary.csv` the same way.

### 3. Create relationships (Model view)
| Table 1 | Table 2 | Key |
|---------|---------|-----|
| adidas_sales_cleaned | adidas_monthly | Year, Month |
| adidas_sales_cleaned | adidas_summary | Region, Product |

### 4. Copy-paste this DAX code

Create a **New Measure** table:

```
Measures = {}
```

Then paste these measures:

```
Total Sales = SUM(adidas_sales_cleaned[Total_Sales])

Total Units = SUM(adidas_sales_cleaned[Units_Sold])

Total Profit = SUM(adidas_sales_cleaned[Operating_Profit])

Avg Margin = AVERAGE(adidas_sales_cleaned[Operating_Margin])

Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)

Sales YoY % = 
VAR CY = [Total Sales]
VAR PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('adidas_sales_cleaned'[Invoice_Date]))
RETURN DIVIDE(CY - PY, PY, 0)

Sales MTD = TOTALMTD([Total Sales], adidas_sales_cleaned[Invoice_Date])

Product Rank = RANKX(ALL(adidas_sales_cleaned[Product]), [Total Sales], , DESC, Dense)

Retailer Rank = RANKX(ALL(adidas_sales_cleaned[Retailer]), [Total Sales], , DESC, Dense)

Region % of Total = 
DIVIDE(
    SUM(adidas_sales_cleaned[Total_Sales]),
    CALCULATE(SUM(adidas_sales_cleaned[Total_Sales]), ALL(adidas_sales_cleaned[Region]))
)

Online Sales % = 
CALCULATE([Total Sales], adidas_sales_cleaned[Sales_Method] = "Online") / [Total Sales]

In-store Sales % = 
CALCULATE([Total Sales], adidas_sales_cleaned[Sales_Method] = "In-store") / [Total Sales]

Top Product = FIRSTNONBLANK(TOPN(1, VALUES(adidas_sales_cleaned[Product]), [Total Sales]), 1)
```

### 5. Build the pages

#### Page 1: Executive Summary
- **4 Cards**: Total Sales ($899.9M), Total Profit ($332.1M), Avg Margin (42.3%), Total Units (2.48M)
- **Line chart**: X = Month-Year, Y = Total Sales
- **Pie chart**: Legend = Region, Values = Total Sales
- **Map**: Location = State, Size = Total Sales
- **Slicers**: Year, Region

#### Page 2: Product & Retailer
- **Clustered bar**: Axis = Product, Values = Total Sales
- **Column chart**: Axis = Retailer, Values = Total Sales
- **Matrix**: Rows = Region, Columns = Product, Values = Total Sales
- **KPI**: Top Product, Product Rank

#### Page 3: Regional Deep-Dive
- **Filled Map**: State colored by Total Sales
- **Top 10 bar**: State by Total Sales
- **Table**: Region, State, Sales, Profit, Margin
- **Cards**: Best Region, Best Margin

#### Page 4: Sales Method
- **Doughnut chart**: Legend = Sales Method, Values = Total Sales
- **Line chart**: X = Date, Y = Total Sales, Legend = Sales Method
- **100% stacked bar**: Axis = Sales Method, Legend = Product
- **Cards**: Online %, In-store %, Outlet %

### 6. Formatting tips
- Brand colors: `#0056A0` (blue header), `#00B140` (green accent), `#000000` / `#FFFFFF`
- Enable **Sync Slicers** for Year/Region across all pages
- Add **drillthrough page** for individual Retailer/Product deep-dive
- Save and **Publish** to Power BI Service for team access

---

## Delivery for Co-Workers

| User Type | Instructions |
|-----------|-------------|
| **Non-technical** | Open `Adidas_Dashboard.xlsx` → use filters in DATA sheet → view DASHBOARD |
| **Analyst** | Add new data to DATA sheet → charts auto-update |
| **Power BI users** | Open `Adidas_Sales_Dashboard.pbix` → connect CSVs → build visuals from guide above |
