# Car Sales Dashboard with Tableau

An interactive Tableau dashboard that tracks vehicle sales revenue, vehicles sold, and average selling price. It shows how sales changed year over year and which brands, body styles, and dealer regions generated the most revenue.

[View the interactive dashboard on Tableau Public](https://public.tableau.com:9443/views/car_sales_tableau/CarSalesDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

## Dashboard Preview

![Car Sales Dashboard with Tableau](car_sales_dashboard.png)

## Dataset

The dashboard uses the `Sheet1` tab of `Car Sales Data.xlsx`. It contains **23,906 vehicle sales records** from **January 2, 2020 through December 31, 2021**. The analysis uses sale date, vehicle ID, selling price, brand, body style, color, transmission, engine type, dealer region, and buyer gender.

## Dashboard Features

- **KPI cards** show year-to-date revenue, vehicles sold, and average selling price, with color-coded year-over-year changes.
- **Weekly sales trend** highlights the highest and lowest weekly revenue in the selected period.
- **Body style and color charts** show how revenue is distributed across vehicle categories.
- **Dealer region chart** compares revenue by region and transmission type.
- **Brand table** shows vehicles sold, average selling price, total revenue, and each brand’s share of sales in the filtered view.

## How to Use the Dashboard

Move the **YTD Through** slider to choose a cutoff date. The dashboard shows sales from January 1 through that date and compares the KPI values with the same period in the prior year. For 2020 selections, year-over-year growth displays **N/A** because the dataset has no 2019 records.

Use the **Dealer Region**, **Body Style**, **Transmission**, **Engine Type**, and **Gender** filters to explore specific segments.

## Key Findings

Full-year results with all filters set to **All**.

| Metric | 2020 | 2021 | YoY change |
|---|---:|---:|---:|
| Sales revenue | $300.34M | $371.19M | +23.59% |
| Vehicles sold | 10,645 | 13,261 | +24.57% |
| Average selling price | $28,214 | $27,991 | −0.79% |

- Higher vehicle sales volume drove revenue growth in 2021 even as the average selling price fell slightly.
- **SUVs** led body styles with **$99.89M** in 2021 revenue, followed by hatchbacks at **$82.77M**.
- **Austin** led dealer regions with **$65.04M**, and **Chevrolet** led brands with **$27.11M**.

## How It Was Built

A Tableau date parameter sets the reporting cutoff. Calculated fields sum revenue, count distinct vehicle IDs, and calculate the average selling price for the current and prior year-to-date periods. Year-over-year growth is calculated as `(current YTD − prior YTD) / prior YTD` when the prior-year value is available and nonzero.

## Project Files

| File | Description |
|---|---|
| [`car_sales_dashboard.png`](car_sales_dashboard.png) | Preview of the finished dashboard |
| [`car_sales_tableau.twb`](car_sales_tableau.twb) | Tableau workbook with the dashboard, worksheets, and calculated fields |
| [`Car Sales Data.xlsx`](Car%20Sales%20Data.xlsx) | Excel dataset used for the analysis |

## Open the Workbook Locally

Download `car_sales_tableau.twb` and `Car Sales Data.xlsx` into the same folder. Open the `.twb` file in Tableau. If Tableau asks you to locate the data source, select the downloaded Excel file, then open **Final Dashboard**.
