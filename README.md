# Anomaly Detection (Fraud / Misuse)

Detecting unusual charging sessions: abnormal duration or energy, and suspicious repeat behaviour by customers and chargers, with fraud and misuse categories, a root-cause analysis and a monitoring dashboard.

## The Question

Which charging sessions are unusual, and why? This project scores every session with two Isolation Forest models (one for the session itself, one for the behaviour around it), adds hard limits for values beyond anything seen before, flags the most unusual 1% of sessions in each quarter, sorts them into fraud and misuse categories, and analyses what causes the flags. There are no fraud labels in the data, so the model is tested by injecting known anomalies and checking how many are found.

## Repo Structure

```
├── notebooks/        → full analysis notebook
├── output/           → CSV outputs, models and chart images
├── dashboard/        → Power BI .pbix file + page screenshot
├── slides/           → presentation deck
└── documentation/    → project documentation and insight summary
```

## Data

The source is the EV charging dataset: `stations` (33 stations in 9 regions), `chargers` (199 chargers) and `sessions` (294,024 sessions from 8,000 customers, January 2022 to December 2024). The raw file is not included in this repo. It is hosted as a Kaggle Dataset: https://www.kaggle.com/datasets/sanyazuberi/ev-charging-raw-dataset.

There are no missing values in the key columns, the duration equals the end time minus the start time, and the total cost equals the price times the energy for every session, so there are no billing errors to find. There are no station coordinates, so travel distance between stations cannot be checked.

Output files (in `output/`):
- `flagged_sessions.csv`: the list of 2,945 flagged sessions with category, severity, the model that flagged it, the rules matched and the main driver (too large to upload)
- `scored_sessions.csv`: every session with both anomaly scores, its flags and its category
- `weekly_monitoring.csv` and `daily_monitoring.csv`: sessions, flags and flag rate over time, with the 3-sigma upper limit
- `monthly_category_counts.csv`, `category_summary.csv` and `rule_summary.csv`: flags by category, and how common each rule is
- `flagged_vs_other_features.csv`, `flag_concentration_tests.csv`, `flags_by_customer_segment.csv`, `charger_flag_summary.csv`, `customer_flag_summary.csv` and `overlap_by_charger_load.csv`: root-cause tables
- `customer_watchlist.csv`: the 50 customers with most High-severity flags
- `yearly_threshold_drift.csv` and `quarter_thresholds.csv`: why and how thresholds are set per quarter
- `injection_test.csv` and `stability_test.csv`: model validation
- `isolation_forest_session.joblib`, `isolation_forest_behaviour.joblib` and `model_config.json`: the models and their settings
- `kpi_summary.json`: headline figures
- `figures/`: the 7 charts saved by the notebook

## How the Analysis Was Done

- **Ten features per session.** Four describe the session: how far its duration and energy are from normal for the charger type, the share of rated power it delivered and how far its price is from normal for the year and price window. Six describe the behaviour around it: the gap since the customer's last session ended (negative if still charging), the gap if that was at another station, the customer's sessions that day, the stations used that day, the customer's sessions in 7 days and the minutes by which it starts before the previous session on the same charger ended.
- **Two Isolation Forests.** Each has 300 trees. The session model uses the session features and the behaviour model the behaviour features. A single forest over all ten features was tried first and missed unusual sessions (see Testing the model).
- **Hard limits.** A session is also flagged if a session measure is more than 4 standard deviations from normal, or if it delivers more power than the charger is rated for, because a forest cannot isolate values beyond the range it has seen.
- **Flag threshold.** A session is flagged if it is in the lowest 0.5% of either model's scores in its quarter, or breaks a hard limit. The threshold is set per quarter because customers charge more often as the network grows.
- **Categories.** Eight rules describe why a session is unusual and are grouped into five categories. A flagged session gets the first category it matches, in a fixed order of priority, and keeps the list of every rule it matches.
- **Severity.** High if a flagged session matches 3 or more rules, Medium for 2, Low for 1 or none.
- **Injection test.** 1,500 real 2024 sessions were changed for each type of anomaly, and the share flagged was measured.
- **Root cause.** Flagged sessions are compared with other sessions, flag rates are compared across groups with chi-square tests, and the flags are traced to customers, chargers and charger load.

