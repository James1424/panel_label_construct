# ETF / Index Tail-Event Panel Builder

This repository builds a monthly machine-learning panel for detecting right-tail stock events: stocks that may enter an explosive 1–3 month return regime.

It uses ETF / index holdings as the seed universe rather than copying the full common-stock universe. The panel includes the dense feature set from the previous XGBoost boom project, plus ETF-source features, liquidity/size proxies, volatility amplitude/frequency features, future-return targets, and multiple tail-event labels.

## Run
```bash
pip install -r requirements.txt
python run_all.py
```

Step by step:
```bash
python -m src.get_holdings_universe
python -m src.download_data
python -m src.build_panel
python -m src.update_readme
```

## Important leakage rule
The future-return and label columns are generated for training targets and evaluation only. They must not be used as model input features.

Target / label columns include:
- `future_return_1m`
- `future_return_2m`
- `future_return_3m`
- `future_max_return_1_3m`
- `future_max_return_1_3m_pct_rank`
- `monthly_top10_threshold_1_3m`
- `monthly_top5_threshold_1_3m`
- `label_top10_1_3m`
- `label_top5_1_3m`
- `label_boom30_top10_1_3m`
- `label_boom40_top10_1_3m`
- `label_boom50_top5_1_3m`
- `label_mega100_1_3m`

## Source ETF / index list
| ticker   | category             |   source_weight | provider_hint   |
|:---------|:---------------------|----------------:|:----------------|
| QQQ      | core_growth          |               4 | invesco         |
| SPY      | large_cap_core       |               3 | wikipedia_sp500 |
| IVV      | large_cap_core       |               3 | ishares         |
| VOO      | large_cap_core       |               3 | vanguard        |
| VUG      | large_cap_growth     |               4 | vanguard        |
| IWF      | large_cap_growth     |               4 | ishares         |
| SCHG     | large_cap_growth     |               4 | schwab          |
| MGK      | large_cap_growth     |               4 | vanguard        |
| IWO      | small_mid_growth     |               3 | ishares         |
| VTWG     | small_mid_growth     |               3 | vanguard        |
| IJT      | small_mid_growth     |               3 | ishares         |
| IJK      | small_mid_growth     |               3 | ishares         |
| SMH      | semiconductor_ai     |               5 | vaneck          |
| SOXX     | semiconductor_ai     |               5 | ishares         |
| SOXQ     | semiconductor_ai     |               5 | invesco         |
| XSD      | semiconductor_ai     |               5 | spdr            |
| AIQ      | semiconductor_ai     |               4 | globalx         |
| BOTZ     | semiconductor_ai     |               4 | globalx         |
| ROBO     | semiconductor_ai     |               4 | robo            |
| ARKQ     | semiconductor_ai     |               4 | ark             |
| QTUM     | semiconductor_ai     |               4 | defiance        |
| IGV      | software_cloud       |               5 | ishares         |
| WCLD     | software_cloud       |               5 | wisdomtree      |
| SKYY     | software_cloud       |               5 | firsttrust      |
| CIBR     | cybersecurity        |               4 | firsttrust      |
| HACK     | cybersecurity        |               4 | amplify         |
| ARKK     | innovation_high_beta |               4 | ark             |
| ARKW     | innovation_high_beta |               4 | ark             |
| ARKG     | innovation_high_beta |               4 | ark             |
| XBI      | biotech              |               3 | spdr            |
| IBB      | biotech              |               3 | ishares         |
| TAN      | clean_energy         |               3 | invesco         |
| ICLN     | clean_energy         |               3 | ishares         |
| QCLN     | clean_energy         |               3 | firsttrust      |
| URA      | uranium_nuclear      |               3 | globalx         |
| BLOK     | blockchain_fintech   |               3 | amplify         |
| BKCH     | blockchain_fintech   |               3 | globalx         |
| FINX     | blockchain_fintech   |               3 | globalx         |
| IPO      | innovation_high_beta |               3 | renaissance     |

