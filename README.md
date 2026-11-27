# Supermart Grocery Sales Dashboard

**Student:** Mokshil Shah  |  **Tool used:** Power BI

## 1. Project overview
An interactive dashboard for Supermart management covering overall sales and profit, product performance, discounts and geographic performance, so questions can be answered without going through the full dataset.

## 2. Dataset
9,994 rows x 11 columns (Order ID, Customer Name, Category, Sub Category, City, Order Date, Region, Sales, Discount, Profit, State). Orders span 2015 to 2018. Four objectives: overall sales, product performance, profit and discount, geographic performance.

## 3. Data preparation
- Checks done: missing values (none), duplicate Order IDs (none), data types.
- Date handling: TODO - Order Date is stored as dd-mm-yyyy text with mixed formats in some rows; explain how you converted it (the original file stays untouched in data/).
- Fields I created: TODO (e.g. Year, Month-Year, Profit Margin %).

## 4. KPI definitions
- Total Sales = SUM(Sales)
- Total Profit = SUM(Profit)
- Profit Margin % = Total Profit / Total Sales
- Average Discount % = AVERAGE(Discount)

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
(Full-dataset figures; check against your dashboard and rewrite in your own words.)
1. Total sales are about Rs 1.50 Cr and total profit about Rs 37.5 lakh, a margin of about 25.1%.
2. Sales are spread evenly across the 7 categories (about Rs 20.4 to 22.7 lakh each); Eggs, Meat & Fish is the largest.
3. West leads regions with about Rs 48 lakh, then East and Central; North is almost nil (Rs 1,254).
4. Yearly sales grew from about Rs 12.0 lakh (2015) to about Rs 20.0 lakh (2018).

## 7. Recommendations
1. TODO - e.g. regional action for North/South, supported by finding 3.
2. TODO - e.g. a discount policy point, supported by your discount analysis.

## 8. How to use the dashboard
TODO - list slicers and what they filter.

## 9. Limitations
TODO - e.g. data ends in 2018, no cost or customer-segment data.
