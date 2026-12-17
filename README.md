# Freight through the ports of Vaasa and Pori, 2016–2026

An analysis of official open data on international sea freight through two west-coast Finnish ports, **Vaasa** and **Pori**, compared with **Pietarsaari** and **Kokkola**.

## Questions

1. How much cargo goes through Vaasa and Pori, and how has it changed since 2016?
2. Are they mainly export or import ports, and which goods do they handle?
3. How important are forest industry exports (paper, pulp, sawn wood) compared with Pietarsaari and Kokkola?
4. Is there a seasonal pattern over the year?

## Data

[Statistics Finland](https://stat.fi/en/statistics/uvliik), *International sea transport by port and commodity group, monthly* (table 12is, January 2016 to the latest month), downloaded through the open PxWeb API. The data comes from the PortNet system. Licence: CC BY 4.0.

- 4 ports: Vaasa, Pori, Pietarsaari, Kokkola
- 16 commodity groups (paper, wood pulp, sawn wood, oil products, general cargo, …)
- Imports and exports, in tonnes, per month

## Key findings

Data: January 2016 to October 2026. Trends use full years (2016–2025).

| Port | Cargo 2016 → 2025 (million t) | Change | Jan–Oct 2026 vs 2025 | Exports share 2025 | Largest goods group 2025 | Forest products in exports 2025 |
|---|---|---|---|---|---|---|
| Vaasa | 1.05 → 0.94 | −11% | −8% | 35% | Oil products | 17% |
| Pori | 2.87 → 2.90 | +1% | +3% | 48% | Ores and concentrates | 16% |
| Pietarsaari | ~0.84 → ~1.30 | ~+55% | −40% | 59% | Timber (imports) | 93% |
| Kokkola | ~6.2 → ~2.9 | ~−53% | +2% | 44% | Ores and concentrates | 0% |

1. **Pori is about three times as big as Vaasa.** Pori handled 2.9 million tonnes in 2025 and stayed roughly level since 2016, with a peak of about 4.4 Mt in 2022. Vaasa handled 0.94 Mt, 11% less than in 2016, and is down another 8% in January–October 2026.
2. **Vaasa is an import port; Pori is balanced.** Imports were 65% of Vaasa's cargo in 2025, mostly oil products and metals. Pori was close to half and half, led by ores and concentrates, oil products and chemicals.
3. **Pietarsaari is a forest industry port.** 93% of its exports in 2025 were forest products: about 426,000 t of wood pulp, 227,000 t of sawn wood and 65,000 t of paper. Its biggest goods group overall is timber, which comes in as imports: raw wood in, pulp, sawn wood and paper out.
4. **Pietarsaari has dropped sharply in 2026.** January–October 2026 cargo was 40% lower than in the same months of 2025 (0.68 vs 1.14 million tonnes). This is the biggest change of the four ports and would be worth looking into with monthly data by goods group.
5. **Kokkola more than halved.** Kokkola went from 7.0 Mt at its 2017 peak to 2.9 Mt in 2025, with the largest fall in 2022. Kokkola has long handled bulk cargo such as ores, so a plausible explanation is the drop in trade with Russia from 2022, but this data alone doesn't show the cause.
6. **Autumn is the busiest season.** October was the busiest month on average for both Vaasa (about 13% above an average month) and Pori (about 21% above, with December just as busy). Winter is the quietest: January for Vaasa and February for Pori (both about 20% below average), which fits ice and winter navigation limits on the Gulf of Bothnia.

**Data note:** Pietarsaari's paper exports are almost zero up to 2018 and then jump to over 40,000 t in 2019. This may partly reflect how cargo was classified (for example as *general cargo* before), not only a real change.

## Charts

| | |
|---|---|
| ![Tonnes per year](results/1_tonnes_per_year.png) | ![Goods by port](results/2_goods_by_port.png) |
| ![Paper exports](results/3_paper_exports.png) | ![Seasonality](results/4_seasonality.png) |

## Method

1. **Download** the table with the PxWeb API: read the table's variables, then query the four ports, all commodity groups, imports and exports, all months.
2. **Clean:** convert month codes to dates, treat missing values as 0, and check that the 16 commodity groups add up to the published total.
3. **Analyse** with pandas: yearly totals (full years only), this year so far versus the same months last year, import/export shares, top commodity groups, forest product exports, and a seasonal index (100 = average month).
4. **Export** all tables to one Excel workbook.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook vaasa_pori_port_freight.ipynb
```

Choose **Run All**. The data downloads in a few seconds and is saved to `data/sea_transport.csv`. To get the newest month, delete that file and run again.

## Outputs (`results/`)

| File | Contents |
|---|---|
| `port_freight_summary.xlsx` | All tables in one Excel workbook, plus the raw data |
| `key_findings.txt` | The main results as sentences |
| `1_tonnes_per_year.png` … `4_seasonality.png` | Charts |

## Limitations

- Foreign sea traffic only; domestic shipping between Finnish ports is not included.
- Commodity groups are broad, so some forest products may be counted in other groups such as *General cargo*.
- The latest year is incomplete, so trends use full years only.
- Tonnes don't show the value of the cargo or the number of ships.

## Tools

Python · pandas · Matplotlib · requests (PxWeb API) · Excel (openpyxl)
