# E-commerce sales and operations dashboard

An Excel analysis of 2,500 practice orders across 10 products. The dashboard separates the value of orders placed from revenue on orders marked delivered.

[Download the Excel workbook](Sales_Operations_Insights.xlsx)

## Explore the dashboard

1. Open the workbook in desktop Excel. Start on **Business_Insights** for the full dataset, then switch to **dashboard**.
2. Clear the filters on the Product, Payment Method and Order Category slicers to see all 2,500 orders.
3. Select **Running shoes** only. Check that the cards show 264 orders, 232 delivered units and ₹416,591.60 in delivered revenue.
4. Clear the filter to return to the full dataset. The summary and insights sheets always cover all orders.

## What the numbers show

| Measure | All orders | Interpretation |
| --- | ---: | --- |
| Net order value | ₹2,817,968.90 | Value after discounts across every order status |
| Delivered revenue | ₹1,195,966.95 | Net value of the 1,060 delivered orders |
| Average delivered order value | ₹1,128.27 | Delivered revenue divided by delivered orders |
| Delivered units | 2,116 | Total quantity across delivered orders |
| Cancelled | 403 (16.12%) | Share of all orders |
| Returned | 348 (13.92%) | Share of all orders |
| Processing or shipped | 689 (27.56%) | Orders still awaiting a final outcome |

### Where should the team focus?

- **Inventory.** Running shoes account for 34.83% of delivered revenue. Review stock by size and compare replenishment times with demand before increasing purchases.
- **Checkout.** UPI accounts for 1,015 orders (40.60%). Review payment attempt logs to see how often UPI payments fail. The order table alone cannot measure checkout failures.
- **Fulfilment.** The 42.40% delivered share is a snapshot. With 689 orders still open and no promised delivery dates, the data cannot establish an on-time delivery rate.
- **Cancellations.** Running shoes have 48 cancellations across 264 orders (18.18%), above the overall 16.12%. Collect cancellation reasons before recommending a change to pricing or delivery.

## How the workbook works

| Worksheet | Purpose |
| --- | --- |
| raw_data | Original practice records |
| cleaned_data | Excel table with calculated sales, discounts, order values, categories and delivered units |
| KPI_audit | Checks for missing fields, invalid values and duplicate order IDs |
| KPI_Summary | Full-dataset totals and rates |
| pivot_tables | Aggregations for the dashboard |
| dashboard | Eight KPI cards, six PivotCharts and three slicers |
| Business_Insights | Findings, definitions and suggested follow-up checks |

The calculation for each order is quantity × unit price × (1 − discount). Only delivered orders contribute to delivered revenue. The dashboard uses GETPIVOTDATA and SUMIF to read the filtered PivotTables. After changing the source table, use **Data → Refresh All** and repeat the checks above.

## Validation

The five status counts reconcile to 2,500 orders. Gross order value of ₹3,125,946.00 less ₹307,977.10 in discounts equals ₹2,817,968.90 in net order value. All amounts are in Indian rupees. This practice dataset contains no cost information, so revenue does not establish profit.
