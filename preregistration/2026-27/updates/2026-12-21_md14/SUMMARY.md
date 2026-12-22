# Rolling update after matchday 14 (data up to 2026-12-21)

Generated automatically by `analysis/update.py`: frozen code (verified against MANIFEST.sha256), new data only.

## The frozen 8 Oct forecast, graded on matchdays 5–14 (90 matches)

| | RPS | Brier | Log loss | Accuracy |
|---|---|---|---|---|
| Glass box (Dixon-Coles) | 0.2040 | 0.5848 | 0.9786 | 57% |
| GBM (Elo + form) | 0.2046 | 0.5833 | 0.9796 | 54% |
| Bookmakers (avg. closing odds) | 0.2004 | 0.5768 | 0.9710 | 57% |
| Base rates | 0.2287 | 0.6307 | 1.0463 | 49% |

Lower is better for RPS (primary metric), Brier and log loss. Small samples are noisy: with fewer than ~100 matches, differences of 0.01 RPS are not meaningful.

## How the season forecast has moved since the freeze

| Team | Title (8 Oct → now) | Top 4 | Relegation | Exp. points |
|---|---|---|---|---|
| Bayern Munich | 81% → 64% | 100% → 99% | 0% → 0% | 80 → 74 |
| Leverkusen | 3% → 19% | 63% → 91% | 0% → 0% | 61 → 68 |
| Dortmund | 14% → 13% | 90% → 86% | 0% → 0% | 69 → 66 |
| Freiburg | 0% → 2% | 24% → 51% | 0% → 0% | 52 → 60 |
| RB Leipzig | 1% → 2% | 37% → 53% | 0% → 0% | 55 → 60 |
| Stuttgart | 0% → 0% | 31% → 5% | 0% → 0% | 54 → 49 |
| Augsburg | 0% → 0% | 7% → 4% | 3% → 0% | 45 → 48 |
| Hoffenheim | 0% → 0% | 6% → 3% | 4% → 0% | 44 → 47 |
| Ein Frankfurt | 0% → 0% | 9% → 3% | 2% → 0% | 47 → 47 |
| Werder Bremen | 0% → 0% | 4% → 2% | 5% → 1% | 43 → 45 |
| Elversberg | 0% → 0% | 10% → 2% | 13% → 2% | 42 → 44 |
| FC Koln | 0% → 0% | 1% → 1% | 17% → 2% | 38 → 42 |
| Mainz | 0% → 0% | 13% → 1% | 1% → 2% | 48 → 42 |
| Hamburg | 0% → 0% | 1% → 0% | 28% → 7% | 35 → 38 |
| Paderborn | 0% → 0% | 2% → 0% | 37% → 19% | 33 → 35 |
| Schalke 04 | 0% → 0% | 2% → 0% | 31% → 44% | 35 → 30 |
| M'gladbach | 0% → 0% | 1% → 0% | 25% → 52% | 35 → 29 |
| Union Berlin | 0% → 0% | 0% → 0% | 33% → 71% | 33 → 26 |
