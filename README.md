# Sales Performance Analysis Dashboard (Excel)

End-to-end sales performance analysis built in Microsoft Excel covering **1,287 transactions** across full-year **2025** (`2025-01-01` to `2025-12-31`). The workbook evaluates revenue, profit, margin, monthly trend, product and category mix, regional/city contribution, customer concentration, and sales-rep performance.

> **Dataset Notice:** `Sales_Data.xlsx` appears to be a **synthetic/practice retail dataset** rather than real company transactions: unit prices span roughly `₹538–₹49,987` uniformly across every product (including `T-Shirt`), row-level profit margins lie strictly between `10.00%` and `30.00%` (`mean 20.02%`), and transactions are evenly distributed across 5 customers, 4 sales reps, and 4 payment methods. Findings demonstrate Excel reporting and analytical interpretation only.

## Business Objective

Provide management with a concise view of annual sales performance answering:

1. How much revenue and profit were generated across FY 2025, and what was the average order value (AOV)?
2. How did sales and profit move month by month and half-over-half (`H1` vs. `H2`)?
3. Which products and categories drive revenue vs. profitability, and which weakened over time?
4. How do regions and individual cities compare once city count is accounted for?
5. How concentrated is revenue across customers and sales reps?

## Tools Used

- **Microsoft Excel** — Excel Tables, executive dashboard layout, charts, conditional tables, and summary views (`Sales_Performance_Analysis.xlsx`)
- **Source Data** — `Sales_Data.xlsx` (raw transaction export, `1,287 × 14`, zero nulls, zero duplicate `Order_ID`s)

## Dataset Summary

| Attribute | Detail |
| :--- | :--- |
| File | `Sales_Data.xlsx` (`Sheet1`, also mirrored in `Raw_Data` sheet) |
| Rows × Columns | `1,287` transactions × `14` columns |
| Date Range | `2025-01-01` to `2025-12-31` |
| Data Quality | `0` missing values, `0` duplicate `Order_ID`s; `Total_Sales` matches `Units_Sold × Unit_Price × (1 − Discount_%/100)` across all rows |
| Dimensions | `3` categories, `9` products, `3` regions (`5` cities), `5` customers, `4` sales reps, `4` payment methods |

## Key Performance Indicators (FY 2025)

All numbers below are verified directly against `Sales_Data.xlsx`.

| KPI | Value | Note |
| :--- | ---: | :--- |
| Total Revenue | **`₹93,303,189.60`** (`₹9.33 Cr`) | `3,889` total units sold |
| Total Profit | **`₹18,660,578.11`** (`₹1.87 Cr`) | Consistent across products & regions |
| Total Orders | **`1,287`** | Unique `Order_ID` count |
| Average Order Value (AOV) | **`₹72,496.65`** | Revenue / Orders |
| Overall Profit Margin | **`20.00%`** | Total Profit / Total Revenue |
| H2 vs. H1 Revenue Growth | **`+15.36%`** | `H1: ₹4.33 Cr` → `H2: ₹5.00 Cr` |
| Dec vs. Nov MoM Growth | **`-5.35%`** (`-5.4%`) | Shown as `"Growth"` card on Dashboard sheet |

> **Label clarification:** The `Growth -5.4%` KPI card on the `Dashboard` sheet represents **December 2025 vs. November 2025 month-over-month revenue change**, not full-year growth.

## Key Analytical Findings

### 1. Product Performance (`FY 2025`, sorted by revenue)

| Category | Product | Revenue (₹) | Profit (₹) | Orders | Units | Margin | H1 → H2 Change | Q3 → Q4 Change |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Electronics | **Headphones** | `12,577,861.25` | `2,521,067.19` | `160` | `502` | `20.04%` | `+14.4%` | `-35.4%` |
| Furniture | Sofa | `10,667,438.85` | `2,128,472.86` | `151` | `472` | `19.95%` | `-14.8%` | `+10.0%` |
| Furniture | Table | `10,441,145.25` | `2,195,330.40` | `148` | `431` | **`21.03%`** | `+70.7%` | `-15.3%` |
| Furniture | Chair | `10,368,338.35` | `2,020,476.54` | `144` | `416` | `19.49%` | `+16.1%` | `-18.3%` |
| Clothing | T-Shirt | `10,145,823.95` | `2,065,972.33` | `146` | `423` | `20.36%` | **`+81.7%`** | `+157.1%` |
| Clothing | Jeans | `10,105,013.10` | `1,964,152.13` | `134` | `412` | `19.44%` | `+3.3%` | `+3.5%` |
| Clothing | Jacket | `9,930,221.05` | `1,923,849.05` | `136` | `423` | `19.37%` | `+19.7%` | `-56.2%` |
| Electronics | Laptop | `9,576,056.10` | `1,940,818.50` | `136` | `414` | `20.27%` | `+21.7%` | `-23.9%` |
| Electronics | Mobile | `9,491,291.70` | `1,900,439.11` | `132` | `396` | `20.02%` | **`-31.5%`** | `+14.0%` |

