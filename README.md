# HDB Resale Price Analysis Dashboard (Power BI)

An interactive Power BI dashboard that helps property agents give evidence-based pricing advice on Singapore HDB resale flats, using about 181,000 resale transactions from 2017 to H1 2024.

Built as part of my Analytics for Decision-Making module.

![HDB Resale Price Analysis dashboard](images/dashboard.png)

## Business problem

HDB resale prices vary with location, flat characteristics and market timing, so buyers and sellers find it hard to judge whether an asking price is reasonable.

> How might property agents advise clients on prices in line with comparable transactions, by identifying how location, flat characteristics and transaction timing are associated with resale prices?

## Dataset

Singapore HDB resale flat transactions, January 2017 to June 2024 (181,262 rows).

| Field | Use |
|---|---|
| `resale_price` | Target variable and the benchmark for asking prices |
| `time` | Transaction month, grouped into year and quarter |
| `town` | Location, for comparing prices across towns |
| `flat_type` | Flat category (1-room to multi-generation) |
| `floor_area_sqm` | Flat size, used for price per sqm |
| `remaining_lease` | Lease years left, to assess the shorter-lease discount |

### Data preparation and derived fields

- Converted `time` to a date and grouped it by year and quarter.
- Converted the text field `remaining_lease` into numeric years and grouped it into five bands (`remaining_lease_group`).
- Added `floor_area_range`, which groups floor area into 20 sqm intervals.
- Added `price_per_sqm` = `resale_price` / `floor_area_sqm`.
- Used **median** prices throughout to reduce the influence of extreme values.

## Visualisations and key insights

| # | Visual | Insight |
|---|---|---|
| 1 | Line chart: median resale price by quarter | Prices held around S$396K to S$415K from 2017 to early 2020, then rose to about S$575K by H1 2024. Older sales are less representative of today's market. |
| 2 | Bar chart: median price per sqm by town | Central Area is about S$7,400/sqm against S$4,100/sqm in Woodlands, a gap of S$3,300/sqm even after adjusting for size. Compare flats within the same town. |
| 3 | Column chart: median price by floor area group | Median price rises from about S$338K (60 to <80 sqm) to S$788K (160 to <180 sqm). Groups above 200 sqm hold only 11 transactions, so read them with care. |
| 4 | Heatmap matrix: median price by flat type and remaining lease | The lease effect differs by flat type. 4-room flats with 81 to 90 years left sell higher than those with 61 to 70 years, but 5-room flats show the reverse. Look at both together. |

**Interactivity:** Town, Flat Type and Transaction Year slicers let an agent narrow the view to comparable transactions (for example, Woodlands 3-room flats in 2023). The Town slicer deliberately does not filter the price-per-sqm-by-town chart, so it stays a nationwide benchmark.

<details>
<summary>Individual charts</summary>

![Median resale price by quarter](images/fig1_price_trend.png)
![Median price per sqm by town](images/fig2_price_per_sqm_by_town.png)
![Median price by floor area group](images/fig3_floor_area.png)
![Median price by flat type and remaining lease](images/fig4_flat_type_lease.png)

</details>

## Proposed next steps

To assess whether a specific asking price (for example, S$750,000 for a 4-room flat in Tampines) is reasonable, the analysis proposes:

- **Regression tree** to estimate price with interpretable decision rules.
- **K-nearest-neighbours regression** to surface the most comparable past transactions.
- **What-if analysis** to test how the estimate changes when one input, such as remaining lease or floor area, varies.
- Extra variables worth collecting: walking distance to the nearest MRT station and renovation condition.

## Tools

- Microsoft Power BI Desktop (Power Query, DAX calculated columns, conditional formatting, slicers)

## How to open

1. Open on [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (Windows).
2. Download [`HDB_Resale_Price_Analysis.pbix`](HDB_Resale_Price_Analysis.pbix) from this repo.
3. Open it in Power BI Desktop and use the slicers on the right to filter.

Alternatively, the screenshots above show the full dashboard.

## Repository contents

```
├── HDB_Resale_Price_Analysis.pbix   Power BI report file
├── images/                          Dashboard and chart screenshots
└── README.md
```
