# India's Building Chip Fabs. So Who's Feeding Them?

India is putting serious money into making chips. I was watching China. The supply that broke came from Qatar.

This project asks which inputs it buys mostly from one country, whether that changes over time, and whether a model can warn us early.

It uses seven years of UN trade data (2018 to 2024) covering 16 broad input groups and 16 specific items inside them.

![India's supplier concentration by input, 2024](figures/exhibit_1_chokepoints.png)

## What I found

**1. Six of sixteen input groups rest on one dominant supplier.**

| Input | Main supplier | Share | HHI | Imports, 2024 | Years flagged, of 7 |
|---|---|---|---|---|---|
| Manganese metal | China | 94% | 0.890 | $109.2M | 7 |
| Chip and solar machinery | China | 80% | 0.649 | $1,025.6M | 4 |
| Rare earths and alkali metals | China | 75% | 0.571 | $68.0M | 7 |
| Cobalt oxides | Finland | 68% | 0.503 | $8.9M | 3 |
| Tantalum | China | 67% | 0.477 | $2.4M | 1 |
| Manganese ore | South Africa | 56% | 0.454 | $1,105.6M | 2 |

The first three hold under all 20 combinations of cut-offs I tested. The others are more sensitive.

**2. Looking only for China misses real chokepoints.** My first version flagged an input only if China was the dominant supplier. At a finer level, the code that includes helium relied on Qatar for 70% to 92% of imports in every year. In early March 2026, [Qatar's main helium hub went largely offline](https://www.forbes.com/sites/tiriasresearch/2026/04/07/helium-crisis-tightens-grip-on-global-chip-supply-chain/). The current rule looks for any dominant supplier. This is one case found after the event, not proof that the screen predicts.

![Qatar's share of India's rare-gas imports](figures/exhibit_2_helium.png)

**3. The early-warning model isn't worth using.** It got 88.3% of 2024 cases right. Assuming nothing changes gets 87.4%, a difference of one case in 103. Of seven inputs that newly became concentrated, it caught two.

**4. Broad trade codes can mislead.** India's "silicon" code was worth $439M in 2024. Silicon of 99.99% purity or better was about $31,000 of that.

**5. Much of this may be solar, not chips.** Machinery imports grew eighteenfold while India's first commercial fab was still being built. [Shipment records](https://www.volza.com/p/cell/import/import-in-india/hsn-code-8486/) show solar cell equipment under the same code, and trade data cannot separate the two.

## How the screen works

An input is a **chokepoint** when all three are true:
1. **HHI is 0.35 or more.** HHI is the sum of squared supplier shares, and 1 means a single supplier.
2. **One country supplies at least half.**
3. **India imports at least half of what it uses.**

At the finer 6-digit level there is no dependence data, so I use the first two tests and require at least $1M of imports.

## What changed from earlier versions

| Before | Now |
|---|---|
| Machinery counted twice ($2.05B) | $1.03B, using the 4-digit total only |
| Only China could trigger a chokepoint | Any dominant supplier can |
| "No change" baseline reported as 67% | 87.4%. The 67% was the score for always guessing "concentrated" |
| Comparison data described as covering the same inputs | It has supplier detail for 5 of the 16 |
| "r = 0.93, concentration is permanent" | Mostly differences between inputs. For the same input over time, r = 0.24 |
| China's share "drives" concentration | Largely arithmetic, because that share is part of HHI |
| Composite risk score, Monte Carlo and 2027 forecast (first release) | Removed: they relied on weights and assumptions I could not support |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook CEWS_Analysis.ipynb
```

The raw Comtrade files are not included. [Data/README.md](Data/README.md) lists the exact selections. The notebook checks that supplier rows add up to the reported totals before it calculates anything.

```
CEWS_Analysis.ipynb          # full analysis with outputs
Data/README.md               # where each file comes from
Data/india_hs6_metrics.csv   # calculated 6-digit measures, 2018-2024
Data/Import_dependency.csv   # Ministry of Mines figures, 2020
figures/                     # five exhibits
results/                     # every results table as CSV
```

## Limits

- Trade data shows who shipped the goods, not where they were mined or refined.
- The data ends in 2024, when India had no commercial fab running. It shows what India bought then, not what a working fab needs.
- Import dependence is from 2020. The ministry's table has no rare-earth entry, so I use its strontium figure, which shares the code. Machinery at 100% is my assumption.
- The cut-offs are judgement calls. The notebook shows how results move when they change.

## Sources

- [UN Comtrade](https://comtradeplus.un.org/), annual imports, 2018 to 2024. 6-digit data retrieved 25 December 2026.
- Ministry of Mines, Government of India: import dependence of critical minerals, 2020.
- Forbes, 7 April 2026, on the helium disruption. Volza, on shipment descriptions under HS 8486 and 3818.

## Author

Anand Vardhan Shukla · MBA (Business Analytics), BITS Pilani
