# 💚 Velora Sales Dashboard

## 📌 Project Overview

This project presents an interactive **Microsoft Excel sales and profitability dashboard** for Velora. It transforms a structured sales dataset into an executive reporting view that summarizes revenue, cost, profit, average units, and profit performance across products, categories, sales channels, customer segments, regions, and months.

The dashboard is designed to help users identify the strongest profit contributors, compare sales channels and customer segments, monitor monthly profit trends, and filter the analysis by region. Its visual design uses a deep-green palette, branded KPI cards, and a collection of complementary charts.

> **Dashboard Preview:**
>
> ![Velora Sales Dashboard](Excel_Velora_Sales_Dashboard.png)
>
> *The dashboard screenshot features five KPI cards, a monthly profit trend, profit by product and category charts, sales-channel and customer-segment doughnut charts, regional filtering, and two written highlights.*

---

## 🗂️ Workbook Architecture

The workbook, `Excel_Velora_Sales_Dashboard.xlsx`, is organized into three worksheets:

1. **Data** – The source dataset containing date, customer segment, product, units, category, sales channel, region, revenue, cost, and profit.
2. **Analysis** – The supporting calculation and summary layer. It contains KPI totals, average units, and summarized profit figures by month, product, category, sales channel, and customer segment.
3. **Dashboard** – The presentation layer containing KPI cards, charts, regional filtering, and key takeaway statements.

---

## 🔄 Data Structure & Preparation

The `Data` worksheet contains **500 rows in its worksheet range**, of which **490 rows contain dated sales records**. The dated records cover **January 1 through December 31, 2025**.

The dataset includes ten business fields:

- **Date:** Transaction date.
- **Customer Segment:** Consumer, Corporate, or Small Business.
- **Product:** Product A, Product B, Product C, Product D, or Product E.
- **Units:** Quantity recorded for each sales entry.
- **Category:** Furniture, Office Supplies, or Tech.
- **Sales Channel:** Online or Retail.
- **Region:** East, North, South, or West.
- **Revenue:** Revenue amount for each entry.
- **Cost:** Cost amount for each entry.
- **Profit:** Profit calculated as Revenue minus Cost.

The `Profit` field uses a row-level formula equivalent to `Revenue - Cost`. The workbook's `Analysis` worksheet aggregates these source fields into dashboard-ready summaries.

*Data note: The worksheet range includes ten trailing rows with blank source fields. The 490 dated records are the basis for the date coverage stated above.*

---

## 📊 Key Metrics & Executive KPIs

The dashboard presents five headline indicators:

- **Revenue:** Total recorded revenue of **$749,907.25**.
- **Cost:** Total recorded cost of **$487,142.99**.
- **Profit:** Total recorded profit of **$262,764.26**.
- **Top Product:** **Product D**, with profit of **$124,532.57**.
- **Average Units:** Approximately **10.14 units** per sales record.

### Profit by Product

The product comparison highlights Product D as the leading profit contributor, followed by Product E and Product B. Product A and Product C contribute smaller profit totals.

### Profit by Category

The category chart compares profit across:

- **Tech:** $146,433.33
- **Furniture:** $96,141.52
- **Office Supplies:** $20,189.41

Tech is the largest profit-contributing category in the supplied analysis.

### Profit by Sales Channel

The doughnut chart compares profit contribution from the two sales channels:

- **Retail:** 56%
- **Online:** 44%

### Profit by Customer Segment

The customer segment chart displays the profit mix across:

- **Corporate:** 37%
- **Small Business:** 35%
- **Consumer:** 28%

### Monthly Profit Trend

The line chart tracks monthly profit from January through December 2025. December is the strongest month in the displayed series, while April is the lowest. The chart supports a quick review of changes in profitability throughout the year.

---

## 🖥️ Dashboard Features & User Experience

- **Executive KPI Cards:** Five summary cards display Revenue, Cost, Profit, Top Product, and Average Units.
- **Monthly Profit Trend:** A line chart visualizes profit by month across the reporting year.
- **Profit by Product:** A column chart compares profit across Products A–E.
- **Profit by Category:** A column chart compares Furniture, Office Supplies, and Tech.
- **Sales Channel Mix:** A doughnut chart shows the split in profit contribution between Online and Retail.
- **Customer Segment Mix:** A doughnut chart compares Consumer, Corporate, and Small Business profit contributions.
- **Interactive Region Slicer:** Provides East, North, South, and West filtering options.
- **Key Business Highlights:** Text callouts emphasize the dashboard's stated observations, including Product D's leading performance.
- **Consistent Visual Identity:** Dark-green panels, gradient-style cards, white chart labels, and the Velora brand mark create a cohesive dashboard.

---

## 🛠️ Tools & Excel Features Used

- **Microsoft Excel:** Data organization, calculations, analysis, and dashboard development.
- **Excel Formulas:** Row-level profit calculation using revenue less cost, alongside summary calculations in the analysis layer.
- **PivotTable-Style Summaries:** Aggregation of profit by month, product, category, sales channel, and customer segment.
- **Column Charts:** Comparison of profit by product and category.
- **Line Chart:** Monthly profit trend visualization.
- **Doughnut Charts:** Sales-channel and customer-segment profit mix.
- **Slicers:** Interactive filtering by region.
- **Dashboard Design & Formatting:** KPI cards, shapes, icons, chart panels, and consistent color styling.

---

## ⚙️ How to Use

1. Download `Excel_Velora_Sales_Dashboard.xlsx`.
2. Open the workbook in desktop **Microsoft Excel** for the intended dashboard and interactive filtering experience.
3. Navigate to the **Dashboard** worksheet to view the executive dashboard.
4. Use the **Region** slicer to filter the analysis by East, North, South, or West.
5. Review the KPI cards to understand revenue, cost, profit, top product, and average units.
6. Compare profit by product and category.
7. Explore the profit mix by sales channel and customer segment.
8. Review the monthly profit trend.
9. Navigate to **Data** to inspect the source records and **Analysis** to review the supporting summaries.

*Note: The dashboard is built around the supplied 2025 dataset. Figures and chart summaries may change when a different region is selected.*

---

## 🎓 Learning Resource

This project was developed with reference to the following YouTube tutorial:

[Watch the Excel dashboard tutorial](https://www.youtube.com/watch?v=7vGNEj4cNwY)

---

## 📁 Repository Files

- `Excel_Velora_Sales_Dashboard.xlsx` – The Excel workbook containing the source data, analysis, and dashboard.
- `Excel_Velora_Sales_Dashboard.png` – Dashboard preview image used in this README.
- `README.md` – Project overview, workbook structure, key metrics, dashboard features, and usage instructions.
