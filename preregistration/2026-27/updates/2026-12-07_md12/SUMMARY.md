# Rolling update after matchday 12 (data up to 2026-12-07)

Generated automatically by `analysis/update.py`: frozen code (verified against MANIFEST.sha256), new data only.

## The frozen 8 Oct forecast, graded on matchdays 5–12 (72 matches)

| | RPS | Brier | Log loss | Accuracy |
|---|---|---|---|---|
| Glass box (Dixon-Coles) | 0.1999 | 0.5851 | 0.9784 | 57% |
| GBM (Elo + form) | 0.2030 | 0.5890 | 0.9902 | 54% |
| Bookmakers (avg. closing odds) | 0.2036 | 0.5923 | 0.9924 | 57% |
| Base rates | 0.2283 | 0.6371 | 1.0557 | 47% |

Lower is better for RPS (primary metric), Brier and log loss. Small samples are noisy: with fewer than ~100 matches, differences of 0.01 RPS are not meaningful.

## How the season forecast has moved since the freeze

| Team | Title (8 Oct → now) | Top 4 | Relegation | Exp. points |
|---|---|---|---|---|
| Bayern Munich | 81% → 76% | 100% → 100% | 0% → 0% | 80 → 76 |
| Dortmund | 14% → 13% | 90% → 90% | 0% → 0% | 69 → 67 |
| Leverkusen | 3% → 7% | 63% → 81% | 0% → 0% | 61 → 64 |
| RB Leipzig | 1% → 2% | 37% → 62% | 0% → 0% | 55 → 60 |
| Freiburg | 0% → 0% | 24% → 30% | 0% → 0% | 52 → 55 |
| Stuttgart | 0% → 0% | 31% → 10% | 0% → 0% | 54 → 49 |
| Ein Frankfurt | 0% → 0% | 9% → 8% | 2% → 0% | 47 → 49 |
| Werder Bremen | 0% → 0% | 4% → 6% | 5% → 0% | 43 → 48 |
| Augsburg | 0% → 0% | 7% → 5% | 3% → 0% | 45 → 47 |
| Mainz | 0% → 0% | 13% → 3% | 1% → 1% | 48 → 46 |
| Hoffenheim | 0% → 0% | 6% → 1% | 4% → 3% | 44 → 42 |
| Hamburg | 0% → 0% | 1% → 1% | 28% → 4% | 35 → 41 |
| Elversberg | 0% → 0% | 10% → 2% | 13% → 6% | 42 → 41 |
| Paderborn | 0% → 0% | 2% → 1% | 37% → 8% | 33 → 40 |
| FC Koln | 0% → 0% | 1% → 1% | 17% → 6% | 38 → 39 |
| M'gladbach | 0% → 0% | 1% → 0% | 25% → 38% | 35 → 31 |
| Union Berlin | 0% → 0% | 0% → 0% | 33% → 55% | 33 → 29 |
| Schalke 04 | 0% → 0% | 2% → 0% | 31% → 80% | 35 → 24 |
