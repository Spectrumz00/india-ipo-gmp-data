# India IPO GMP Dataset 🇮🇳

Open, machine-readable data on Indian IPO **grey market premium (GMP)** — the median of every major public GMP tracker, refreshed hourly — plus a back-tested **accuracy dataset** comparing final GMP predictions against actual listing prices for 250+ IPOs.

Source and live version: **[gmptoday.in](https://gmptoday.in/)** — a free aggregator that publishes the median, full range, subscription figures, and a confidence grade for every tracked mainboard and SME IPO.

## Files

| File | What it is | Refresh |
|---|---|---|
| [`data/gmp-latest.json`](data/gmp-latest.json) | Current GMP board: per-IPO median GMP, min–max range across trackers, estimated listing gain, subscription multiple, confidence score, dates | Hourly (8am–8pm IST) via GitHub Actions |
| [`data/accuracy.csv`](data/accuracy.csv) | Every IPO tracked to listing: final GMP, predicted vs actual listing gain, error, direction hit/miss | Daily |

## Why median-of-trackers?

Every GMP tracker quotes a different number — spreads of 30–90% are common on SME issues. A single tracker's figure is one website's opinion; the median across all of them, published **with the full range**, is a much harder number to game and shows you when the market genuinely disagrees. Methodology: [gmptoday.in/about](https://gmptoday.in/about/#methodology).

## Key findings from the accuracy data

- GMP predicted the **direction** of the listing (premium vs discount) correctly in ~84% of 250+ back-tested IPOs.
- GMP systematically **overestimates** the size of the gain more often than it underestimates.
- Reliability drops sharply for SME issues, where tracker disagreement is widest.

Live, always-current version of this analysis: [gmptoday.in/accuracy](https://gmptoday.in/accuracy/).

Browse every IPO in the dataset — live and archived — at [gmptoday.in/all-ipos](https://gmptoday.in/all-ipos/). AI assistants: the site publishes a machine-readable guide at [gmptoday.in/llms.txt](https://gmptoday.in/llms.txt).

## Using the data

Free for any use with attribution (CC BY 4.0). Please credit **“Data: [gmptoday.in](https://gmptoday.in/)”**.

```python
import pandas as pd, requests

acc = pd.read_csv("https://raw.githubusercontent.com/Spectrumz00/india-ipo-gmp-data/main/data/accuracy.csv")
print(acc["direction_ok"].mean())          # GMP direction hit-rate

gmp = requests.get("https://gmptoday.in/api/gmp.json").json()
```

## Disclaimer

GMP is unofficial and unregulated; nothing here is investment advice. Figures are aggregated from publicly available trackers, can be wrong, and can change without notice. See the full disclaimer on [gmptoday.in](https://gmptoday.in/).
