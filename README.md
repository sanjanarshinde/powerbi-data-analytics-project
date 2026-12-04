# Sales Performance Dashboard | Power BI

An interactive Power BI dashboard that analyses 2026 sales for an outdoor and sports gear company selling across 17 European countries.

![Dashboard](Dashboard.png.png)

## Project Overview
The dashboard helps a business answer questions such as:
- Which countries, channels and products generate the most revenue and profit?
- How do sales change month by month and quarter by quarter?
- Where are profit margins strong or weak?

## Dataset
- **File:** Sales_Data.xlsx
- **Size:** 2,707 orders, 16 columns (Jan to Dec 2026), no missing values
- **Fields:** Order Date, Region, Country, Sales Channel, Customer Type, Product Category, Product, Units Sold, Unit Price, Discount %, Unit Cost, Revenue, COGS, Gross Profit, Gross Margin %

## Dashboard Features
- **KPI cards:** Total Revenue, Gross Profit, Gross Margin, Total Orders, Total Quantity
- **Charts:** Top 5 and Bottom 5 countries by revenue, Sales Channel comparison, Product Category breakdown, Month-wise Revenue vs Profit trend
- **Slicers:** Product Category, Month, Quarter, Country

## Key Insights
- **Overall:** Revenue of about 645K, gross profit of about 296K and a gross margin of 45.9%.
- **Geography:** Western and Central Europe bring in about 60% of revenue. The UK, Germany, France, Italy and Spain are the top 5 countries (about 46% of revenue). Ireland, Finland, Switzerland, Belgium and Norway are the lowest.
- **Channels:** The Online Store is the biggest channel (40% of revenue). Corporate has few orders (263) but a high average order value, and the lowest margin (42.1%).
- **Products:** Camping (31%) and Hiking (28%) lead in revenue. Fitness is small (8.6%) but has the highest margin (51.2%). The Alpine Tent 4P has the lowest margin (37.1%).
- **Seasonality:** Revenue peaks in June and has a second spike in November. February is the weakest month. Weekends perform best.
- **Discounts:** Margin drops from 52.7% with no discount to 42.0% at 20% off.

## Recommendations
- Limit discounts above 15%, since they reduce margin sharply.
- Promote high-margin Fitness products and small accessories.
- Review pricing and costs for low-margin items such as the Alpine Tent 4P.
- Plan stock and marketing around the June and November peaks.
- Grow the weakest markets (Ireland, Finland, Switzerland, Belgium, Norway).

## Tools Used
- Power BI (data model, DAX measures, visuals)
- Microsoft Excel (data source)

## Files in this Repository
| File | Description |
|------|-------------|
| Sales_Data_Dashboard_PowerBI.pbix | Power BI dashboard file |
| Sales_Data.xlsx | Source dataset |
| Power BI Dashboard.mp4 | Dashboard walkthrough video |
| Dashboard.png.png | Dashboard screenshot |

## Author
**Sanjana R. Shinde**
GitHub: [sanjanarshinde](https://github.com/sanjanarshinde)
LinkedIn: [Sanjana R. Shinde](https://www.linkedin.com/in/sanjana-r-shinde-341785326)

