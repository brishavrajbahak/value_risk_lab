Chi-square - Contract vs Churn

## Counts
| Contract       | No   | Yes  |
|----------------|------|------|
| Month-to-month | 2220 | 1655 |
| One year       | 1306 | 166  |
| Two year       | 1637 | 48   |

## Churn rate within contract (row %)
| Contract       | No    | Yes   |
|----------------|-------|-------|
| Month-to-month | 57.3% | 42.7% |
| One year       | 88.7% | 11.3% |
| Two year       | 97.2% | 2.8%  |

## Test
- chi-square ≈ 1179.55
- df = 2 = (3 − 1) × (2 − 1)
- p ≈ 7.3e-257 (essentially 0)
- Expected counts all >> 5 (smallest about 391), so the chi-square approximation is fine.

## Decision
- p < 0.05, so reject H0.
- In this file, contract type and churn are associated.
- Month-to-month churns far more often than one-year or two-year.
- Under independence, month-to-month would have about 1030 churners (file has 1655) and two-year about 448 (file has 48).