## Key Findings

- **2,945 of 294,024 sessions (1.00%) are flagged** from 1,346 customers on all 199 chargers. 1,471 were flagged by the behaviour model, 1,425 by the session model, 43 by hard limits and 6 by both models. By severity, 152 are High, 518 Medium and 2,275 Low. The flagged sessions cost 82,172, about 1% of revenue.
- **Most flags are unusual, not proven misuse.** There are no fraud labels, and the flags are mostly extremes of energy and duration, repeat charging by heavy customers and overlapping sessions on busy chargers.
- **No pricing anomalies exist.** Price never goes beyond 2.3 standard deviations from normal.
- **A single threshold would be biased toward 2024.** Sessions per active customer rose from 5.3 in 2022 to 14.4 in 2023 and 27.9 in 2024, so one threshold for all years would flag 0.62% of sessions in 2022 and 1.23% in 2024. A threshold per quarter keeps it at 1.0% every year.
- **Flags concentrate in heavy customers.** The 2,311 customers with 25 or more sessions make 88.6% of flags, and the top 1% of customers hold 24.5% of flags with 7.2% of sessions.
- **No group is more suspicious.** Flag rates are 0.93% to 1.06% across user types (p = 0.11) and 0.97% to 1.04% across payment methods (p = 0.38).
- **Overlaps on one charger are a data problem, not fraud.** 8.3% of sessions start before the previous session on the same charger ended, and the rate rises from 0.0% when a charger has one session a day to 17.9% when it has six or more. It is also higher at peak (10.5%) than off-peak (1.7%), and on 50 kW chargers (11.6%) than on 300 kW chargers (4.6%).
- **Flags are uneven across chargers.** The variance of flags per charger is 8.6 times the mean (1.0 would be chance), and the five chargers with most flags (four at station 7 and STN_014_CH_01) are among the busiest.
- **The result is fairly stable.** With three other random seeds, 81% to 82% of flagged sessions are the same as in the main run. The most unusual are always flagged, but sessions near the threshold change.

## Testing the Model

| Injected anomaly | One forest | Two forests | Two forests + hard limits |
|---|---|---|---|
| Extremely long session (3x usual) | 7.1% | 100% | 100% |
| Abnormal energy draw (1.6x usual) | 4.5% | 32.5% | 100% |
| Price far above normal | 2.5% | 5.5% | 100% |
| Repeat charging (6 sessions in a day) | 82.7% | 100% | 100% |
| Simultaneous sessions by one customer | 7.6% | 5.0% | 5.0% |
| Hop to another station within 10 minutes | 4.9% | 2.1% | 2.1% |
| Charger overlap of 50 minutes | 13.6% | 12.5% | 12.5% |
| Untouched sessions (false alarms) | 0.9% | 0.9% | 0.9% |

One forest over all ten features is not good enough, because the behaviour features drown out a problem in a single session measure. Two forests fix the long sessions, and the hard limits catch the price and energy spikes that lie beyond the range a forest has seen. Simultaneous sessions, station hops and overlaps are hard to detect because they already occur naturally in 0.52%, 0.93% and 8.32% of sessions, so they are reported through the category rules.

## Fraud and Misuse Categories

| Category | Flagged | Share | High severity | Likely meaning |
|---|---|---|---|---|
| Abnormal energy or duration | 977 | 33.2% | 6 | Fault or tampering |
| Excessive repeat charging | 762 | 25.9% | 12 | Overuse or sharing |
| Unusual combination (no single rule) | 658 | 22.3% | 0 | Review |
| Charger data integrity (overlapping sessions) | 310 | 10.5% | 0 | Logging or charger error |
| Account sharing or credential misuse | 238 | 8.1% | 134 | Shared credentials |

