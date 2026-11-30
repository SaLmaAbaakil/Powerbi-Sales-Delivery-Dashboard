# Sales, Customers and Delivery Performance — Power BI Dashboard

Academic Business Intelligence project (Master Data Engineering and Artificial Intelligence, 2026/2027) analyzing B2B sales, customer concentration, and delivery performance across six regions in France (2017–2018).

## Project Overview

This repository brings together the Power BI dashboard and its accompanying technical report justifying visual choices, analytical findings, and operational limitations across three connected pages:

- **Page 1 — Business Performance**: Tracks overall commercial health through KPI cards (**105.5M** total revenue, **39.37M** gross margin, **5,451** transactions, and a **37.31%** margin rate), product profitability, channel contribution (*Wholesaler*, *Retailer*, *Export*), top 8 products, quarterly/monthly sales evolution, and regional/geographic sales distribution.
- **Page 2 — Customer Intelligence**: Examines active customer count (**50** customers across **5,451** orders), regional customer distribution (*Treemap*), top 10 customers by revenue, and the relationship between order frequency and customer revenue (*Scatter chart*).
- **Page 3 — Delivery Performance**: Evaluates delivery predictability and delay impact using min (**3 days**), max (**18 days**), average (**10.5 days**), and late rate (**23.6%** of orders delivered after the **14-day** business threshold), alongside duration distribution (`Order Count` vs. `Delivery Delay`), channel breakdown, monthly trends, and regional averages.

## Key Insights

- **Stable Margins, Modest Top-Line Growth**: Gross margin remains steady around **37.31%**, while total revenue shows only slight growth between 2017 and 2018, making sales expansion a higher priority than margin optimization alone.
- **Diversified Top Tier & Frequency-Driven Value**: Revenue among the top 10 customers is closely grouped (roughly **2.3M** to **2.8M**), avoiding heavy reliance on a single account. Order frequency strongly aligns with total customer revenue.
- **Process-Wide Delivery Dispersion**: Delivery durations span **3 to 18 days** with **23.6%** late orders, while average times stay fairly consistent across regions, channels, and months—pointing to systemic process variability rather than a single regional or channel bottleneck.

## Repository Structure

```text
├── README.md
├── dashboard/
│   └── Sales_Delivery_BI.pbix
├── report/
│   └── Dashboard_report.pdf
└── latex/            # Optional: LaTeX source files and visual assets
```

## Notes & Limitations

- The dataset covers a two-year period (2017–2018) and does not include returns, cancellations, or payment records.
- Late delivery performance is evaluated using a **14-day** business threshold and reflects order counts rather than direct financial penalties.

## Author & Context

- **Author**: Selma Abaakil
- **Program**: Master in Data Engineering and Artificial Intelligence (IDIA), ENSA Taroudant — Ibn Zohr University (2026/2027)
- **Supervisor**: Prof. Anas El Attaoui