## Seed universe summary
| metric                |    value |
|:----------------------|---------:|
| tickers               | 530      |
| avg_source_count      |   1.0698 |
| max_source_count      |   2      |
| avg_source_weight_sum |   3.3453 |
| max_source_weight_sum |   8      |

### Highest source-score seed tickers
| ticker   |   source_count |   source_weight_sum |   theme_count | sources    | categories                 |
|:---------|---------------:|--------------------:|--------------:|:-----------|:---------------------------|
| AAPL     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| ADBE     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| AMD      |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| AMZN     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| AVGO     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| CRM      |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| GOOG     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| GOOGL    |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| META     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| MSFT     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| NFLX     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| NOW      |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| NVDA     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| ORCL     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| TSLA     |              2 |                   8 |             2 | SPY,manual | large_cap_core,manual_core |
| AMAT     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| ANET     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| APP      |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| CEG      |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| COIN     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| CRWD     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| DDOG     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| DELL     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| GEV      |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| HOOD     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| KLAC     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| LRCX     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| MPWR     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| MRVL     |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |
| MU       |              2 |                   7 |             2 | SPY,manual | large_cap_core,manual_core |

## Panel summary
| metric             | value               |
|:-------------------|:--------------------|
| raw_rows           | 57771               |
| clean_rows         | 57771               |
| raw_columns        | 136                 |
| clean_columns      | 125                 |
| raw_tickers        | 450                 |
| clean_tickers      | 450                 |
| months             | 132                 |
| first_month        | 2016-01-31 00:00:00 |
| last_month         | 2026-12-31 00:00:00 |
| candidate_features | 109                 |
| kept_features      | 109                 |
| dropped_features   | 0                   |

## Tail-label summary
| label                   |   positive_rows |   valid_future_rows | positive_rate   |   months_with_positive |   avg_positives_per_month |   min_positives_per_month |   max_positives_per_month |
|:------------------------|----------------:|--------------------:|:----------------|-----------------------:|--------------------------:|--------------------------:|--------------------------:|
| label_top10_1_3m        |            5817 |               57321 | 10.15%          |                    131 |                   44.0682 |                         0 |                        45 |
| label_top5_1_3m         |            2951 |               57321 | 5.15%           |                    131 |                   22.3561 |                         0 |                        23 |
| label_boom30_top10_1_3m |            2358 |               57321 | 4.11%           |                    128 |                   17.8636 |                         0 |                        45 |
| label_boom40_top10_1_3m |            1160 |               57321 | 2.02%           |                    121 |                    8.7879 |                         0 |                        44 |
| label_boom50_top5_1_3m  |             622 |               57321 | 1.09%           |                    115 |                    4.7121 |                         0 |                        23 |
| label_mega100_1_3m      |             109 |               57321 | 0.19%           |                     52 |                    0.8258 |                         0 |                         8 |

