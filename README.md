# marketing-dashboard-looker-studio

# Cross-Channel Marketing Executive Summary Dashboard

An interactive executive dashboard for cross-channel marketing performance,
built in Looker Studio on top of a synthetic dataset generated in Python.

**Live dashboard:** https://datastudio.google.com/reporting/393baa18-f26d-44a0-9757-abb4118d7684

## What this project shows
- Generation of a synthetic daily marketing dataset (5,475 records across
  2023) with 4 acquisition channels, 8 ad platforms, 15 campaigns and
  3 ad set tiers, including channel benchmarks and seasonal trends.
- A clean semantic data layer: additive base metrics (Impressions, Clicks,
  Video Views, Conversions, Spend) kept separate from calculated ratios (CTR,
  CPM, CPC, Conversion Rate), so values aggregate correctly under any filter.
- An interactive dashboard with global filters, 8 KPI scorecards with
  sparklines and period-over-period deltas, a smoothed monthly channel trend
  chart and heatmap performance tables.

## Tools
Python (Pandas, NumPy), Google Sheets, Looker Studio.

## Repository contents
- `generate_data.py`: script that creates the synthetic dataset. [Rename to your file]
- `data/marketing_data.csv`: the generated dataset. [Rename to your file]
- `images/`: screenshots of the dashboard.

## Notes
All data is synthetic and was generated for demonstration purposes.
