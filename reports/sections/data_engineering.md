# Data Engineering

## Data Sources and Quality

We used NOAA Global Historical Climatology Network–Daily (GHCN-Daily) observations from 2000 through 2025. The annual observation files supplied daily maximum temperature (TMAX), daily minimum temperature (TMIN), and precipitation (PRCP). We joined these observations to NOAA station metadata to associate each station with its state and coordinates. The cleaned dataset contains 169,067,020 station-day records across all 26 years, covering the 50 U.S. states and the District of Columbia over the study period.

The PySpark workflow retained records for the three weather variables that matched U.S. stations and passed NOAA's quality checks. It excluded records with a populated quality flag, a missing or invalid value, the NOAA missing-value code of −9999, or a missing parsed date. It converted temperatures from tenths of a degree Celsius to degrees Celsius and precipitation from tenths of a millimeter to millimeters. The workflow grouped observations into one row per station and date and preserved missing measurements as nulls. If multiple retained records reported the same variable for one station and date, the aggregation kept the maximum value in that group. We audited repeated measurements separately by comparing the minimum and maximum values within each group. The rows visible in the saved audit show zero duplicate or conflicting groups.

| Coverage and quality metric | 2000 | 2025 |
| --- | ---: | ---: |
| Station-day records | 3,554,832 | 8,707,168 |
| Stations with a retained observation | 10,554 | 32,896 |
| Station-days missing TMAX | 25.95% | 70.12% |
| Station-days missing TMIN | 26.47% | 70.16% |
| Station-days missing PRCP | 9.19% | 6.72% |

The missing percentages use all retained station-day rows in the corresponding year as the denominator, with each variable assessed separately. The number of station-day rows more than doubled between 2000 and 2025, while the number of valid observations for each temperature variable remained near 2.6 million. This difference motivated the use of variable-specific valid-day denominators and coverage checks in the downstream analysis. Sources and audit evidence are available in the [NOAA annual files](https://www.ncei.noaa.gov/pub/data/ghcn/daily/by_year/), [station metadata](https://www.ncei.noaa.gov/pub/data/ghcn/daily/ghcnd-stations.txt), and [ETL notebook (*01_data_processing.ipynb*)](../../notebooks/01_data_processing.ipynb).

## Data Engineering and Technology Selection

The [ETL module (*etl.py*)](../../src/livestock_weather/etl.py) provides three reusable PySpark functions. `read_observations` reads the headerless annual NOAA CSV files using a fixed eight-column schema. `read_stations` parses the fixed-width station metadata to extract station IDs, coordinates, and state codes, then keeps one metadata row per U.S. station. `clean_station_days` applies the quality rules described above, joins observations to station metadata, and combines the retained measurements into one row per station and date.

The workflow broadcasts the station lookup so Spark can perform the join without repartitioning the large observation table for that step. The ETL notebook writes the cleaned table as Parquet, partitioned by year. Column projection limits the weather fields read for each query, and year partition pruning allows queries for selected years to skip unrelated partitions. The shared table includes station identifiers, geographic fields, date, year, month, season, and the three nullable weather measurements. The implementation, published dataset, and downstream coverage rules are documented in the [ETL module (*etl.py*)](../../src/livestock_weather/etl.py), [dataset release](https://github.com/TeachMeCodePleaz/livestock-weather-risk/releases/tag/noaa-data-2000-2025), and [analytical methodology (*analytical_methodology.md*)](analytical_methodology.md).

## Engineering Performance

We compared CSV, unpartitioned Parquet, and year-partitioned Parquet using the same sample of 1,108,654 station-day records from 2000–2002. The sample used a deterministic hash of station identifiers. For each layout, the benchmark read the stored data and materialized the same 2001 query, which counted station-days and non-null TMAX readings by state. All three layouts returned identical results. We rotated the layout order across three timed repetitions in GitHub Codespaces and report median wall-clock times and the size of the stored data files.

| Storage layout | Size (MiB) | Median query time (s) |
| --- | ---: | ---: |
| CSV | 69.43 | 2.621 |
| Unpartitioned Parquet | 10.75 | 0.614 |
| Year-partitioned Parquet | 10.66 | 0.595 |

On this sample, year-partitioned Parquet used 84.6% less storage than CSV and answered the query 4.41 times as fast. Switching from CSV to Parquet accounted for most of the measured improvement. The two Parquet layouts differed by 0.019 seconds. Spark's physical plan identifies the 2001 partition filter and shows that the scan reads only the `state` and `tmax_c` columns from the data files. This experiment measured one storage and query workload in a Codespace. The benchmark and execution plan are recorded in the [ETL notebook](../../notebooks/01_data_processing.ipynb).
