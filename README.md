# Sales Analytics Dashboard

**Stack:** Power BI · Power Query · DAX

A complete sales dashboard built from 49.5K transactions - 90.58M in total sales analyzed, with Electronics and Home Appliances driving about 96% of revenue.

## What it does

- Data cleaning in Power Query: fixing data types and resolving Excel values that were silently converted into dates.
- Star-schema data modeling: one fact table connected to Date, Product, Category, Country, Customer and Location dimensions.
- Multi-page report design: Sales Overview, Product and Customer pages.
- Bookmark-driven slide-out filter panel to keep the layout clean.
- Button navigation with custom hover and press states.
- Slicers and cross-visual filtering across month, product, sub-category, country and region.
- DAX measures for custom KPI formatting and calculations.
- Key visuals: donut, bar, column and line charts that tell one clear story.

## Dataset

Published on Kaggle: [Sales Dataset](https://www.kaggle.com/datasets/ahmedmohamedibrahim1/sales-dataset)

Schema highlights: orders with order/ship dates and delivery duration, ship mode, customer and geography (country, city, state, region), product hierarchy (category and sub-category), plus Sales, Quantity, Discount, COGS and Profit per line.

## Dashboard walkthrough

The full 5-page walkthrough is in [docs/sales-dashboard.pdf](docs/sales-dashboard.pdf), with page screenshots in [docs/](docs).

Case study on my portfolio: https://ahmedmohameddata.vercel.app/en/work/sales-analytics-dashboard
More of my data work: https://www.kaggle.com/ahmedmohamedibrahim1