## Recent monthly label distribution
| month      |   rows |   tickers | future_max_return_1_3m_mean   | future_max_return_1_3m_p90   | future_max_return_1_3m_p95   | future_max_return_1_3m_max   |   label_top10_1_3m_count |   label_top5_1_3m_count |   label_boom30_top10_1_3m_count |   label_boom40_top10_1_3m_count |   label_boom50_top5_1_3m_count |   label_mega100_1_3m_count |
|:-----------|-------:|----------:|:------------------------------|:-----------------------------|:-----------------------------|:-----------------------------|-------------------------:|------------------------:|--------------------------------:|--------------------------------:|-------------------------------:|---------------------------:|
| 2025-07-31 |    445 |       445 | 10.16%                        | 20.79%                       | 30.43%                       | 364.42%                      |                       45 |                      23 |                              24 |                              15 |                             12 |                          5 |
| 2025-08-31 |    445 |       445 | 7.52%                         | 21.04%                       | 28.97%                       | 325.54%                      |                       45 |                      23 |                              21 |                              12 |                             10 |                          4 |
| 2025-09-30 |    445 |       445 | 5.53%                         | 20.52%                       | 27.44%                       | 126.53%                      |                       45 |                      23 |                              18 |                               9 |                              4 |                          2 |
| 2025-10-31 |    446 |       446 | 10.31%                        | 22.57%                       | 29.16%                       | 189.09%                      |                       45 |                      23 |                              20 |                              11 |                              8 |                          1 |
| 2025-11-30 |    446 |       446 | 13.11%                        | 30.02%                       | 42.62%                       | 184.56%                      |                       45 |                      23 |                              45 |                              27 |                             14 |                          3 |
| 2025-12-31 |    446 |       446 | 12.14%                        | 30.64%                       | 43.30%                       | 167.66%                      |                       45 |                      23 |                              45 |                              27 |                             20 |                          1 |
| 2026-01-31 |    446 |       446 | 9.65%                         | 26.52%                       | 42.79%                       | 130.28%                      |                       45 |                      23 |                              36 |                              27 |                             18 |                          3 |
| 2026-02-28 |    446 |       446 | 6.01%                         | 24.64%                       | 41.64%                       | 166.77%                      |                       45 |                      23 |                              33 |                              24 |                             18 |                          7 |
| 2026-03-31 |    446 |       446 | 15.45%                        | 39.07%                       | 54.12%                       | 257.88%                      |                       45 |                      23 |                              45 |                              44 |                             23 |                          6 |
| 2026-04-30 |    446 |       446 | 10.33%                        | 28.49%                       | 40.05%                       | 107.40%                      |                       45 |                      23 |                              38 |                              23 |                             14 |                          2 |
| 2026-05-31 |    447 |       447 | 10.83%                        | 23.75%                       | 28.78%                       | 197.39%                      |                       45 |                      23 |                              22 |                              12 |                              4 |                          1 |
| 2026-06-30 |    448 |       448 | 7.57%                         | 25.65%                       | 35.12%                       | 174.98%                      |                       45 |                      23 |                              32 |                              15 |                             10 |                          1 |
| 2026-07-31 |    448 |       448 | 7.11%                         | 20.96%                       | 30.04%                       | 304.45%                      |                       45 |                      23 |                              23 |                              13 |                              5 |                          1 |
| 2026-08-31 |    448 |       448 | 4.97%                         | 17.27%                       | 21.26%                       | 73.72%                       |                       45 |                      23 |                               4 |                               2 |                              1 |                          0 |
| 2026-09-30 |    448 |       448 | 10.60%                        | 24.67%                       | 28.39%                       | 47.15%                       |                       45 |                      23 |                              20 |                               5 |                              0 |                          0 |
| 2026-10-31 |    449 |       449 | 1.76%                         | 10.92%                       | 15.34%                       | 34.80%                       |                       45 |                      23 |                               3 |                               0 |                              0 |                          0 |
| 2026-11-30 |    449 |       449 | 1.01%                         | 4.29%                        | 5.72%                        | 23.42%                       |                       45 |                      23 |                               0 |                               0 |                              0 |                          0 |
| 2026-12-31 |    450 |       450 |                               |                              |                              |                              |                        0 |                       0 |                               0 |                               0 |                              0 |                          0 |

## Feature missingness report
A feature is dropped if `missing_rate > 35%` or `non_null_rows < 1000`.

