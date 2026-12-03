# Swiss Pillar 3a (Säule 3a / 3e pilier) Cantonal & Municipal Tax Benchmark — 2026

[![DOI](https://zenodo.org/badge/github/1481737113.svg)](https://doi.org/10.5281/zenodo.24772499)

Open, machine-readable benchmark dataset covering **all 26 Swiss cantons** and **69 Swiss municipalities** under the **2026 BVV 3 / OPP 3 Pillar 3a retroactive buy-in (Einkauf) reform**.

- **DOI (Zenodo Archive)**: [10.5281/zenodo.24772499](https://doi.org/10.5281/zenodo.24772499)
- **Interactive Calculator (DE / FR / EN)**: [https://3acalc.ch/](https://3acalc.ch/)
- **Open Data Hub & Methodology**: [https://3acalc.ch/daten/](https://3acalc.ch/daten/)
- **26 Cantons Comparison**: [https://3acalc.ch/vergleich/](https://3acalc.ch/vergleich/)
- **License**: [CC BY 4.0](LICENSE)

---

## What's Included

| File | Records | Description |
| :--- | ---: | :--- |
| `data/swiss-pillar-3a-cantons-2026.csv` | 182 rows | 26 Swiss cantons × 7 taxable income brackets (CHF 50k–300k): single & married marginal tax rates, 2026 double buy-in (CHF 14,516) tax savings, CHF 100k capital withdrawal tax rate, and church tax add-on. |
| `data/swiss-pillar-3a-cantons-2026.json` | 26 cantons | Complete structured JSON benchmark with metadata, statutory 2026 contribution caps, and per-canton tax curves. |
| `data/swiss-pillar-3a-municipalities-2026.csv` | 69 rows | Major Swiss municipalities with postal code (`plz`), relative capital multiplier (`Steuerfuss`), tax profile tier, and direct calculator link. |

## Key 2026 Statutory Parameters (BVV 3 / OPP 3)

- **Standard employed cap (with BVG / Pillar 2)**: CHF 7,258 / year
- **Self-employed cap (without BVG)**: 20% of net earned income, up to CHF 36,288 / year
- **2026 Retroactive Buy-In (Einkauf)**: First tax year allowing catch-up contributions for 2025 contribution gaps (up to CHF 14,516 combined regular + catch-up deduction in 2026).

## Data Dictionary (`swiss-pillar-3a-cantons-2026.csv`)

- `canton_code`: Two-letter Swiss canton code (`ZH`, `GE`, `ZG`, etc.)
- `canton_name_de`, `canton_name_fr`, `canton_name_en`: Localized canton names
- `capital_de`, `region`, `tax_tier`: Cantonal capital, linguistic region, and relative tax tier
- `taxable_income_chf`: Reference taxable income in CHF
- `single_marginal_rate_pct` / `married_marginal_rate_pct`: Combined federal + cantonal + municipal marginal income tax rate (%)
- `single_savings_2026_double_14516_chf` / `married_savings_2026_double_14516_chf`: Estimated tax savings (CHF) for a combined CHF 14,516 contribution (regular 2026 + 2025 gap buy-in)
- `capital_withdrawal_tax_100k_pct`: Indicative effective tax rate (%) on a CHF 100,000 Pillar 3a lump-sum withdrawal
- `church_tax_addon_pp`: Typical church tax add-on in percentage points
- `source_url`: Per-canton interactive breakdown on [3aCalc.ch](https://3acalc.ch/)

## Quick Start (Python)

```python
import pandas as pd

cantons = pd.read_csv("data/swiss-pillar-3a-cantons-2026.csv")
# Top 5 cantons by Pillar 3a tax savings at CHF 100,000 taxable income (single)
top = (
    cantons[cantons["taxable_income_chf"] == 100000]
    .sort_values("single_savings_2026_double_14516_chf", ascending=False)
    [["canton_code", "canton_name_en", "single_marginal_rate_pct", "single_savings_2026_double_14516_chf"]]
    .head(5)
)
print(top.to_string(index=False))
```

## Citation

If you use this dataset in research, journalism, or financial modeling, please attribute **3aCalc.ch** (CC BY 4.0) or use the `CITATION.cff` file in this repository:

> 3aCalc.ch (2026). *Swiss Pillar 3a Cantonal & Municipal Tax Benchmark Dataset (2026)*. Available at https://3acalc.ch/daten/

## Disclaimer

For informational and analytical modeling purposes only; not individualized tax or investment advice. Always verify final municipal multipliers (`Steuerfuss`) with your local cantonal tax office (ESTV / cantonal Steueramt).
