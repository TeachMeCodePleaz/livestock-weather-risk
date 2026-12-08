## Business Problem and Decision Scenario

A livestock operator is considering Texas, Iowa, and Wisconsin as potential operating locations. We use historical weather observations from NOAA’s Global Historical Climatology Network–Daily (GHCN-Daily) for 2000–2025 to compare the three states’ exposure to extreme heat, severe cold, and heavy precipitation. The goal is to decide which candidate to investigate first and what weather-related preparations to evaluate during site visits.

## Risk Index and Location Comparison

We used state-level exposure rates from the project’s weather analytics module. A state needed at least 10 years of valid estimates for each of the three weather indicators to qualify for scoring. Fifty states met this requirement. We used min–max normalization to scale each indicator from 0 to 100 across those states, with higher component scores representing greater historical exposure to the corresponding hazard.

We calculated the overall score as a weighted average of the three component scores. The baseline weights were 40% for extreme heat, 35% for severe cold, and 25% for heavy precipitation. These weights represent an assumed set of operating priorities. A lower overall score indicates lower historical weather exposure under the selected weights.

| Candidate | Heat score | Cold score | Heavy precipitation score | Overall score | Rank among 50 states |
| --- | ---: | ---: | ---: | ---: | ---: |
| Wisconsin | 1.59 | 59.08 | 20.22 | **26.37** | 25 |
| Iowa | 5.65 | 51.38 | 30.32 | **27.82** | 31 |
| Texas | 100.00 | 2.10 | 46.33 | **52.32** | 50 |

Under the baseline weights, Wisconsin had the lowest overall score among the three candidates, followed by Iowa and Texas. Wisconsin scored higher than Iowa on severe cold, but its lower heat and heavy precipitation scores gave it a slightly lower overall score. Texas had the lowest cold score of the three, while extreme heat made the largest contribution to its overall score.

![Baseline historical weather exposure scores for Wisconsin, Iowa, and Texas, 2000–2025](../experiments/risk_assessment_full_2000_2025/candidate_scores.png)

*Baseline comparison of historical weather exposure among the three candidate states, 2000–2025. Lower scores indicate lower exposure under the baseline weights.*

### Weight Sensitivity

We tested three alternative weighting scenarios to see whether the candidate ranking changes when an operator prioritizes a different weather hazard. The underlying weather data and normalized component scores stayed the same across scenarios.

| Scenario | Heat | Cold | Heavy precipitation | Candidate order, lowest to highest score |
| --- | ---: | ---: | ---: | --- |
| Baseline | 40% | 35% | 25% | Wisconsin → Iowa → Texas |
| Heat priority | 70% | 20% | 10% | Wisconsin → Iowa → Texas |
| Cold priority | 20% | 70% | 10% | Texas → Iowa → Wisconsin |
| Heavy precipitation priority | 15% | 15% | 70% | Wisconsin → Iowa → Texas |

Wisconsin had the lowest overall score under the baseline, heat-priority, and heavy-precipitation-priority scenarios. When severe cold received 70% of the total weight, Texas moved from third to first among the three candidates. In that scenario, Texas scored 26.10, followed by Iowa at 40.13 and Wisconsin at 43.70. The change in ranking shows that the choice of which state to investigate first depends on which weather hazard the operator prioritizes.

## Business Recommendations

Under the baseline weights, we recommend evaluating Wisconsin first and keeping Iowa on the shortlist. Their scores differ by only 1.45 points, so both are worth a closer look. During site visits in either state, the operator should evaluate winter shelter and check how water lines would be protected from freezing.

If avoiding severe cold is the top priority, we recommend evaluating Texas first among the three candidates. Since extreme heat made the largest contribution to Texas’s baseline score, the site visit should focus on shade, ventilation, cooling capacity, and water availability.

These state-level scores are useful for prioritizing site visits. The final location decision should also account for conditions at each site, facility design, and the cost of managing the weather hazards identified in this analysis.