- **Top revenue AND top profit product:** `Headphones` leads both revenue (`₹1.26 Cr`) and profit (`₹25.21 L`). The divergence appears at #2: `Sofa` is #2 in revenue (`₹1.07 Cr`), while `Table` is #2 in profit (`₹21.95 L`) thanks to the highest margin (`21.03%`).
- **Declining products nuance:** Comparing halves (`H1` → `H2`), `Mobile` (`-31.5%`) and `Sofa` (`-14.8%`) declined, while `T-Shirt` (`+81.7%`) and `Table` (`+70.7%`) surged. However, both `Mobile` (`+14.0%`) and `Sofa` (`+10.0%`) **rebounded in Q4 vs. Q3**, so they should not be described as falling every quarter.

### 2. Regional & City Performance (Important Structural Caveat)

| Region | Cities Included | Revenue (₹) | Share | Orders | AOV (₹) | Margin |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| South | Bangalore (`276`), Hyderabad (`246`) | `38,575,509.15` | `41.34%` | `522` | `73,899.44` | `19.70%` |
| West | Pune (`263`), Mumbai (`253`) | `36,402,996.60` | `39.02%` | `516` | `70,548.44` | **`20.24%`** |
| North | Delhi (`249`) *(only 1 city)* | `18,324,683.85` | `19.64%` | `249` | `73,593.11` | `20.15%` |

- `West` carries the highest regional profit margin (`20.24%`), narrowly ahead of `North` (`20.15%`) and `South` (`19.70%`).
- **Why North looks smaller:** `North` contains **1 city** (`Delhi`: `₹1.83 Cr`, `249` orders), whereas `South` and `West` each aggregate **2 cities** (`Bangalore` `₹2.14 Cr`, `Pune` `₹1.87 Cr`, `Mumbai` `₹1.77 Cr`, `Hyderabad` `₹1.72 Cr`). On a **per-city basis**, `Delhi` performs in line with the other four cities.

### 3. Category, Customer, Sales Rep & Payment Breakdown

- **Categories:** `Electronics` (`₹3.16 Cr`, `20.11%` margin), `Furniture` (`₹3.15 Cr`, `20.16%`), and `Clothing` (`₹3.02 Cr`, `19.73%`).
- **Customers (`5` total):** `Karan Verma` leads (`₹2.11 Cr`, `279` orders, `22.64%` share), followed by `Rohit Mehta` (`₹1.88 Cr`, `20.15%`), `Neha Patil` (`₹1.85 Cr`, `19.78%`), `Priya Sharma` (`₹1.79 Cr`, `19.18%`), and `Amit Shah` (`₹1.70 Cr`, `18.25%`). Top 2 customers represent **`42.79%`** of revenue.
- **Sales Reps (`4` total):** Balanced range from `Ajay` (`₹2.58 Cr`, `339` orders) and `Rahul` (`₹2.43 Cr`, `326`) to `Sneha` (`₹2.17 Cr`, `306`) and `Pooja` (`₹2.16 Cr`, `316`).
- **Payment Methods:** `Cash` (`26.52%` of revenue), `Debit Card` (`25.45%`), `UPI` (`24.20%`), `Credit Card` (`23.84%`).
- **Monthly extremes:** Peak revenue in **July 2025 (`₹94.32 L`, `120` orders)** and **October 2025 (`₹93.16 L`, `112` orders)**; troughs in **May 2025 (`₹62.11 L`, `101` orders)** and **February 2025 (`₹62.86 L`, `102` orders)**.

## Recommendations

