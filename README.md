# Financial Performance & Marketing ROI by Country (SQL)

Project from the **TripleTen Data Analyst** program. Using SQL, I aggregated revenue, product costs and marketing campaign spend by sales territory to compare **gross profit, margin and marketing ROI across 6 countries**, and summarized the results in a dashboard and an executive summary.

## Tools
- SQL (aggregations and calculated metrics by territory)
- Google Sheets (results dashboard and executive summary)

## Metrics
- **Gross profit** = revenue − product costs
- **Margin %** = gross profit / revenue
- **ROI %** = gross profit / campaign cost

## Results
| Country | Revenue | Product costs | Campaign cost | Gross profit | Margin | ROI |
|---|---|---|---|---|---|---|
| United States | $3,353,939.92 | $1,899,471.33 | $1,920,000.00 | $1,454,468.60 | 43.37% | 75.75% |
| Australia | $2,532,003.49 | $1,474,958.18 | $2,150,400.00 | $1,057,045.31 | 41.75% | 49.16% |
| United Kingdom | $1,189,636.78 | $681,508.55 | $2,304,000.00 | $508,128.24 | 42.71% | 22.05% |
| Germany | $1,071,460.42 | $611,295.36 | $2,265,600.00 | $460,165.06 | 42.95% | 20.31% |
| France | $924,316.93 | $527,797.14 | $2,208,000.00 | $396,519.79 | 42.90% | 17.96% |
| Canada | $710,205.18 | $392,325.91 | $1,824,000.00 | $317,879.27 | 44.76% | 17.43% |

## Key insights
- **Margin and ROI tell different stories.** Margin shows how well each sale pays off; ROI shows how well marketing spend pays off. Canada has the best margin (44.76%) but the lowest ROI (17.43%): it sells profitably, but too little for what is invested in campaigns.
- **The US ROI is much higher because of sales volume.** Every country receives a similar campaign budget ($1.8M–$2.3M), but the US sells almost 5× more than Canada, so its profit divided by a similar spend gives a much higher ROI.
- **Margins are similar across countries** (41.75%–44.76%), so the ROI gap comes from sales volume rather than pricing.
- **Scenario: +50% campaign spend.** If sales stay flat, ROI drops by about a third (US 75.75% → 50.5%, Canada 17.43% → 11.6%). To keep ROI stable, profit would also need to grow 50%, which is hard because each extra marketing dollar usually returns a bit less.

## Takeaway
Campaign budgets should follow each market's sales potential instead of being split almost evenly across countries.

---
**Author:** Manuel Ernesto Acosta Tirado — Mechatronics Engineer & Data Analyst