### Highest-missing candidate features
| feature                       | feature_group     |   missing_count | missing_rate   |   non_null_rows | non_null_rate   | first_valid_month   | last_valid_month   | dropped   |   drop_reason |
|:------------------------------|:------------------|----------------:|:---------------|----------------:|:----------------|:--------------------|:-------------------|:----------|--------------:|
| up_day_volume_ratio_3m        | volume_flow       |             484 | 0.84%          |           57287 | 99.16%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| up_day_dollar_volume_ratio_3m | volume_flow       |             484 | 0.84%          |           57287 | 99.16%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| rel_mom_12m_vs_qqq            | relative_strength |             357 | 0.62%          |           57414 | 99.38%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_12m                       | other_momentum    |             357 | 0.62%          |           57414 | 99.38%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_9m                        | other_momentum    |             263 | 0.46%          |           57508 | 99.54%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| volume_change_3m              | volume_flow       |             225 | 0.39%          |           57546 | 99.61%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| dollar_volume_change_3m       | volume_flow       |             225 | 0.39%          |           57546 | 99.61%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_7m                        | other_momentum    |             202 | 0.35%          |           57569 | 99.65%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_6m                        | core_momentum     |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_4m_vs_6m                  | core_momentum     |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_5m_vs_6m                  | core_momentum     |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_6m_first3m                | core_momentum     |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_6m_acceleration           | core_momentum     |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| ret_lag_6m                    | sequence_path     |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| rel_mom_6m_vs_qqq             | relative_strength |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_3m_vs_6m                  | other_momentum    |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| drawdown_12m                  | risk_drawdown     |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| drawdown_12m_abs              | risk_drawdown     |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| return_vol_ratio_6m           | risk_drawdown     |             170 | 0.29%          |           57601 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| volume_change_1m              | volume_flow       |             164 | 0.28%          |           57607 | 99.72%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| dollar_volume_change_1m       | volume_flow       |             164 | 0.28%          |           57607 | 99.72%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| ma100_slope_1m                | trend             |             160 | 0.28%          |           57611 | 99.72%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| volume_ma3_to_12m             | volume_flow       |             146 | 0.25%          |           57625 | 99.75%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_5m                        | core_momentum     |             141 | 0.24%          |           57630 | 99.76%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| core_mom_456_std              | core_momentum     |             141 | 0.24%          |           57630 | 99.76%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| ret_lag_5m                    | sequence_path     |             141 | 0.24%          |           57630 | 99.76%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| price_ma100_ratio             | trend             |             133 | 0.23%          |           57638 | 99.77%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| drawdown_change_3m            | drawdown_recovery |             123 | 0.21%          |           57648 | 99.79%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_4m                        | core_momentum     |             112 | 0.19%          |           57659 | 99.81%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| core_mom_456_avg              | core_momentum     |             112 | 0.19%          |           57659 | 99.81%          | 2016-01-31          | 2026-12-31         | False     |           nan |

### Dropped high-missing features
_No features dropped by missingness filter._

## Committed first-20k panel slice
`outputs/panel_head_20000.csv` contains the first 20,000 rows of the cleaned panel. It is committed for quick inspection and future model-design reference; the full panel remains in the GitHub Actions artifact.
Columns in slice: 125

