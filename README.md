# Amazon India Sales Dashboard

**Student:** Ashutosh Surendra Maurya  
**Tool used:** Microsoft Excel (workbook created with Excel-compatible charts and formulas)

## 1. Project overview

This project presents an easy-to-understand management dashboard for reviewing Amazon India sales performance. It brings sales, profit, products, order status, payment methods, fulfilment methods and state-level performance into one workbook so a non-technical manager can review the business at a glance.

## 2. Dataset

- **Source file:** `data/Amazon_Sales_Data_India.xlsx` (original uploaded dataset; kept unchanged)
- **Records:** 10,000 rows and 13 columns
- **Date range:** 01 Jan 2024 to 30 Aug 2026
- **Fields:** Order ID, order date, category, product, quantity, unit price, discount percentage, total sales, profit, payment method, fulfilment, order status and shipping state.
- **Business brief coverage:** overall performance and monthly trend; category and top-product performance; delivered/shipped/returned/cancelled order status; payment, fulfilment and geographic performance.

## 3. Data preparation

- **Checks performed:** checked missing values, duplicate rows, order IDs and date range. The source contains 0 missing cells and 0 duplicate rows. All 10,000 order IDs are unique.
- **Date handling:** the source order dates were parsed for monthly aggregation. The original dataset copy in `data/` was not edited.
- **Fields created:** `Month-Year` was created in the analysis output to group sales and profit by calendar month; it is not added to the original source file.
- **Cancelled and returned orders:** they remain included in the overall recorded sales and profit totals because the source provides those values on each row and does not provide a separate refund/reversal amount. Returned and cancelled orders are also shown separately in the order-status section. Therefore, total sales here means recorded dataset sales, not net revenue after refunds.

## 4. KPI definitions

- **Total Sales** = sum of `Total_Sales_INR` across all rows.
- **Total Profit** = sum of `Profit_INR` across all rows.
- **Total Orders** = count of unique `Order_ID`.
- **Total Units Sold** = sum of `Quantity`.
- **Average Order Value (AOV)** = Total Sales ÷ Total Orders.
- **Profit Margin %** = Total Profit ÷ Total Sales × 100.
- **Return Rate %** = Returned orders ÷ Total Orders × 100.
- **Cancellation Rate %** = Cancelled orders ÷ Total Orders × 100.

## 5. Dashboard preview

![Amazon India Sales Dashboard](screenshots/dashboard.png)

The working Excel dashboard is in `Amazon_India_Dashboard.xlsx`. The PDF export is in `dashboard.pdf`. Open the workbook and start on the Dashboard sheet. Cleaned rows are on Cleaned_Data, chart tables are on Calcs.

## 6. Key findings

1. The dataset records **₹15.58 crore in sales** and **₹3.32 crore in profit** across **10,000 orders**. The overall recorded profit margin is **21.3%**.
2. **Electronics & Mobiles** is the largest category, contributing **₹12.36 crore**, or **79.3%** of recorded sales.
3. **Laptop Backpack** is the top product by sales at **₹26,529,187**.
4. **UPI** is the leading payment method with **₹7.85 crore** in sales (50.4% of total sales). **Amazon (FBA)** contributes **₹10.75 crore** (69.0%).
5. **Maharashtra** leads the states in sales at **₹2.96 crore** across **1,840 orders**. Returned orders are **485 (4.9%)** and cancelled orders are **500 (5.0%)** of all orders.

## 7. Recommendations

1. **Protect the Electronics & Mobiles category:** it contributes nearly four-fifths of recorded sales. Track its product-level profitability and stock availability closely, and avoid relying on sales volume alone when deciding promotions.
2. **Improve the return and cancellation process:** review the products and categories with the highest return/cancellation counts, identify recurring reasons, and monitor the rates monthly.
3. **Use channel and state performance to guide operations:** maintain strong UPI and FBA operations while reviewing service levels and growth opportunities in Maharashtra and other high-sales states.

## 8. How to use the dashboard

- Open `dashboard/Amazon_India_Dashboard.xlsx` in Microsoft Excel or a compatible spreadsheet application.
- The **Dashboard** sheet contains KPI cards and charts for monthly sales/profit, category sales/profit/units, top 10 products, order status, category returns/cancellations, payment, fulfilment, and state sales/profit/orders.
- The **Data** sheet contains the source rows in a filterable Excel table.
- The **Analysis** sheet contains the monthly and category/product/status/payment/fulfilment/state aggregation tables used by the charts.
- The dashboard displays overall dataset totals. The Data sheet table filters help inspect rows, but the charts and KPI cards are not connected to interactive PivotTable slicers.

## 9. Limitations

- The source does not include customer IDs, refund amounts, shipping costs, product costs or reasons for returns/cancellations. This limits customer-level analysis and calculation of net revenue after refunds.
- The profit values are taken directly from `Profit_INR`; the workbook does not independently recalculate product cost or margin.
- Dashboard KPIs and charts show the complete dataset. The source table is filterable, but interactive slicers that dynamically recalculate every KPI and chart have not been added.
- The date range ends on 30 Aug 2026; results should not be interpreted as current live Amazon performance.

