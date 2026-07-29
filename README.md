# Marketing Mix Model (MMM)

## Business Question
We spend across TV, Google, Facebook, and Email — which
channels actually drive sales, and how should the budget
be allocated?

## Why MMM Matters Now
Privacy changes (iOS updates, cookie deprecation) have
broken user-level tracking. MMM measures channel ROI from
aggregate data alone — no individual tracking required —
which is why the industry is returning to it.

## Tools Used
- Python
- Pandas / NumPy
- Scikit-learn (Linear Regression)
- Matplotlib

## Data
104 weeks (2 years) of weekly sales and ad spend across
4 channels: TV, Google, Facebook, Email.
Total spend: $3.27M | Total attributed sales: $6.88M

## Model
Linear regression of weekly sales on channel spend.
R-squared = 0.836 — the model explains 84% of weekly
sales variation and recovered the true channel effects
from noisy data.

## Channel ROI Findings
| Channel | Total Spend | Sales Driven | ROI |
|---|---|---|---|
| Email | $130K | $1.28M | 9.85x |
| Google | $1.03M | $2.32M | 2.24x |
| Facebook | $693K | $1.35M | 1.94x |
| TV | $1.41M | $1.94M | 1.37x |

## Key Insight
Email received only 4% of budget yet drove nearly as much
revenue as TV, which received 43% of budget. Email is 7x
more efficient per dollar than TV.

## Recommendation
Shift 20% of TV budget to Email, Google, and Facebook.

**Projected annual sales gain: $545,028 — same total
budget, allocated smarter.**

## Caveats
1. Email has saturation limits — its list size caps reach
2. TV builds awareness that feeds other channels
3. Recommend gradual reallocation tested over 2 quarters

## How to Run
1. Clone this repository
2. pip install pandas numpy scikit-learn matplotlib
3. Open marketing_mix_model.ipynb in Jupyter Notebook
4. Run all cells
