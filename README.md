# Amazon Sales Performance Dashboard (Power BI)

An interactive Power BI dashboard analyzing sales, profit, and customer performance built on top of the **Global Superstore** dataset (2012–2015, ~51K orders across 165 countries).

> Open `Amazon Sales Performance Dashboard.pbix` in **Power BI Desktop** to explore the report.

---

## Repository Structure

```
.
├── data/
│   ├── Amazon Sales Performance Dashboard.pbix   # Power BI report file
│   └── global_superstore.xlsx                    # Source dataset
└── README.md
```

## Dataset Overview

| Metric | Value |
| --- | --- |
| Rows | 51,290 |
| Date range | Jan 2012 – Dec 2015 |
| Total Sales | $12.64M |
| Total Profit | $1.47M |
| Countries | 165 |
| Unique Customers | 17,415 |

**Columns:** `Row_ID`, `Order_ID`, `Order_Date`, `Ship_Date`, `Ship_Mode`, `Customer_ID`, `Customer_Name`, `Segment`, `Postal_Code`, `City`, `State`, `Country`, `Region`, `Market`, `Product_ID`, `Category`, `Sub_Category`, `Product_Name`, `Sales`, `Quantity`, `Discount`, `Profit`, `Shipping_Cost`, `Order_Priority`.

## Dashboard Highlights

- **KPI cards** — Total Sales, Profit, Quantity, Profit Margin, Avg. Shipping Cost
- **Trend analysis** — Sales & profit over time (yearly / monthly)
- **Geography** — Sales by Market, Region, Country
- **Product mix** — Performance by Category & Sub-Category
- **Customer view** — Top customers, segment breakdown
- **Operations** — Ship Mode and Order Priority impact on profit
- **Interactive slicers** — Year, Market, Segment, Category

## Getting Started

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Clone this repo:
   ```bash
   git clone <your-repo-url>
   cd <your-repo>
   ```
3. Open `data/Amazon Sales Performance Dashboard.pbix`.
4. If prompted, point the data source to `data/global_superstore.xlsx` (Transform Data → Data source settings).
5. Click **Refresh** to load the latest data.

## Tech Stack

- **Power BI Desktop** — report authoring & visuals
- **Power Query (M)** — data cleaning & transformation
- **DAX** — measures and calculated columns
- **Excel (.xlsx)** — source dataset

## Key DAX Measures (examples)

```DAX
Total Sales    = SUM ( 'Orders'[Sales] )
Total Profit   = SUM ( 'Orders'[Profit] )
Profit Margin  = DIVIDE ( [Total Profit], [Total Sales] )
YoY Sales %    = DIVIDE ( [Total Sales] - [Total Sales LY], [Total Sales LY] )
Total Sales LY = CALCULATE ( [Total Sales], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )
```

## License

Released under the MIT License. Dataset is the public **Global Superstore** sample.

## Author

Built and maintained by **[Your Name]** — feel free to open an issue or PR.
