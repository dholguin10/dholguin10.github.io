# OM 621 Assignments: Transportation Cost Estimation and Forecasting

[View the full repository on GitHub](https://github.com/dholguin10/OM621-Assignments) · [Back to home](../)

**Diego Holguin · OM 621 · Fall 2026**

## Executive Summary

Callaway Golf ships clubs, balls, apparel, and accessories to retailers, golf courses, and customers around the world. Transportation invoices often arrive weeks or months after a shipment is delivered, so managers make budget decisions without knowing their true shipping costs.

Across three assignments, I worked through this problem from start to finish:

1. **Storytelling (Assignment 1):** I defined the audience (Callaway's supply chain leadership), the business problem, and the data needed, then wrote a 3-minute story and built a storyboard for a cost-forecasting dashboard.
2. **Python Notebook (Assignment 2):** Using about 209,000 transportation records from 2022 to 2024, I used pandas and plotnine to explore which sites and shipping modes drive the most activity, how long invoices take to arrive, and how costs change over time.
3. **Power BI Dashboard (Assignment 3):** I built a data model connecting shipment, site, and division data, then turned the analysis into an interactive four-page dashboard with a 12-month cost forecast, so managers can estimate expenses before invoices arrive.

**Key findings:**
- Total transportation costs rose from **$716M in 2022** to **$890M in 2023** and **$1,062M in 2024**, while the number of shipments stayed about the same, so each shipment is costing more on average.
- Invoices arrive between **1 and 120 days** after shipping, with a typical delay of about **12 days** and an average of about **21 days**.
- Invoice delays look nearly identical across the AMER, APAC, and EMEA regions.
- Site **US77 (Louisville)** handles far more transportation tasks than any other site and accounts for about **$1.24B** in costs. **Less-than-truckload** is the most used shipping mode.
- **Less Container Load** shipments have the longest and most unpredictable invoice delays, making them the hardest costs to budget for.
- Costs follow the same seasonal pattern every year: they climb from January through October or November, then drop sharply in December.

---

## Assignment 1: Story and Storyboard

- **Who:** Callaway's supply chain leadership, including the Chief Supply Chain Officer and the director of supply chain.
- **What:** Shipping invoices can take weeks or months to arrive, which makes it hard to know transportation costs right away and build accurate budgets.
- **How:** A dashboard that uses past shipping data to estimate transportation costs before invoices arrive.

### 3-Minute Story

> Callaway Golf ships products to retailers, golf courses, and customers across the United States and around the world. However, transportation invoices often arrive after the shipments have already been delivered. Because of this delay, managers do not always know their true transportation costs when making budgeting decisions.
>
> To solve this problem, Callaway can use a transportation cost forecasting dashboard. The dashboard would analyze historical shipment data and transportation costs to estimate future shipping expenses before invoices arrive. Managers could view transportation costs by product, carrier, and destination to better understand spending patterns.
>
> By having more accurate cost estimates, Callaway would improve budgeting, reduce surprises, and make better decisions about transportation and logistics.

### Storyboard

![Storyboard for the Callaway transportation cost case](https://raw.githubusercontent.com/dholguin10/OM621-Assignments/main/docs/storyboard.png)

| Step | Note |
|---|---|
| **Problem** | We don't know the final transportation cost until after the shipment. |
| **Importance** | Unexpected costs bring down profit. |
| **Data Collection** | Gather shipment, invoice, and cost data. |
| **Analysis** | See which factors influence transportation costs. |
| **Dashboard** | Create a dashboard to see expected costs before we have to pay. |
| **Results** | We are able to predict costs before invoices arrive. |

For the dashboard, I planned a clustered bar chart comparing actual and forecasted transportation costs side by side for each month.

📄 Full write-up: [Assignment 1 (PDF)](https://github.com/dholguin10/OM621-Assignments/blob/main/docs/Assignment%201.pdf)

---

## Assignment 2: Exploratory Analysis in Python

📓 Notebook: [assignment_2.ipynb](https://github.com/dholguin10/OM621-Assignments/blob/main/notebook/assignment_2.ipynb)

Using pandas and plotnine, I explored the transportation dataset through five questions. For each one, I made a basic "before" chart, then a refined "after" chart using techniques from class: highlighting the answer, removing clutter, reordering categories, faceting, log scales, and a colorblind-friendly palette.

| Question | What I found |
|---|---|
| **1. Data expectations** | The data covers most of the needs I listed in Assignment 1 (sites, modes, regions, dates, invoice amounts), but it doesn't include carrier, weight, or fuel price. |
| **2. Basic visuals** | Site **US77** places the most transportation tasks, and that stays true in every region. **Less-than-truckload** is the most used mode. |
| **3. Delay feature** | I created a `delay` column (invoice date minus shipping date). Delays range from 1 to 120 days, with a median around 12. The distribution looks nearly the same across regions, and delay has a positive relationship with invoice amount. |
| **4. Delay by mode** | A boxplot compares the center, spread, and outliers of delay for each shipping mode. |
| **5. Invoice time series** | Monthly totals show costs rising every year with a sharp drop each December. Several modes are growing while others stay flat. |

**Q2: Which site places the most transportation tasks?** US77 is highlighted in blue and the other sites are greyed out.

![Transportation tasks by manufacturing site](https://raw.githubusercontent.com/dholguin10/OM621-Assignments/main/plots/site_counts.png)

**Q3: How is delay distributed across regions?** The curves overlap almost completely, so region has little effect on delay.

![Invoice delay density by region](https://raw.githubusercontent.com/dholguin10/OM621-Assignments/main/plots/delay_density.png)

**Q5: What patterns appear in invoice amounts over time?** Faceting by mode with a trend line shows which modes are driving the growth.

![Monthly shipping cost by mode](https://raw.githubusercontent.com/dholguin10/OM621-Assignments/main/plots/monthly_shipping_mode.png)

All 12 refined charts are in [`plots`](https://github.com/dholguin10/OM621-Assignments/tree/main/plots).

---

## Assignment 3: Power BI Dashboard

📊 Dashboard file: [OM621_Assignment3.pbix](https://github.com/dholguin10/OM621-Assignments/blob/main/pbi/OM621_Assignment3.pbix)

The Transportation Cost Estimation and Forecasting dashboard is the "How" from my Assignment 1 storyboard. It shows managers where transportation money goes, which sites and modes have the longest invoice delays, and what monthly costs are likely to be over the next 12 months.

### ETL and Data Model

- **Extract:** Loaded three datasets: transportation data (2022–2024), site data, and division data.
- **Transform:** In Power Query, I renamed the `mode` values from codes like `less_container_load` to readable labels like "Less Container Load" for charts and legends.
- **Load:** Loaded all three tables with complete validity and no errors.
- **Model:** The transportation table connects to the site and division tables through many-to-one relationships, so site codes show as city names (for example, US77 → Louisville) and division codes show as division names.
- **DAX:** Added a calculated `Delay` column using `DATEDIFF` to count the days between the shipping date and the invoice date.

![Power BI data model](https://raw.githubusercontent.com/dholguin10/OM621-Assignments/main/pbi/data_model.png)

### Report Pages

**1. Overview:** Multi-row cards show total transportation cost and average delay for each site city, with a year slicer. A clustered bar chart breaks down invoice amounts by mode and region.

![Overview page](https://raw.githubusercontent.com/dholguin10/OM621-Assignments/main/pbi/dashboard_overview.png)

**2. Delay Analysis:** A bar chart of average delay by mode, with ±1 standard deviation error bars, and a small-multiples histogram of delay for each mode. Slicers filter by year, city, and division.

![Delay Analysis page](https://raw.githubusercontent.com/dholguin10/OM621-Assignments/main/pbi/dashboard_delay.png)

**3. Forecasting:** Monthly transportation cost across all historical months, plus a 12-month forecast with 12-month seasonality shown as a dashed line. Slicers filter by mode, city, and division.

![Forecasting page](https://raw.githubusercontent.com/dholguin10/OM621-Assignments/main/pbi/dashboard_forecast.png)

**4. Data, Terms, and Definitions:** Project overview, data sources, a glossary, additional resources, and contact information. An info button at the top right of every page links here.

### Key Insights

- **Louisville (US77)** carries the highest total transportation cost at about **$1.24B**, far more than any other site.
- Sites in **Chon Buri, Guangzhou, and Rotterdam** average about **27 days** between shipping and invoicing, compared with about **19 days** for Cincinnati and Louisville.
- **Less Container Load** has both the largest invoice amounts and the longest, most variable delays. Parcel modes are invoiced almost immediately.
- Monthly costs peak higher every year, and the forecast continues that upward trend into 2025, while keeping the yearly December drop.

To open the dashboard, download the `.pbix` file and open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows only).

---

## Repository Structure

```
├── data/
│   ├── assignment2/        Transportation dataset, 2022–2024
│   └── assignment3/        Transportation, site, and division data
├── docs/                   Assignment 1 write-up and storyboard
├── notebook/               Assignment 2 Python notebook
├── pbi/                    Assignment 3 Power BI dashboard, screenshots, and data model
└── plots/                  Assignment 2 charts exported from the notebook
```

**Tools:** Python (pandas, plotnine), Jupyter, Power BI

## References

- Course notebooks and materials, OM 621, CSU San Marcos
- Mark Leposky profile: https://www.crunchbase.com/person/mark-leposky-6c99
- Colorblind-friendly palette: https://www.reddit.com/r/gis/comments/1l2dgwt/ah_yes_does_anybody_actually_prefer_cividis/
