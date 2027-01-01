# What Drives NBA Team Revenue, and What Does It Mean for Expansion Markets?

A regression analysis of revenue across all 30 NBA teams (2026), built to help evaluate candidate expansion cities such as Las Vegas and Seattle.

## Question

Which factors explain differences in revenue across NBA teams: market size, income, competing teams, winning, star power, or attendance? And can the factors that are known *before* a team exists (market size, income, competing teams) be used to compare expansion markets?

## Key findings

- Three factors that can be known before a team exists (metro population, median household income, and number of other major-league teams in the market) explained about **41% of the differences in team revenue** (R-squared 0.412, adjusted 0.345, 30 teams).
- **Median household income was the only variable with a clear association with revenue**: about $3.2M more revenue per $1,000 of income (95% range roughly $0.65M to $5.8M).
- **That result depended on one team.** The Golden State Warriors earned about $322M more than the model predicted, more than double the next-largest miss (the Cavaliers, +$153M). Without the Warriors, the income coefficient was near zero (-0.14) and not significant (p = 0.89).
- Adding winning percentage, All-Star count and attendance **did not improve the model** (adjusted R-squared 0.346 vs. 0.345). None of the three showed a clear effect. The data cannot settle whether winning matters most, because the estimate for winning percentage has a very wide range.
- Population and number of other pro teams showed no clear effect, but with 30 teams that means the data cannot tell, not that they do not matter.

## Expansion markets (rough comparison)

The NBA board of governors has approved a Las Vegas expansion team; a Seattle vote is still pending. Predicted revenue from the models, in $ millions:

| Market | Model 1 (all 30 teams) | Model without the Warriors |
|---|---|---|
| Las Vegas | 395 (183 to 608) | 410 (275 to 546) |
| Seattle | 548 (330 to 767) | 450 (306 to 593) |

Figures are predicted revenue in $ millions, with the 95% prediction range in parentheses.

- Las Vegas is predicted in about the same range under both models. For reference, Oklahoma City is 392, Milwaukee 385 and Toronto 423 in the data.
- Seattle's estimate is about $100M higher in Model 1. Seattle's median household income is high (about $115K), and Model 1's income coefficient leaned on the Warriors.
- Las Vegas figures assume 2 other major-league teams in the market (Raiders, Golden Knights). With 3 (if the Athletics' planned move is counted) they are 399 and 417.
- The prediction ranges are wide and overlap heavily, so the two cities cannot be reliably ranked from this model.

## Data

One row per team, 2026 season. The full working dataset, including notes and sources, is in the [Google Sheet](https://docs.google.com/spreadsheets/d/1NXiY5Rl9CrJcgOypHbE9A_uGNytEABSXlkFOQcW-ROY/edit?usp=sharing).

| Variable | Source |
|---|---|
| Team revenue ($M) | Forbes NBA team valuations |
| Metro population (July 2025) | U.S. Census Bureau, Vintage 2025 metro estimates; Statistics Canada for Toronto |
| Median household income | American Community Survey 5-year estimates (2020-2024); Toronto from the 2021 Census |
| Number of other major-league teams | My own count of NFL, MLB, NHL and MLS teams in the same metro area |
| Win %, All-Stars, attendance | Basketball Reference / ESPN |

## Method

1. Cleaned and combined the data in Google Sheets.
2. Model 1: ordinary least squares regression of revenue on log metro population, median household income (in $1,000s) and number of other major-league teams (the factors known before a team exists).
3. Examined residuals to find which teams the model misses most.
4. Re-ran Model 1 without the Warriors to test whether the income result depends on one team.
5. Model 2: added win %, All-Stars and attendance (factors only known after a team plays).
6. Applied the models to Las Vegas and Seattle.

## Limitations

- Only 30 teams in one season, so results are fragile and one team can change them.
- Results show association, not cause.
- Toronto's income is 2020 after-tax Canadian dollars, which is not directly comparable to the U.S. figures. Cleveland's income is from an older year than the other metros.
- The model describes mature teams at 2026 revenue levels, not an expansion team's early seasons, and Las Vegas and Seattle are outside the situations the model was built on.
- Arena quality, ownership, local TV deals and brand strength are not in the model.

## Files

- `REVENUEPLANNING.ipynb`: Colab notebook with the full analysis
- `nba_expansion_data.csv`: the dataset (also available as the [Google Sheet](https://docs.google.com/spreadsheets/d/1NXiY5Rl9CrJcgOypHbE9A_uGNytEABSXlkFOQcW-ROY/edit?usp=sharing))

## Next steps

- Add four more seasons (about 150 team-seasons) to get more stable estimates.
- Add arena data and a team-quality measure.
- Test whether the income effect holds up in the larger sample.

## AI assistance

Claude (Anthropic AI assistant) was used for coding help, compiling market data from Census Bureau, ACS and Statistics Canada sources (which I reviewed), and feedback on wording. Analysis and conclusions are my own.

## Tools

Python (pandas, statsmodels, matplotlib), Google Colab, Google Sheets
