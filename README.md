# Global Sales Performance Dashboard (Power BI)

An interactive **Power BI** dashboard that analyses company sales and profit across customer segments, countries and time (2013–2014). It comes with a short written report of insights and recommendations.

_Capstone project for the Data Analyst course at Axcentra._

![Dashboard](images/dashboard.png)

🎥 **Demo video:** _add your YouTube or Google Drive link here_

## Screenshots
| Filtered: Channel Partners in Canada | Tooltip with Year → Month drill-down |
|---|---|
| ![Filtered view](images/filtered_view.png) | ![Tooltip and drill-down](images/tooltip_drilldown.png) |

When filtered to **Channel Partners in Canada**, sales drop to 491.16K, but the profit margin rises to **73.1%**, much higher than the overall 14.2%.

## Dashboard features
- **KPI cards:** Total Sales, Total Profit, Profit Margin and Total Units Sold
- **Sales by Segment:** Government, Small Business, Enterprise, Midmarket, Channel Partners
- **Sales by Country:** United States, Canada, France, Germany, Mexico
- **Monthly Sales Trend** from Sep 2013 to Dec 2014
- **Interactive slicers** for Year/Month, Segment and Country
- **Tooltips and drill-down** on the date hierarchy (Year → Month)

## How it was built
This project was built **entirely in Power BI Desktop**, so there's no Python or SQL code:
1. Imported the dataset into Power BI and checked the data types (dates, numbers).
2. Created measures for **Total Sales, Total Profit, Profit Margin** (Profit ÷ Sales) and **Total Units**.
3. Built the visuals: KPI cards, bar charts by segment and country, and a monthly line chart.
4. Added slicers and a date hierarchy so the whole dashboard filters together.
5. Summarised the findings in a short report (PDF).

## Key insights
- **Total Sales of 118.73M** and **Total Profit of 16.89M**, a **14.2% profit margin**, from **1.13M units** sold.
- **Government** is the largest segment by revenue, followed by **Small Business** and **Enterprise**.
- **Midmarket and Channel Partners** bring in much less revenue, which makes them possible growth areas.
- The **United States and Canada** lead in sales, and **Mexico** has the lowest.
- Monthly sales **fluctuate, with clear peaks in late 2014**, which suggests seasonal or campaign-driven growth.

## Recommendations
- Strengthen the underperforming segments (Midmarket and Channel Partners).
- Investigate what caused the late-2014 sales spikes and repeat what worked.
- Explore ways to grow revenue in lower-performing countries.
- Keep optimising profit margin while maintaining sales volume.

## Files
| File | Description |
|---|---|
| `Global_Sales_Performance_Dashboard.pbix` | The Power BI dashboard (includes the data model) |
| `Global_Sales_Performance_Report.pdf` | 2-page report: overview, process, insights, recommendations |
| `images/dashboard.png` | Dashboard screenshot |

## How to open
Install **Power BI Desktop** (free, Windows) and open `Global_Sales_Performance_Dashboard.pbix`.

## Dataset
Microsoft's public **"Financial Sample"** dataset for Power BI (sales, profit, units, segment, country, date).

## Tools
Power BI Desktop · DAX measures · Microsoft Word (report)