| Rule | Sessions | Share of all sessions | Share of the rule that is flagged |
|---|---|---|---|
| Simultaneous sessions by one customer | 1,521 | 0.52% | 10.3% |
| New session at another station within 30 min | 2,730 | 0.93% | 7.5% |
| Abnormal energy or power (beyond 3 SD) | 1,196 | 0.41% | 70.6% |
| Abnormal duration (beyond 3 SD) | 384 | 0.13% | 75.0% |
| 3 or more sessions in one day | 4,902 | 1.67% | 16.9% |
| 7 or more sessions in 7 days | 3,997 | 1.36% | 7.1% |
| Starts 30+ min before the charger's previous session ended | 6,890 | 2.34% | 7.9% |
| Price beyond 3 SD | 0 | 0.00% | none |

The rules alone would match 6.2% of all sessions, which is too many to review, and the models narrow this to 1% and favour the extremes.

## Monitoring

The weekly flag rate averages 1.0% (from 0.38% to 1.96%) over 158 weeks. 4 weeks go above the 3-sigma upper limit (the weeks starting 18 September 2023, 15 January 2024, 12 August 2024 and 14 October 2024), against about 0.2 expected by chance. A watchlist ranks customers by High-severity flags: CUST_00240 has 13 flags (4 High) in 231 sessions, CUST_00367 has 13 (4 High) and CUST_00369 has 12 (3 High).

## Recommendations

**Review and response**
1. **Review by severity, not by score.** Start with the 152 High-severity sessions and the customer watchlist, because sessions near the threshold change between runs.
2. **Check accounts with account-sharing patterns.** 134 High-severity sessions show a customer starting a session while still charging, or at another station within 30 minutes. Check how credentials are issued before taking any action.
3. **Fix charger session logging before treating overlaps as misuse.** Check how sessions are assigned to chargers and whether any charger has more than one connector.
4. **Inspect chargers with many more flags than expected,** starting with station 7 and STN_014_CH_01, to rule out equipment faults.

**Data and monitoring**
5. **Recalibrate thresholds every quarter** and watch the weekly flag rate against its 3-sigma limit.
6. **Add data that can prove fraud.** Station coordinates, payment details and confirmed cases would allow travel checks and a trained model.
7. **Keep the hard limits next to the models,** because a forest cannot isolate values beyond the range it has seen.

## Dashboard

Built in Power BI as one page: KPI cards (flagged sessions, flag rate, High severity, customers flagged), slicers for severity and charger type, flagged sessions by category and severity, the weekly flag rate with its upper limit, root-cause charts (what differs, main driver, overlaps by charger load), the list of flagged sessions and the customer watchlist.

See `dashboard/` for the `.pbix` file and a screenshot.

## Reproducing This Project

1. Download the raw dataset from the Kaggle link above.
2. Run the notebook in `notebooks/` from top to bottom in a fresh session. Set `DATA_PATH` to the location of the dataset. It fits the models and writes the CSV files, models, `kpi_summary.json` and the `figures/` folder. It takes about 1 to 2 minutes.
3. Open the `.pbix` in `dashboard/` and refresh the data sources if the CSV paths have changed.

## Tools Used

Python (pandas, NumPy, SciPy, scikit-learn, joblib, Matplotlib, Seaborn) · Kaggle Notebooks · Power BI

## Limitations

- The data has no fraud labels and appears to be simulated, so a flagged session is unusual, not proven to be fraud. The injection test shows what the model can see, not how often real fraud occurs.
- Simultaneous sessions, quick moves between stations and charger overlaps already occur in 0.5% to 8.3% of sessions, so a model cannot pick them out by rarity. They are reported through the category rules.
- There are no station coordinates, so a quick move to another station is only a stand-in for impossible travel.
- The threshold is a review budget: about 1% of sessions are flagged by design, so the flag rate does not measure how much misuse there is.
- About 81% to 82% of flagged sessions are the same across random seeds, and the category rules use thresholds chosen for this project (3 standard deviations, 30 minutes, 3 sessions in a day).
- Costs are in the dataset's price units. Stations count as open from their first session, because some sessions pre-date the recorded install dates.
