# Rolling update after matchday 11 (data up to 2026-11-30)

Generated automatically by `analysis/update.py`: frozen code (verified against MANIFEST.sha256), new data only.

## The frozen 8 Oct forecast, graded on matchdays 5–11 (63 matches)

| | RPS | Brier | Log loss | Accuracy |
|---|---|---|---|---|
| Glass box (Dixon-Coles) | 0.2004 | 0.5968 | 0.9948 | 57% |
| GBM (Elo + form) | 0.2044 | 0.6018 | 1.0105 | 54% |
| Bookmakers (avg. closing odds) | 0.2038 | 0.6037 | 1.0090 | 57% |
| Base rates | 0.2266 | 0.6427 | 1.0642 | 46% |

Lower is better for RPS (primary metric), Brier and log loss. Small samples are noisy: with fewer than ~100 matches, differences of 0.01 RPS are not meaningful.

## How the season forecast has moved since the freeze

| Team | Title (8 Oct → now) | Top 4 | Relegation | Exp. points |
|---|---|---|---|---|
| Bayern Munich | 81% → 76% | 100% → 99% | 0% → 0% | 80 → 76 |
| Dortmund | 14% → 12% | 90% → 85% | 0% → 0% | 69 → 67 |
| Leverkusen | 3% → 6% | 63% → 74% | 0% → 0% | 61 → 64 |
| RB Leipzig | 1% → 6% | 37% → 74% | 0% → 0% | 55 → 63 |
| Freiburg | 0% → 1% | 24% → 31% | 0% → 0% | 52 → 56 |
| Stuttgart | 0% → 0% | 31% → 16% | 0% → 0% | 54 → 52 |
| Werder Bremen | 0% → 0% | 4% → 7% | 5% → 0% | 43 → 49 |
| Ein Frankfurt | 0% → 0% | 9% → 5% | 2% → 0% | 47 → 48 |
| Augsburg | 0% → 0% | 7% → 3% | 3% → 1% | 45 → 46 |
| Mainz | 0% → 0% | 13% → 1% | 1% → 2% | 48 → 42 |
| Hoffenheim | 0% → 0% | 6% → 1% | 4% → 3% | 44 → 42 |
| FC Koln | 0% → 0% | 1% → 1% | 17% → 4% | 38 → 41 |
| Hamburg | 0% → 0% | 1% → 0% | 28% → 8% | 35 → 39 |
| Paderborn | 0% → 0% | 2% → 1% | 37% → 10% | 33 → 39 |
| Elversberg | 0% → 0% | 10% → 0% | 13% → 18% | 42 → 36 |
| M'gladbach | 0% → 0% | 1% → 0% | 25% → 34% | 35 → 32 |
| Union Berlin | 0% → 0% | 0% → 0% | 33% → 42% | 33 → 31 |
| Schalke 04 | 0% → 0% | 2% → 0% | 31% → 77% | 35 → 25 |
