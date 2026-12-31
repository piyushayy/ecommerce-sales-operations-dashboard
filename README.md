# E-commerce sales and operations dashboard

An interactive Excel dashboard for **2,500 practice orders across 10 products**. It tracks how much order value reached delivery, which products generated revenue and where cancellations deserve a closer look.

[Download the Excel project (ZIP)](https://github.com/piyushayy/ecommerce-sales-operations-dashboard/raw/refs/heads/main/Excel_Portfolio.zip) · [Open the full-size dashboard](assets/dashboard.png)

![Excel dashboard showing delivered revenue, payment methods, order status, delivered units, cancellations and revenue by order value](assets/dashboard.png)

## Explore the workbook

1. Extract `Excel_Portfolio.zip` and open `Sales_Operations_Insights.xlsx` in desktop Excel. Use this page for the latest project notes.
2. Open **dashboard** and clear the Product, Payment Method and Order Category slicers to match the preview.
3. Select **Running shoes**. The cards should show **264 orders**, **₹416,591.60** in delivered revenue and **232 delivered units**.
4. Clear the selection to restore all orders. **KPI_Summary** and **Business_Insights** always show the full dataset.

## What stands out

| Business question | Finding | Next step |
| --- | --- | --- |
| Which product leads revenue? | Running shoes earned 34.83% of delivered revenue. Resistance bands led by units, 233 versus 232 for running shoes. | Review stock by size for shoes and replenishment frequency for bands. |
| Where are orders being cancelled? | Running shoes had 48 cancellations out of 264 orders (18.18%), 2.06 percentage points above the overall rate. | Compare cancellation reasons and stock availability before changing pricing. |
| How do customers pay? | UPI accounted for 1,015 orders (40.60%). | Check payment attempt logs to measure checkout failures. |
| How many orders are still open? | 349 were processing and 340 had shipped. Together they represent 27.56% of orders. | Collect promised and actual delivery dates to measure on-time delivery. |

## Sales and fulfilment

| Metric | All orders |
| --- | ---: |
| Gross order value | ₹3,125,946.00 |
| Discounts | ₹307,977.10 |
| Net order value | ₹2,817,968.90 |
| Delivered revenue | ₹1,195,966.95 |
| Average delivered order value | ₹1,128.27 |
| Delivered units | 2,116 |

**Net order value** uses quantity × unit price × (1 − discount). **Delivered revenue** includes only orders marked Delivered. Dividing it by the 1,060 delivered orders gives the average delivered order value.

| Order status | Orders | Share of all orders |
| --- | ---: | ---: |
| Delivered | 1,060 | 42.40% |
| Cancelled | 403 | 16.12% |
| Processing | 349 | 13.96% |
| Returned | 348 | 13.92% |
| Shipped | 340 | 13.60% |
| **Total** | **2,500** | **100.00%** |

The delivered share is a snapshot. The workbook uses all orders as the denominator for both the cancellation and return rates. The data contains no product costs, so it cannot establish profitability.

## Workbook guide

| Worksheet | Purpose |
| --- | --- |
| `raw_data` | Original practice records |
| `cleaned_data` | Excel table with calculated sales, discounts, order value tiers and delivered units |
| `KPI_audit` | Checks for missing fields, invalid values and duplicate order IDs |
| `KPI_Summary` | Full-dataset totals and rates |
| `pivot_tables` | Product, payment, order status and value tier breakdowns |
| `dashboard` | Eight KPI cards, six PivotCharts and three slicers |
| `Business_Insights` | Findings, definitions and suggested follow-up checks |

The dashboard uses `GETPIVOTDATA` and `SUMIF` to read filtered PivotTables. After editing the order table, choose **Data → Refresh All**. Check that status counts add up to total orders and that gross order value less discounts equals net order value.