## Model-design panel sample
This small committed sample contains historical labeled rows and recent examples for model-design inspection. The full panel is uploaded as a GitHub Actions artifact.
| sample_source                     | month      | ticker   |   adj_close | mom_3m   | mom_6m   | core_mom_456_avg   |   avg_dollar_volume_3m | large_move_freq_6m   | up_big_move_freq_6m   | liquid_vol_score   | future_max_return_1_3m   |   label_top10_1_3m |   label_boom30_top10_1_3m |   label_boom50_top5_1_3m |   label_mega100_1_3m |
|:----------------------------------|:-----------|:---------|------------:|:---------|:---------|:-------------------|-----------------------:|:---------------------|:----------------------|:-------------------|:-------------------------|-------------------:|--------------------------:|-------------------------:|---------------------:|
| historical_mega100_examples       | 2016-01-31 | FCX      |     4.134   | -60.92%  | -60.70%  | -56.55%            |            2.9085e+08  | 53.97%               | 11.90%                | 94.34%             | 204.35%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2016-01-31 | LEU      |     1.37    | -49.26%  | -65.23%  | -61.39%            |        74400.9         | 46.83%               | 10.32%                | 64.56%             | 229.20%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2016-01-31 | TRGP     |    14.072   | -59.11%  | -73.14%  | -63.68%            |            3.6601e+07  | 43.65%               | 9.52%                 | 68.99%             | 84.40%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2016-02-29 | LEU      |     1.32    | -21.43%  | -65.17%  | -57.67%            |        58517.2         | 51.59%               | 11.11%                | 64.64%             | 241.67%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2016-02-29 | DVN      |    13.4278  | -56.94%  | -53.27%  | -50.87%            |            2.13355e+08 | 44.44%               | 7.14%                 | 89.12%             | 85.36%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2016-02-29 | FCX      |     6.85704 | -6.72%   | -28.01%  | -28.05%            |            3.02486e+08 | 57.14%               | 15.08%                | 94.54%             | 83.49%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2016-02-29 | OKE      |    12.5893  | -16.37%  | -30.26%  | -26.52%            |            5.29858e+07 | 42.86%               | 9.52%                 | 71.45%             | 83.25%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2016-08-31 | LEU      |     3.46    | 14.19%   | 162.12%  | 49.10%             |       150004           | 42.86%               | 11.90%                | 65.19%             | 88.15%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2017-01-31 | PLUG     |     1.06    | -30.72%  | -40.78%  | -36.80%            |            4.82764e+06 | 25.40%               | 3.97%                 | 64.37%             | 111.32%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2017-02-28 | PLUG     |     1.08    | -21.17%  | -30.32%  | -32.19%            |            7.26119e+06 | 32.54%               | 5.56%                 | 65.45%             | 107.41%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2017-04-30 | CVNA     |     2.22    |          |          |                    |                        |                      |                       | 0.00%              | 84.41%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2017-05-31 | CVNA     |     2.01    |          |          |                    |                        |                      |                       | 0.00%              | 103.68%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2017-08-31 | ENPH     |     0.92    | 21.05%   | -48.60%  | -34.71%            |       600677           | 44.44%               | 7.14%                 | 65.16%             | 215.22%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2017-09-30 | ENPH     |     1.52    | 74.71%   | 10.95%   | 46.23%             |       821362           | 43.65%               | 10.32%                | 65.26%             | 90.79%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2017-10-31 | ENPH     |     1.53    | 62.77%   | 28.57%   | 68.58%             |       845932           | 46.03%               | 11.90%                | 65.34%             | 89.54%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2017-12-31 | ENPH     |     2.41    | 58.55%   | 177.01%  | 165.12%            |            2.1306e+06  | 50.00%               | 15.08%                | 65.55%             | 89.63%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2018-01-31 | ENPH     |     2.2     | 43.79%   | 134.04%  | 105.97%            |            2.52291e+06 | 52.38%               | 16.67%                | 65.65%             | 107.73%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2018-02-28 | AXON     |    34.83    | 39.99%   | 60.43%   | 55.23%             |            1.8877e+07  | 9.52%                | 0.79%                 | 58.45%             | 82.83%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2018-03-31 | TKO      |    32.457   | 18.14%   | 53.98%   | 39.32%             |            2.72076e+07 | 7.94%                | 1.59%                 | 57.96%             | 102.62%                  |                  1 |                         1 |                        1 |                    1 |
| historical_boom50_top5_examples   | 2018-04-30 | TKO      |    35.8641  | 12.92%   | 51.03%   | 40.74%             |            2.85679e+07 | 7.14%                | 0.79%                 | 49.18%             | 99.21%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2018-05-31 | CVNA     |     5.77    | 43.96%   | 77.98%   | 60.00%             |            2.393e+07   | 38.89%               | 11.11%                | 66.39%             | 124.40%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2018-12-31 | ENPH     |     4.73    | -2.47%   | -29.72%  | -17.83%            |            8.59184e+06 | 44.44%               | 9.52%                 | 65.00%             | 95.14%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2018-12-31 | LEU      |     1.69    | -37.17%  | -50.87%  | -40.69%            |        57707           | 47.62%               | 11.90%                | 65.15%             | 84.02%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2018-12-31 | PLUG     |     1.24    | -35.42%  | -38.61%  | -37.89%            |            4.00456e+06 | 20.63%               | 3.17%                 | 62.53%             | 93.55%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2019-01-31 | CVNA     |     7.43    | -4.13%   | -13.60%  | -31.12%            |            6.81669e+07 | 52.38%               | 11.90%                | 70.49%             | 92.62%                   |                  1 |                         1 |                        1 |                    0 |
| historical_boom50_top5_examples   | 2019-03-31 | ENPH     |     9.23    | 95.14%   | 90.31%   | 88.18%             |            1.57355e+07 | 40.48%               | 11.11%                | 65.09%             | 97.51%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2019-04-30 | ENPH     |    10.04    | 38.87%   | 121.15%  | 106.44%            |            1.86016e+07 | 39.68%               | 11.11%                | 65.19%             | 180.38%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2019-05-31 | ENPH     |    15.17    | 67.25%   | 180.93%  | 170.49%            |            3.08737e+07 | 39.68%               | 10.32%                | 66.24%             | 95.58%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2019-09-30 | LEU      |     3.65    | 11.96%   | 30.82%   | 20.11%             |        41961.8         | 45.24%               | 12.70%                | 65.00%             | 88.49%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2019-10-31 | PCG      |     6.0393  | -65.97%  | -72.60%  | -69.87%            |            1.31098e+08 | 50.00%               | 12.70%                | 82.45%             | 146.52%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2019-11-30 | ENPH     |    21.87    | -26.29%  | 44.17%   | 13.94%             |            1.27686e+08 | 43.65%               | 11.90%                | 81.38%             | 123.91%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2019-11-30 | PCG      |     7.30198 | -28.61%  | -56.37%  | -60.89%            |            1.33322e+08 | 52.38%               | 16.67%                | 82.34%             | 107.77%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-01-31 | EQT      |     5.58384 | -43.51%  | -59.75%  | -47.69%            |            5.7664e+07  | 39.68%               | 7.14%                 | 68.30%             | 142.54%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-01-31 | MRNA     |    20.51    | 22.45%   | 56.56%   | 38.59%             |            4.69805e+07 | 30.16%               | 7.94%                 | 66.16%             | 124.23%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-02-29 | EQT      |     5.44867 | -32.38%  | -41.79%  | -43.68%            |            5.53685e+07 | 42.86%               | 8.73%                 | 67.57%             | 148.55%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-02-29 | MRNA     |    25.93    | 27.36%   | 64.84%   | 60.84%             |            1.65444e+08 | 30.16%               | 8.73%                 | 83.15%             | 137.18%                  |                  1 |                         1 |                        1 |                    1 |
| historical_boom50_top5_examples   | 2020-03-31 | LEU      |     5.07    | -26.31%  | 38.90%   | 11.08%             |       310477           | 50.00%               | 14.29%                | 64.62%             | 98.03%                   |                  1 |                         1 |                        1 |                    0 |
| historical_boom50_top5_examples   | 2020-03-31 | WSM      |    18.6898  | -41.73%  | -36.62%  | -36.96%            |            5.74858e+07 | 19.84%               | 2.38%                 | 40.56%             | 97.49%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2020-03-31 | APA      |     3.53296 | -83.54%  | -83.36%  | -81.67%            |            1.29382e+08 | 31.75%               | 6.35%                 | 74.30%             | 223.92%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-03-31 | CVNA     |    11.018   | -40.15%  | -16.53%  | -30.26%            |            1.95395e+08 | 42.06%               | 11.11%                | 82.11%             | 118.19%                  |                  1 |                         1 |                        1 |                    1 |

