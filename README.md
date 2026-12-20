# U.S. Weather Exposure for Livestock Planning

Team Members: Ruihan Zhang (rz3373); Gaochang Zhao (gz2448); Zhiqi Zhao (zz10677)

Which weather hazards matter most when comparing Texas, Iowa and Wisconsin? Across **169 million NOAA station-days** from 2000 to 2025, Texas had the highest extreme heat rate and Wisconsin the highest severe cold rate. These rankings held when the annual coverage minimum rose from 180 to 270 and 330 valid days.

[Key findings](#study-scope-and-key-findings) · [PySpark aggregations](src/livestock_weather/analytics.py) · [Spark SQL analysis](src/livestock_weather/analytics_extended.py) · [Reproduce the results](#reproduce-the-results) · [Limitations](#limitations)

## Project overview

Livestock operators face different seasonal challenges from extreme heat, severe cold, and heavy precipitation. This project uses 26 years of NOAA Global Historical Climatology Network–Daily (GHCN-Daily) observations to quantify those hazards, compare U.S. states, and illustrate how alternative business priorities affect location screening.

**Research question:** Which candidate states exhibit lower historical weather exposure under an explicit set of hazard definitions and business priorities, and what seasonal preparations should an operator investigate?

The case study compares Texas (TX), Iowa (IA), and Wisconsin (WI). Results support preliminary screening and operational planning, not predictions of animal losses, future weather, profitability, or farm-level suitability.

## Study scope and key findings

| Study characteristic | Value |
| --- | ---: |
| Observation period | 2000–2025 (26 calendar years) |
| Cleaned station-day records | 169,067,020 |
| Regions represented | 50 states and the District of Columbia |
| States eligible for composite scoring | 50 |
| Candidate states | TX, IA, WI |
| Production analytics engine | Apache Spark 4.0.5 |

### Long-term historical weather exposure

| Candidate | Extreme heat (≥35°C) | Severe cold (≤−10°C) | Heavy precipitation (≥50 mm/day) |
| --- | ---: | ---: | ---: |
| Texas | 16.41% | 0.58% | 0.81% |
| Iowa | 0.93% | 14.15% | 0.54% |
| Wisconsin | 0.27% | 16.27% | 0.37% |

These rates are equal-year averages of eligible station-level observed-day event frequencies, not the probability of an event anywhere in a state.

- Texas exhibits the strongest heat exposure: its summer heat rate reaches 50.07%, and its annual heat rate has a descriptive trend of +1.369 percentage points per decade.
- Iowa and Wisconsin exhibit substantially greater winter cold exposure (48.82% and 53.87%, respectively).
- The ordering of the three candidates for each individual hazard is preserved under the tested event thresholds and annual coverage requirements. Absolute exposure rates remain sensitive to these assumptions.

![Annual exposure by candidate state](reports/figures/weather_analytics_full_2000_2025/annual_exposure.png)

### Relative exposure index and business implications

| Candidate | Heat score | Cold score | Precipitation score | Composite score | Published national rank |
| --- | ---: | ---: | ---: | ---: | ---: |
| Wisconsin | 1.59 | 59.08 | 20.22 | **26.37** | 25/50 |
| Iowa | 5.65 | 51.38 | 30.32 | **27.82** | 31/50 |
| Texas | 100.00 | 2.10 | 46.33 | **52.32** | 50/50 |

Lower composite scores indicate lower relative historical exposure under the specified weights (heat 40%, cold 35%, precipitation 25%).

![Baseline candidate exposure scores](reports/experiments/risk_assessment_full_2000_2025/candidate_scores.png)

| Weight scenario | Heat | Cold | Precipitation | Candidate order (lowest score first) |
| --- | ---: | ---: | ---: | --- |
| Baseline | 40% | 35% | 25% | WI → IA → TX |
| Heat priority | 70% | 20% | 10% | WI → IA → TX |
| Cold priority | 20% | 70% | 10% | TX → IA → WI |
| Precipitation priority | 15% | 15% | 70% | WI → IA → TX |

Under the baseline assumptions, Wisconsin and Iowa are reasonable initial shortlist candidates; their scores differ by only 1.45 points. Texas warrants particular consideration if avoiding severe cold dominates the operator's priorities. Site visits should investigate heat mitigation in Texas and winter protection in Iowa and Wisconsin. These conclusions are conditional on the selected weather indicators and weights.

## Data engineering and analytical architecture

```mermaid
flowchart TD
    A["NOAA GHCN-Daily yearly CSV + station metadata"] --> B["PySpark ETL and quality controls"]
    B --> C["Year-partitioned clean_daily.parquet"]
    C --> D["Spark DataFrame and SQL weather analytics"]
    D --> E["Annual, seasonal, coverage and state summaries"]
    E --> F["PySpark relative scoring and sensitivity"]
    F --> G["State ranking and candidate comparison"]
    E --> H["Business report and integrated demonstration"]
    G --> H
```

| Stage | Implementation | Main output |
| --- | --- | --- |
| Gaochang — Data engineering | [01_data_processing.ipynb](notebooks/01_data_processing.ipynb), [etl.py](src/livestock_weather/etl.py) | Cleaned station-day Parquet, quality audit and performance benchmark |
| Ruihan — Weather analytics | [run_weather_analytics.py](scripts/run_weather_analytics.py), [02_weather_analysis.ipynb](notebooks/02_weather_analysis.ipynb), [analytics.py](src/livestock_weather/analytics.py), [analytics_extended.py](src/livestock_weather/analytics_extended.py) | Annual and seasonal rates, coverage, trends and sensitivity tables |
| Zhiqi — Risk assessment | [03_risk_assessment.ipynb](notebooks/03_risk_assessment.ipynb), [scoring.py](src/livestock_weather/scoring.py) | National ranking, candidate scores and weight scenarios |
| Integration | [final_demo.ipynb](notebooks/final_demo.ipynb), [final report](reports/final_report.md) | Consolidated evidence and business interpretation |

### Why these technologies?

- **PySpark DataFrames:** parse large annual observation files, join station metadata, filter records, reshape measurements and aggregate distributed station-day data.
- **Spark SQL:** calculate descriptive trends and regional comparisons on aggregated data.
- **Parquet:** columnar storage and year partitioning enable column projection and partition pruning for time-specific queries.
- **Pandas and Matplotlib:** present compact state-level results without collecting the full station-day dataset into Python memory.
- **GitHub Actions and pytest:** automated smoke and regression checks for the shared Python implementation.

### Storage and query performance

The ETL notebook compares three storage layouts using the same 1,108,654 station-day sample from 2000–2002 and the same state-level query for 2001. Each layout was queried three times; the table reports median times from the recorded Codespace experiment.

| Layout | Size (MiB) | Median query time (s) |
| --- | ---: | ---: |
| CSV | 69.43 | 2.621 |
| Parquet | 10.75 | 0.614 |
| Year-partitioned Parquet | 10.66 | 0.595 |

On this sample, year-partitioned Parquet used approximately 84.6% less storage and the query ran 4.4× as fast as CSV. The Spark execution plan also shows year partition filtering and column projection. Most of the measured improvement comes from using Parquet rather than CSV; the comparatively small difference between the two Parquet layouts should not be generalized to every workload. These measurements are not full-dataset end-to-end benchmarks.

## Data sources and quality controls

| Source | Purpose |
| --- | --- |
| [NOAA GHCN-Daily yearly files](https://www.ncei.noaa.gov/pub/data/ghcn/daily/by_year/) | Daily station observations |
| [NOAA station metadata](https://www.ncei.noaa.gov/pub/data/ghcn/daily/ghcnd-stations.txt) | Station identifiers, coordinates and state codes |
| [Yearly CSV documentation](https://www.ncei.noaa.gov/pub/data/ghcn/daily/by_year/readme-by_year.txt) | Record layout and quality flags |
| [GHCN-Daily documentation](https://www.ncei.noaa.gov/pub/data/ghcn/daily/readme.txt) | Variables, units and missing values |
| [Cleaned NOAA dataset release](https://github.com/TeachMeCodePleaz/livestock-weather-risk/releases/tag/noaa-data-2000-2025) | Shared 2000–2025 analysis input |

The ETL filters invalid values and observations with populated quality flags, joins U.S. stations, converts temperature and precipitation from tenths to standard units, and consolidates measurements to one row per station-date. Missing measurements remain null. The duplicate audit examines repeated station/date/element measurements; the saved notebook displays a subset of its audit results, so the displayed zero-conflict rows should not be generalized without inspecting the full audit.

## Analytical methodology

### Event definitions and coverage

| Indicator | Baseline definition | Denominator |
| --- | --- | --- |
| Extreme heat | TMAX ≥ 35°C | Valid TMAX observations |
| Severe cold | TMIN ≤ −10°C | Valid TMIN observations |
| Heavy precipitation | PRCP ≥ 50 mm/day | Valid PRCP observations |

The production configuration is [config/settings.json](config/settings.json). Each variable requires at least 180 valid days per station-year for annual analysis, 30 valid days per station-year-season for seasonal analysis, and 10 qualifying state-years for composite scoring. Missing days are not counted as non-events.

For an individual station, year and hazard, the exposure rate is the number of qualifying event days divided by the number of valid observed days. Qualified station-year rates are averaged equally within each state-year, and qualified annual state rates are averaged equally across years. Seasonal rates aggregate eligible station-year-season rates; DJF contains January, February and December of the same calendar year.

The analytics includes annual and seasonal comparison, descriptive OLS trends, variable-specific reporting and eligibility, coverage sensitivity (180/270/330 days), and event-threshold sensitivity. Individual hazard sensitivity is evaluated for TX, IA and WI by default, not for all 50 states.

### Composite scoring

For every eligible state, each hazard rate is min-max normalized across all eligible states to a score between 0 and 100. In the baseline:

```text
Composite score = 0.40 × heat score
                + 0.35 × cold score
                + 0.25 × precipitation score
```

The District of Columbia is not eligible because it lacks qualifying temperature estimates. The current scorer rounds the composite to two decimal places and uses state code as a deterministic tie-breaker when ordering states. The published rankings use this convention.

Normalized scores are cohort-relative. A value of 100 represents the maximum eligible observed rate for that component, not a 100% event or loss probability. The thresholds and weights are illustrative assumptions, not calibrated livestock-specific damage functions.

## Repository structure

```text
livestock-weather-risk/
├── config/                          # Baseline and synthetic configurations
├── data/                            # Dataset files are Git-ignored
│   ├── raw/
│   └── processed/
├── docs/                            # Implementation and analytics documentation
├── notebooks/
│   ├── 01_data_processing.ipynb
│   ├── 02_weather_analysis.ipynb
│   ├── 03_risk_assessment.ipynb
│   └── final_demo.ipynb
├── reports/
│   ├── experiments/
│   │   ├── weather_analytics_full_2000_2025/
│   │   └── risk_assessment_full_2000_2025/
│   ├── figures/weather_analytics_full_2000_2025/
│   ├── sections/                    # Individual report sections
│   ├── final_report.md              # Consolidated business report
│   └── report_outline.md
├── presentation/                    # Presentation outline
├── scripts/                         # Data download, demo and analytics runners
├── src/livestock_weather/           # Modular ETL, analytics, scoring, plotting
├── tests/
├── .github/workflows/tests.yml
├── Big Data Project Proposal.pdf
└── requirements.txt
```

The notebooks and reusable Python modules are the analytical source code; the integrated demonstration displays published aggregate results. The compact CSV outputs and selected figures are versioned in Git, while raw observations and large Parquet directories remain local.

## Reproduce the results

### Environment

Python 3.10 or later and a compatible Java runtime are recommended. CI uses Python 3.11 and Java 17.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install ipykernel
python -m pytest -q
```

Open the notebooks in VS Code or Jupyter, selecting the project virtual environment.

### Option 1 — Examine the published NOAA results

The final aggregate CSVs, figures and metadata are included in the repository. Start with the read-only [integrated demonstration notebook](notebooks/final_demo.ipynb), which displays and checks the published results without downloading the full dataset or starting Spark. For the underlying analysis and scoring, see [02_weather_analysis.ipynb](notebooks/02_weather_analysis.ipynb) and [03_risk_assessment.ipynb](notebooks/03_risk_assessment.ipynb).

### Option 2 — Reproduce the complete production analytics and scoring

1. Download the cleaned dataset from the [NOAA 2000–2025 release](https://github.com/TeachMeCodePleaz/livestock-weather-risk/releases/tag/noaa-data-2000-2025). Extract the archive so the yearly partitions reside under `data/processed/clean_daily.parquet/` (approximately 1.94 GB archive).
2. Run the production weather analytics from the repository root:

```bash
python scripts/run_weather_analytics.py \
  --source-kind noaa \
  --input data/processed/clean_daily.parquet \
  --data-output data/processed/full_2000_2025/analytics \
  --report-output reports/experiments/weather_analytics_full_2000_2025 \
  --figure-output reports/figures/weather_analytics_full_2000_2025
```

3. Run [03_risk_assessment.ipynb](notebooks/03_risk_assessment.ipynb) with the project kernel. It reads the generated `state_summary.csv`, evaluates four weighting scenarios (the baseline and three alternatives), and writes ranking CSVs and the ranking Parquet directory.
4. Inspect the final demo and report figures. Confirm the metadata identifies NOAA and the 2000–2025 period before interpreting the results.

The production runner overwrites outputs in the designated directories; use separate output paths for independent experiments.

### Option 3 — Rebuild from raw NOAA files

```bash
python scripts/download_noaa.py --years $(seq 2000 2025)
```

Run [01_data_processing.ipynb](notebooks/01_data_processing.ipynb) to recreate the year-partitioned daily table. Keep only the intended 2000–2025 yearly files in `data/raw/`. The ETL notebook deliberately uses an error-if-exists write; use a fresh output directory or move an existing dataset before rerunning. This step requires substantial disk space and computation. Then follow Option 2.

### Option 4 — Synthetic integration smoke test

```bash
python scripts/run_pipeline.py --demo
python -m pytest -q
```

This uses generated NOAA-shaped records and relaxed coverage rules. The demo output is **synthetic**, not a source of empirical findings; it is retained solely as a small software integration test.

## Published results and supporting documentation

| Artifact | Location |
| --- | --- |
| Production run provenance | [run_metadata.json](reports/experiments/weather_analytics_full_2000_2025/run_metadata.json) |
| Annual and long-term state rates | [state_annual.csv](reports/experiments/weather_analytics_full_2000_2025/state_annual.csv), [state_summary.csv](reports/experiments/weather_analytics_full_2000_2025/state_summary.csv) |
| Seasonal exposure and coverage | [state_seasonal.csv](reports/experiments/weather_analytics_full_2000_2025/state_seasonal.csv), [state_coverage.csv](reports/experiments/weather_analytics_full_2000_2025/state_coverage.csv) |
| Trends and robustness | [annual_trends.csv](reports/experiments/weather_analytics_full_2000_2025/annual_trends.csv), [coverage_sensitivity.csv](reports/experiments/weather_analytics_full_2000_2025/coverage_sensitivity.csv), [threshold_sensitivity.csv](reports/experiments/weather_analytics_full_2000_2025/threshold_sensitivity.csv) |
| National and candidate scoring | [state_ranking.csv](reports/experiments/risk_assessment_full_2000_2025/state_ranking.csv), [candidate_scores.csv](reports/experiments/risk_assessment_full_2000_2025/candidate_scores.csv) |
| Weight sensitivity | [weight_sensitivity.csv](reports/experiments/risk_assessment_full_2000_2025/weight_sensitivity.csv) |
| Data engineering, quality checks, and performance | [Report section](reports/sections/data_engineering.md) |
| Analytical methodology | [Report section](reports/sections/analytical_methodology.md) |
| Weather analytics findings | [Report section](reports/sections/weather_analytics_findings.md) |
| Risk and business recommendations | [Report section](reports/sections/risk_assessment_and_decision_support.md) |

Rates in the CSV files are fractions unless the column explicitly labels percentages. Spark Parquet outputs are directories containing part files.

The project includes automated tests for data handling, configuration, aggregation, coverage, trend behavior and scoring. Passing CI is evidence of software checks, not an independent replication of the full NOAA experiment or proof of scientific validity.

## Limitations

- Station networks vary spatially and over time; the results are not livestock-population-weighted or land-area-weighted estimates.
- The analysis describes selected historical observations, not future climate forecasts. Descriptive trend slopes do not establish statistical significance or causality.
- Event thresholds and weights are configurable assumptions. Composite scores depend on the eligible cohort and business priorities.
- State-level averages conceal local variations. Facilities, animal species, humidity, water supply, feed, costs and actual livestock outcomes are outside this analysis.
- The findings support preliminary site investigation and seasonal preparedness, not a final investment or location decision.

## Deliverables and data attribution

The completed data engineering, weather analytics, and relative scoring workflows are documented in the integrated business report and demonstration notebook.

### Project deliverables

- [Final business report](reports/final_report.md)
- [Integrated demonstration notebook](notebooks/final_demo.ipynb)
- [Individual report sections](reports/sections/)
- [Experimental results](reports/experiments/)
- [Presentation outline](presentation/outline.md)

### Data attribution

Weather observations and station metadata originate from the NOAA National Centers for Environmental Information (NCEI), GHCN-Daily dataset. The source links above and the production run metadata document the inputs; historical source records may be revised.
