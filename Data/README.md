# Data

## Not included: three UN Comtrade downloads

Get these from https://comtradeplus.un.org and save them here with these names. Use annual data, imports, all partners, 2018 to 2024.

| File | Reporter | HS codes | Rows |
|---|---|---|---|
| `India_imports.csv` | India (699) | 2504, 2602, 2610, 2615, 2804, 2805, 2822, 2825, 2836, 7502, 7503, 8103, 8105, 8111, 8112 | 2,941 |
| `Machinery.csv` | India (699) | 8486 and its sub-codes 848610, 848620, 848630, 848640, 848690 | 812 |
| `Top_20_importers.csv` | 20 economies, below | Supplier detail for 2610, 2822, 7503, 8103, 8111; world totals only for the other ten | 10,784 |

The 20 economies are Australia, Belgium, Brazil, Canada, China, France, Germany, Indonesia, Italy, Japan, Malaysia, the Netherlands, Russia, Singapore, South Africa, South Korea, Thailand, the UK, the USA and Viet Nam.

`Machinery.csv` has a trailing comma on each row. The notebook handles it with `index_col=False`.

## Included

**`india_hs6_metrics.csv`** holds measures I calculated from 6-digit Comtrade data for 16 items, retrieved on 25 December 2026: import value, HHI, China's share, number of suppliers with at least 1%, and the top two suppliers. To rebuild it, query UN Comtrade's public API for reporter 699, imports, one year at a time. Use rows where `partner2Code`, `motCode` and `mosCode` are 0 and `customsCode` is `C00`.

Suppliers marked `Taiwan*` are reported by Comtrade as "Other Asia, nes". Lines under $1M are kept but not flagged, because one shipment can change them completely.

**`Import_dependency.csv`** holds the Ministry of Mines' 2020 import dependence for 15 minerals. It has no rare-earth entry.
