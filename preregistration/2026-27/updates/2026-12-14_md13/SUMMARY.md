# Rolling update after matchday 13 (data up to 2026-12-14)

Generated automatically by `analysis/update.py`: frozen code (verified against MANIFEST.sha256), new data only.

## The frozen 8 Oct forecast, graded on matchdays 5–13 (81 matches)

| | RPS | Brier | Log loss | Accuracy |
|---|---|---|---|---|
| Glass box (Dixon-Coles) | 0.2070 | 0.5916 | 0.9888 | 56% |
| GBM (Elo + form) | 0.2089 | 0.5923 | 0.9946 | 53% |
| Bookmakers (avg. closing odds) | 0.2076 | 0.5926 | 0.9928 | 54% |
| Base rates | 0.2314 | 0.6363 | 1.0538 | 47% |

Lower is better for RPS (primary metric), Brier and log loss. Small samples are noisy: with fewer than ~100 matches, differences of 0.01 RPS are not meaningful.

## How the season forecast has moved since the freeze

| Team | Title (8 Oct → now) | Top 4 | Relegation | Exp. points |
|---|---|---|---|---|
| Bayern Munich | 81% → 60% | 100% → 99% | 0% → 0% | 80 → 73 |
| Dortmund | 14% → 21% | 90% → 91% | 0% → 0% | 69 → 68 |
| Leverkusen | 3% → 15% | 63% → 89% | 0% → 0% | 61 → 67 |
| Freiburg | 0% → 2% | 24% → 45% | 0% → 0% | 52 → 58 |
| RB Leipzig | 1% → 1% | 37% → 44% | 0% → 0% | 55 → 57 |
| Stuttgart | 0% → 0% | 31% → 10% | 0% → 0% | 54 → 50 |
| Ein Frankfurt | 0% → 0% | 9% → 6% | 2% → 0% | 47 → 49 |
| Augsburg | 0% → 0% | 7% → 4% | 3% → 0% | 45 → 47 |
| Werder Bremen | 0% → 0% | 4% → 2% | 5% → 1% | 43 → 46 |
| Elversberg | 0% → 0% | 10% → 4% | 13% → 2% | 42 → 45 |
| Hoffenheim | 0% → 0% | 6% → 2% | 4% → 1% | 44 → 45 |
| Mainz | 0% → 0% | 13% → 1% | 1% → 2% | 48 → 43 |
| FC Koln | 0% → 0% | 1% → 1% | 17% → 2% | 38 → 42 |
| Hamburg | 0% → 0% | 1% → 0% | 28% → 9% | 35 → 38 |
| Paderborn | 0% → 0% | 2% → 0% | 37% → 18% | 33 → 36 |
| M'gladbach | 0% → 0% | 1% → 0% | 25% → 42% | 35 → 30 |
| Union Berlin | 0% → 0% | 0% → 0% | 33% → 60% | 33 → 28 |
| Schalke 04 | 0% → 0% | 2% → 0% | 31% → 62% | 35 → 28 |
