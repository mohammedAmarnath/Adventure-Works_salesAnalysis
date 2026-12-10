AdventureWorks Sales Analytics Dashboard | Power BI
An interactive Power BI report built to explore sales performance, product trends, customer behavior, returns, and geographic distribution using the AdventureWorks dataset.
Project overview
This project presents sales and business performance information through an executive dashboard and focused analysis pages. It is designed to help users explore key performance indicators (KPIs), compare performance across products and customers, and investigate geographic patterns.

The report file is [PracticeFinal.pbix](./PracticeFinal.pbix).
Report pages
Page	Purpose and contents
Executive Dashboard	High-level performance overview with Total Revenue, Total Profit, Total Orders, Total Returns and Return Rate. Includes monthly revenue/KPI visuals, category-level order analysis, a product/subcategory summary, and Year/Continent slicers.
Map	Geographic view of order activity by country, with continent filtering.
Product Detail	Product-focused analysis with product selection, a selectable product metric, revenue/profit/order target gauges, and time-based trend visuals. Includes a Price Adjustment % control.
Customer Detail	Customer-focused analysis including customer counts, average revenue per customer, customer-level revenue and orders, income/occupation breakdowns, time trends, and a Year filter.
Category Tooltips	Hidden report tooltip page used to provide additional category-level context when interacting with report visuals.


Key measures and analytical areas
The report references measures including:
- Total Revenue
- Total Profit
- Total Orders
- Total Returns
- Return Rate
- Average Revenue per Customer
- Previous Month Revenue
- Previous Month Orders
- Previous Month Returns
- Adjusted Profit
- Revenue, Profit and Order target comparisons
These names are taken from the report's visual definitions. Review the model in Power BI Desktop for the exact DAX formulas and calculation logic.
Interactivity
The report contains interactive elements such as:
- Year and continent slicers
- Product and customer selectors
- Product/customer metric selection controls
- Bookmark-driven views and slicer-panel visibility
- A hidden tooltip page
- Cross-filtering between report visuals
Tools and skills
- Microsoft Power BI Desktop — report authoring and interactive visualization
- AdventureWorks dataset — business/sales analysis context
- Data analysis and reporting — KPI monitoring, trend analysis, segmentation and geographic analysis
The PBIX structure identifies AdventureWorks branding and report/model field names. The exact source connection, data refresh configuration, DAX definitions, and data quality have not been independently verified.

How to open the project
1. Install Microsoft Power BI Desktop.
2. Download or clone this repository.
3. Open PracticeFinal.pbix in Power BI Desktop.
4. If Power BI requests credentials or cannot locate the source, open Transform data → Data source settings and configure the appropriate source access.
5. Select Refresh after confirming that the data source is available and configured.
6. Explore the report pages using the page tabs and interact with slicers, selectors, and visuals.
Important: The PBIX may contain imported data or source-connection metadata. Do not publish it publicly until you have checked that it contains no confidential, personal, licensed, or otherwise restricted data. Do not commit passwords, tokens, or private connection details.