1. **Expand regional reporting to city level:** Reporting North alongside two-city regions overstates a performance gap. Track revenue per city/rep before shifting regional budgets.
2. **Investigate H1 → H2 product swings before discounting:** Review stockouts, pricing, and seasonality for `Mobile` (`-31.5%` H1→H2, though `+14.0%` Q3→Q4) and `Sofa` (`-14.8%` H1→H2, `+10.0%` Q3→Q4).
3. **Prioritize high-margin & high-volume pairings:** Pair top-profit `Headphones` and top-margin `Table` (`21.03%`) with cross-sell bundles to protect margin.
4. **Broaden account base:** With only 5 named accounts driving 100% of revenue (top 2 = `42.79%`), reducing concentration risk is essential in a real commercial setting.
5. **Convert summary sheets to dynamic formulas:** Replace static aggregated values in `Sales_Performance_Analysis.xlsx` with `SUMIFS`/`COUNTIFS`/PivotTables so future refreshes update automatically.

## Dashboard & Workbook Previews

> **Note on previews:** The PNG images currently stored in `images/` were exported from an earlier version of the workbook (with a `Summary` sheet and `H2 vs H1: +15.4%` card), and two dashboard images are clipped across PDF page breaks. They are kept here for transparency until clean full-page screenshots from the current workbook are exported.

| Earlier Dashboard Export (Top — clipped at bottom) | Earlier Dashboard Export (Charts — clipped at edges) |
| :---: | :---: |
| ![Dashboard top preview](images/dashboard_top.png) | ![Dashboard charts preview](images/dashboard_charts.png) |

| Summary Tables Export (Customers truncated after 2 rows) | Insights Export (Truncated in Section 4) |
| :---: | :---: |
| ![Summary tables preview](images/summary_tables.png) | ![Insights and recommendations preview](images/insights_recommendations.png) |

![Raw Data sample](images/raw_data.png)

## Workbook Structure (`Sales_Performance_Analysis.xlsx`)

| Sheet | Contents | Tables / Charts |
| :--- | :--- | :--- |
| `Dashboard` | KPI cards, Top 8 Products table (`Mobile` omitted as #9), Top 5 Customers table, Management Takeaways | `2` charts (`Monthly Revenue & Profit`, `Revenue by Region`) |
| `Raw_Data` | Full `1,287 × 14` transaction table | `1` Excel Table (`SalesData` style format) |
| `Monthly_Trend` | `12` months: Revenue, Profit, Orders, AOV, MoM Growth | `MonthlyTrendTable` |
| `Product_Analysis` | `9` products: Category, Revenue, Profit, Units, Orders, Margin | `ProductAnalysisTable` |
| `Region_Analysis` | `3` regions: Revenue, Profit, Orders, Units, Margin, Revenue Share | `RegionAnalysisTable` |
| `Customer_Analysis` | `5` customers: Revenue, Profit, Orders, Units, AOV | `CustomerAnalysisTable` |
| `Project_Guide` | Objective, dataset note, sheet directory | — |

## Repository Structure

```text
Sales_Performance_Analysis_Dashboard/
├── README.md
├── LICENSE
├── .gitignore
├── Sales_Data.xlsx                      # Source transaction dataset (1,287 × 14)
├── Sales_Performance_Analysis.xlsx      # Multi-sheet Excel analysis & dashboard workbook
└── images/
    ├── dashboard_top.png
    ├── dashboard_charts.png
    ├── summary_tables.png
    ├── insights_recommendations.png
    └── raw_data.png
```

## How to Open & Explore

1. Clone or download this repository.
2. Open `Sales_Performance_Analysis.xlsx` in Microsoft Excel (or LibreOffice Calc / Google Sheets).
3. Start on `Dashboard` for the executive view, then inspect `Monthly_Trend`, `Product_Analysis`, `Region_Analysis`, and `Customer_Analysis`.
4. Use `Sales_Data.xlsx` if you want the untouched source rows (`Order_Date` stored as `YYYY-MM-DD` text).

## Limitations

- **Static values inside `Sales_Performance_Analysis.xlsx`:** All summary sheets and KPI cards currently store pre-calculated values (`0` live Excel formulas), so adding rows to `Raw_Data` will not automatically recalculate the dashboard.
- **Dashboard omits #9 product (`Mobile`):** The `TOP PRODUCTS` table on `Dashboard` stops at row 31 (`Laptop`). Full 9-product data is on `Product_Analysis`.
- **Cropped/earlier screenshots:** Current PNGs in `images/` come from an earlier workbook layout and contain minor factual slips inside `insights_recommendations.png` (it describes `North` margins as highest instead of `West`, and says `Mobile`/`Sofa` declined every quarter even though both rose in Q4 vs. Q3). Re-exporting full screenshots from the updated workbook will resolve this.
- **Synthetic dataset:** Results illustrate workflow and analytical structure rather than real commercial performance.

## License

MIT License — see [LICENSE](LICENSE).