## Latest clean panel sample
| month      | ticker   |   adj_close | mom_3m   | mom_6m   | core_mom_456_avg   |   avg_dollar_volume_3m | large_move_freq_6m   | up_big_move_freq_6m   | liquid_vol_score   | future_max_return_1_3m   |   label_boom30_top10_1_3m |   label_boom50_top5_1_3m |
|:-----------|:---------|------------:|:---------|:---------|:-------------------|-----------------------:|:---------------------|:----------------------|:-------------------|:-------------------------|--------------------------:|-------------------------:|
| 2026-12-31 | ALLE     |      192.37 | 25.10%   | 37.41%   | 28.14%             |            175,377,824 | 7.94%                | 1.59%                 | 35.75%             |                          |                         0 |                        0 |
| 2026-12-31 | AMCR     |       45.38 | 10.03%   | 7.78%    | 4.56%              |            148,747,691 | 11.90%               | 0.00%                 | 26.53%             |                          |                         0 |                        0 |
| 2026-12-31 | AME      |      241.52 | -2.37%   | 0.11%    | 1.10%              |            358,764,749 | 10.32%               | 0.00%                 | 37.56%             |                          |                         0 |                        0 |
| 2026-12-31 | AMGN     |      485.35 | 15.81%   | 35.59%   | 25.54%             |          1,270,507,135 | 13.49%               | 0.79%                 | 63.86%             |                          |                         0 |                        0 |
| 2026-12-31 | AMP      |      497.53 | 1.40%    | 9.16%    | -2.95%             |            301,169,420 | 7.94%                | 0.00%                 | 29.68%             |                          |                         0 |                        0 |
| 2026-12-31 | AMT      |      187.78 | 14.72%   | 16.04%   | 11.19%             |            531,342,663 | 9.52%                | 0.79%                 | 50.53%             |                          |                         0 |                        0 |
| 2026-12-31 | AON      |      333.37 | 20.76%   | 0.99%    | -0.72%             |            505,543,854 | 10.32%               | 0.00%                 | 46.43%             |                          |                         0 |                        0 |
| 2026-12-31 | AOS      |       66.97 | 19.52%   | 8.07%    | 11.35%             |             94,420,470 | 11.11%               | 0.79%                 | 28.98%             |                          |                         0 |                        0 |
| 2026-12-31 | APA      |       45.36 | 9.75%    | 40.96%   | 22.92%             |            258,466,665 | 22.22%               | 3.17%                 | 62.12%             |                          |                         0 |                        0 |
| 2026-12-31 | APD      |      318.48 | 15.22%   | 10.02%   | 7.44%              |            318,646,765 | 2.38%                | 1.59%                 | 33.05%             |                          |                         0 |                        0 |
| 2026-12-31 | APH      |       79.33 | -5.90%   | -9.88%   | -3.59%             |          1,088,131,098 | 27.78%               | 6.35%                 | 88.80%             |                          |                         0 |                        0 |
| 2026-12-31 | APO      |      120.51 | 4.33%    | 2.78%    | -3.91%             |            412,388,906 | 18.25%               | 2.38%                 | 64.55%             |                          |                         0 |                        0 |
| 2026-12-31 | APTV     |       37.98 | -11.72%  | -38.12%  | -28.67%            |            145,589,769 | 18.25%               | 1.59%                 | 48.97%             |                          |                         0 |                        0 |
| 2026-12-31 | ARE      |       39.62 | -16.52%  | -23.90%  | -22.44%            |            103,520,312 | 22.22%               | 4.76%                 | 54.89%             |                          |                         0 |                        0 |
| 2026-12-31 | ARES     |      137.75 | 18.58%   | 25.06%   | 10.32%             |            274,783,977 | 20.63%               | 3.17%                 | 60.50%             |                          |                         0 |                        0 |
| 2026-12-31 | ATO      |      172.64 | 11.07%   | 1.48%    | 2.42%              |            184,171,869 | 0.79%                | 0.00%                 | 9.55%              |                          |                         0 |                        0 |
| 2026-12-31 | AVY      |      186.44 | 9.83%    | 16.13%   | 11.83%             |            120,853,631 | 7.94%                | 0.00%                 | 17.92%             |                          |                         0 |                        0 |
| 2026-12-31 | AWK      |      157.04 | 22.02%   | 20.87%   | 17.90%             |            280,352,965 | 3.17%                | 0.79%                 | 27.08%             |                          |                         0 |                        0 |
| 2026-12-31 | AXON     |      367.14 | -13.11%  | -34.51%  | -33.38%            |            504,405,249 | 40.48%               | 11.11%                | 84.86%             |                          |                         0 |                        0 |
| 2026-12-31 | AXP      |      309.04 | 1.94%    | -8.10%   | -7.34%             |            959,439,157 | 5.56%                | 0.00%                 | 42.73%             |                          |                         0 |                        0 |
| 2026-12-31 | AZO      |     3145.99 | 11.16%   | -1.56%   | 2.64%              |            723,003,463 | 12.70%               | 0.79%                 | 56.95%             |                          |                         0 |                        0 |
| 2026-12-31 | BA       |      169.49 | -8.90%   | -21.70%  | -20.57%            |          1,530,236,852 | 14.29%               | 1.59%                 | 72.59%             |                          |                         0 |                        0 |
| 2026-12-31 | BAC      |       46.8  | -13.43%  | -16.89%  | -21.33%            |          2,039,551,316 | 4.76%                | 0.00%                 | 44.28%             |                          |                         0 |                        0 |
| 2026-12-31 | BALL     |       66.95 | 19.85%   | 7.96%    | 6.25%              |            135,981,330 | 7.14%                | 0.79%                 | 23.89%             |                          |                         0 |                        0 |
| 2026-12-31 | BAX      |       26.57 | 10.75%   | 24.72%   | 9.53%              |            164,592,329 | 22.22%               | 3.97%                 | 54.75%             |                          |                         0 |                        0 |
| 2026-12-31 | BBY      |      105.61 | 19.68%   | 40.64%   | 32.50%             |            298,579,975 | 20.63%               | 3.97%                 | 62.96%             |                          |                         0 |                        0 |
| 2026-12-31 | BDX      |      217.58 | 21.55%   | 44.63%   | 31.04%             |            359,893,989 | 7.14%                | 0.79%                 | 38.89%             |                          |                         0 |                        0 |
| 2026-12-31 | BEN      |       34.14 | 6.29%    | 3.66%    | 2.17%              |            127,824,879 | 8.73%                | 0.79%                 | 27.06%             |                          |                         0 |                        0 |
| 2026-12-31 | BF-B     |       30.45 | 16.22%   | 15.23%   | 12.57%             |             74,155,540 | 16.67%               | 3.17%                 | 45.23%             |                          |                         0 |                        0 |
| 2026-12-31 | BG       |       91.01 | -14.28%  | -13.56%  | -15.94%            |            183,723,447 | 14.29%               | 0.00%                 | 36.56%             |                          |                         0 |                        0 |

## Output files
- `data/seed_universe.csv`: ETF/index holdings universe with source metadata.
- `data/daily_prices.csv.gz`: downloaded historical daily OHLCV data, ignored by Git because it can be large.
- `outputs/raw_monthly_panel.csv`: full monthly panel before missingness feature deletion.
- `outputs/clean_monthly_panel.csv`: training-ready panel after high-missing feature deletion.
- `outputs/feature_missing_report.csv`: missingness statistics for candidate model features.
- `outputs/dropped_features.csv`: removed high-missing features.
- `outputs/label_summary.csv`: right-tail label distribution summary.
- `outputs/label_distribution_by_month.csv`: monthly tail-label distribution.
- `outputs/feature_manifest.txt`: final kept features and target columns.

## Notes
- ETF holdings URLs can change. If a source fails, check `data/holding_source_failures.csv` and add tickers to `data/manual_tickers.csv`.
- This project builds the panel only. Model training should read `outputs/clean_monthly_panel.csv`, choose a target label, and exclude all future/label columns from `X_train`.