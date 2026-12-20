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
| raw_rows           | 57757               |
| clean_rows         | 57757               |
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
| label_top10_1_3m        |            5811 |               57307 | 10.14%          |                    131 |                   44.0227 |                         0 |                        46 |
| label_top5_1_3m         |            2951 |               57307 | 5.15%           |                    131 |                   22.3561 |                         0 |                        23 |
| label_boom30_top10_1_3m |            2381 |               57307 | 4.15%           |                    129 |                   18.0379 |                         0 |                        45 |
| label_boom40_top10_1_3m |            1173 |               57307 | 2.05%           |                    122 |                    8.8864 |                         0 |                        45 |
| label_boom50_top5_1_3m  |             628 |               57307 | 1.10%           |                    117 |                    4.7576 |                         0 |                        23 |
| label_mega100_1_3m      |             109 |               57307 | 0.19%           |                     52 |                    0.8258 |                         0 |                         8 |

## Recent monthly label distribution
| month      |   rows |   tickers | future_max_return_1_3m_mean   | future_max_return_1_3m_p90   | future_max_return_1_3m_p95   | future_max_return_1_3m_max   |   label_top10_1_3m_count |   label_top5_1_3m_count |   label_boom30_top10_1_3m_count |   label_boom40_top10_1_3m_count |   label_boom50_top5_1_3m_count |   label_mega100_1_3m_count |
|:-----------|-------:|----------:|:------------------------------|:-----------------------------|:-----------------------------|:-----------------------------|-------------------------:|------------------------:|--------------------------------:|--------------------------------:|-------------------------------:|---------------------------:|
| 2025-07-31 |    446 |       446 | 10.19%                        | 20.95%                       | 30.88%                       | 364.42%                      |                       45 |                      23 |                              25 |                              15 |                             12 |                          5 |
| 2025-08-31 |    446 |       446 | 7.49%                         | 21.03%                       | 28.95%                       | 325.54%                      |                       45 |                      23 |                              21 |                              12 |                             10 |                          4 |
| 2025-09-30 |    446 |       446 | 5.56%                         | 20.48%                       | 27.43%                       | 126.53%                      |                       45 |                      23 |                              18 |                               9 |                              4 |                          2 |
| 2025-10-31 |    447 |       447 | 10.42%                        | 22.68%                       | 29.31%                       | 189.09%                      |                       45 |                      23 |                              21 |                              11 |                              8 |                          1 |
| 2025-11-30 |    447 |       447 | 13.14%                        | 30.01%                       | 42.59%                       | 184.56%                      |                       45 |                      23 |                              45 |                              27 |                             14 |                          3 |
| 2025-12-31 |    447 |       447 | 12.12%                        | 30.63%                       | 43.23%                       | 167.66%                      |                       45 |                      23 |                              45 |                              27 |                             20 |                          1 |
| 2026-01-31 |    447 |       447 | 9.64%                         | 26.47%                       | 42.76%                       | 130.28%                      |                       45 |                      23 |                              36 |                              27 |                             18 |                          3 |
| 2026-02-28 |    447 |       447 | 5.97%                         | 24.59%                       | 41.62%                       | 166.77%                      |                       45 |                      23 |                              33 |                              24 |                             18 |                          7 |
| 2026-03-31 |    447 |       447 | 15.54%                        | 40.16%                       | 54.04%                       | 257.88%                      |                       45 |                      23 |                              45 |                              45 |                             23 |                          6 |
| 2026-04-30 |    447 |       447 | 10.38%                        | 28.59%                       | 40.10%                       | 107.40%                      |                       45 |                      23 |                              39 |                              24 |                             14 |                          2 |
| 2026-05-31 |    448 |       448 | 10.91%                        | 23.82%                       | 29.66%                       | 197.39%                      |                       45 |                      23 |                              23 |                              13 |                              5 |                          1 |
| 2026-06-30 |    449 |       449 | 7.55%                         | 25.86%                       | 35.11%                       | 174.98%                      |                       45 |                      23 |                              32 |                              15 |                             10 |                          1 |
| 2026-07-31 |    449 |       449 | 7.13%                         | 21.05%                       | 29.95%                       | 304.45%                      |                       45 |                      23 |                              23 |                              13 |                              5 |                          1 |
| 2026-08-31 |    449 |       449 | 4.97%                         | 17.24%                       | 21.26%                       | 73.72%                       |                       45 |                      23 |                               4 |                               2 |                              1 |                          0 |
| 2026-09-30 |    449 |       449 | 10.62%                        | 24.30%                       | 28.00%                       | 65.83%                       |                       45 |                      23 |                              19 |                               5 |                              1 |                          0 |
| 2026-10-31 |    450 |       450 | 1.95%                         | 11.46%                       | 16.68%                       | 64.96%                       |                       46 |                      23 |                               4 |                               1 |                              1 |                          0 |
| 2026-11-30 |    450 |       450 | -1.51%                        | 6.12%                        | 10.72%                       | 38.11%                       |                       46 |                      23 |                               3 |                               0 |                              0 |                          0 |
| 2026-12-31 |    450 |       450 |                               |                              |                              |                              |                        0 |                       0 |                               0 |                               0 |                              0 |                          0 |

## Feature missingness report
A feature is dropped if `missing_rate > 35%` or `non_null_rows < 1000`.

### Highest-missing candidate features
| feature                       | feature_group     |   missing_count | missing_rate   |   non_null_rows | non_null_rate   | first_valid_month   | last_valid_month   | dropped   |   drop_reason |
|:------------------------------|:------------------|----------------:|:---------------|----------------:|:----------------|:--------------------|:-------------------|:----------|--------------:|
| up_day_volume_ratio_3m        | volume_flow       |             487 | 0.84%          |           57270 | 99.16%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| up_day_dollar_volume_ratio_3m | volume_flow       |             487 | 0.84%          |           57270 | 99.16%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| rel_mom_12m_vs_qqq            | relative_strength |             380 | 0.66%          |           57377 | 99.34%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_12m                       | other_momentum    |             380 | 0.66%          |           57377 | 99.34%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_9m                        | other_momentum    |             280 | 0.48%          |           57477 | 99.52%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| volume_change_3m              | volume_flow       |             230 | 0.40%          |           57527 | 99.60%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| dollar_volume_change_3m       | volume_flow       |             230 | 0.40%          |           57527 | 99.60%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_7m                        | other_momentum    |             215 | 0.37%          |           57542 | 99.63%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_6m                        | core_momentum     |             181 | 0.31%          |           57576 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_4m_vs_6m                  | core_momentum     |             181 | 0.31%          |           57576 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_5m_vs_6m                  | core_momentum     |             181 | 0.31%          |           57576 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_6m_first3m                | core_momentum     |             181 | 0.31%          |           57576 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_6m_acceleration           | core_momentum     |             181 | 0.31%          |           57576 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| ret_lag_6m                    | sequence_path     |             181 | 0.31%          |           57576 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| rel_mom_6m_vs_qqq             | relative_strength |             181 | 0.31%          |           57576 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_3m_vs_6m                  | other_momentum    |             181 | 0.31%          |           57576 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| return_vol_ratio_6m           | risk_drawdown     |             181 | 0.31%          |           57576 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| drawdown_12m                  | risk_drawdown     |             180 | 0.31%          |           57577 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| drawdown_12m_abs              | risk_drawdown     |             180 | 0.31%          |           57577 | 99.69%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| ma100_slope_1m                | trend             |             170 | 0.29%          |           57587 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| volume_change_1m              | volume_flow       |             165 | 0.29%          |           57592 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| dollar_volume_change_1m       | volume_flow       |             165 | 0.29%          |           57592 | 99.71%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| volume_ma3_to_12m             | volume_flow       |             155 | 0.27%          |           57602 | 99.73%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_5m                        | core_momentum     |             150 | 0.26%          |           57607 | 99.74%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| core_mom_456_std              | core_momentum     |             150 | 0.26%          |           57607 | 99.74%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| ret_lag_5m                    | sequence_path     |             150 | 0.26%          |           57607 | 99.74%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| price_ma100_ratio             | trend             |             141 | 0.24%          |           57616 | 99.76%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| drawdown_change_3m            | drawdown_recovery |             131 | 0.23%          |           57626 | 99.77%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| mom_4m                        | core_momentum     |             119 | 0.21%          |           57638 | 99.79%          | 2016-01-31          | 2026-12-31         | False     |           nan |
| core_mom_456_avg              | core_momentum     |             119 | 0.21%          |           57638 | 99.79%          | 2016-01-31          | 2026-12-31         | False     |           nan |

### Dropped high-missing features
_No features dropped by missingness filter._

## Committed first-20k panel slice
`outputs/panel_head_20000.csv` contains the first 20,000 rows of the cleaned panel. It is committed for quick inspection and future model-design reference; the full panel remains in the GitHub Actions artifact.
Columns in slice: 125

## Model-design panel sample
This small committed sample contains historical labeled rows and recent examples for model-design inspection. The full panel is uploaded as a GitHub Actions artifact.
| sample_source                     | month      | ticker   |   adj_close | mom_3m   | mom_6m   | core_mom_456_avg   |   avg_dollar_volume_3m | large_move_freq_6m   | up_big_move_freq_6m   | liquid_vol_score   | future_max_return_1_3m   |   label_top10_1_3m |   label_boom30_top10_1_3m |   label_boom50_top5_1_3m |   label_mega100_1_3m |
|:----------------------------------|:-----------|:---------|------------:|:---------|:---------|:-------------------|-----------------------:|:---------------------|:----------------------|:-------------------|:-------------------------|-------------------:|--------------------------:|-------------------------:|---------------------:|
| historical_mega100_examples       | 2016-01-31 | FCX      |     4.134   | -60.92%  | -60.70%  | -56.55%            |            2.9085e+08  | 53.97%               | 11.90%                | 94.32%             | 204.35%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2016-01-31 | LEU      |     1.37    | -49.26%  | -65.23%  | -61.39%            |        74400.9         | 46.83%               | 10.32%                | 64.56%             | 229.20%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2016-01-31 | TRGP     |    14.072   | -59.11%  | -73.14%  | -63.68%            |            3.6601e+07  | 43.65%               | 9.52%                 | 69.00%             | 84.40%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2016-02-29 | LEU      |     1.32    | -21.43%  | -65.17%  | -57.67%            |        58517.2         | 51.59%               | 11.11%                | 64.64%             | 241.67%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2016-02-29 | DVN      |    13.3217  | -56.94%  | -53.27%  | -50.87%            |            2.1167e+08  | 44.44%               | 7.14%                 | 89.01%             | 85.36%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2016-02-29 | FCX      |     6.85705 | -6.72%   | -28.01%  | -28.05%            |            3.02486e+08 | 57.14%               | 15.08%                | 94.52%             | 83.49%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2016-02-29 | OKE      |    12.5893  | -16.37%  | -30.26%  | -26.52%            |            5.29858e+07 | 42.86%               | 9.52%                 | 71.38%             | 83.25%                   |                  1 |                         1 |                        1 |                    0 |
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
| yearly_top_future_return_examples | 2018-02-28 | AXON     |    34.83    | 39.99%   | 60.43%   | 55.23%             |            1.8877e+07  | 9.52%                | 0.79%                 | 58.44%             | 82.83%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2018-03-31 | TKO      |    32.3384  | 18.14%   | 53.98%   | 39.32%             |            2.71082e+07 | 7.94%                | 1.59%                 | 57.94%             | 102.62%                  |                  1 |                         1 |                        1 |                    1 |
| historical_boom50_top5_examples   | 2018-04-30 | TKO      |    35.733   | 12.92%   | 51.03%   | 40.74%             |            2.84635e+07 | 7.14%                | 0.79%                 | 49.14%             | 99.21%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2018-05-31 | CVNA     |     5.77    | 43.96%   | 77.98%   | 60.00%             |            2.393e+07   | 38.89%               | 11.11%                | 66.40%             | 124.40%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2018-12-31 | ENPH     |     4.73    | -2.47%   | -29.72%  | -17.83%            |            8.59184e+06 | 44.44%               | 9.52%                 | 65.00%             | 95.14%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2018-12-31 | LEU      |     1.69    | -37.17%  | -50.87%  | -40.69%            |        57707           | 47.62%               | 11.90%                | 65.15%             | 84.02%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2018-12-31 | PLUG     |     1.24    | -35.42%  | -38.61%  | -37.89%            |            4.00456e+06 | 20.63%               | 3.17%                 | 62.52%             | 93.55%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2019-01-31 | CVNA     |     7.43    | -4.13%   | -13.60%  | -31.12%            |            6.81669e+07 | 52.38%               | 11.90%                | 70.42%             | 92.62%                   |                  1 |                         1 |                        1 |                    0 |
| historical_boom50_top5_examples   | 2019-03-31 | ENPH     |     9.23    | 95.14%   | 90.31%   | 88.18%             |            1.57355e+07 | 40.48%               | 11.11%                | 65.09%             | 97.51%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2019-04-30 | ENPH     |    10.04    | 38.87%   | 121.15%  | 106.44%            |            1.86016e+07 | 39.68%               | 11.11%                | 65.19%             | 180.38%                  |                  1 |                         1 |                        1 |                    1 |
| yearly_top_future_return_examples | 2019-05-31 | ENPH     |    15.17    | 67.25%   | 180.93%  | 170.49%            |            3.08737e+07 | 39.68%               | 10.32%                | 66.24%             | 95.58%                   |                  1 |                         1 |                        1 |                    0 |
| yearly_top_future_return_examples | 2019-09-30 | LEU      |     3.65    | 11.96%   | 30.82%   | 20.11%             |        41961.8         | 45.24%               | 12.70%                | 65.00%             | 88.49%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2019-10-31 | PCG      |     6.0393  | -65.97%  | -72.60%  | -69.87%            |            1.31098e+08 | 50.00%               | 12.70%                | 82.41%             | 146.52%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2019-11-30 | ENPH     |    21.87    | -26.29%  | 44.17%   | 13.94%             |            1.27686e+08 | 43.65%               | 11.90%                | 81.33%             | 123.91%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2019-11-30 | PCG      |     7.30198 | -28.61%  | -56.37%  | -60.89%            |            1.33322e+08 | 52.38%               | 16.67%                | 82.30%             | 107.77%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-01-31 | EQT      |     5.58384 | -43.51%  | -59.75%  | -47.69%            |            5.7664e+07  | 39.68%               | 7.14%                 | 68.39%             | 142.54%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-01-31 | MRNA     |    20.51    | 22.45%   | 56.56%   | 38.59%             |            4.69805e+07 | 30.16%               | 7.94%                 | 66.16%             | 124.23%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-02-29 | EQT      |     5.44867 | -32.38%  | -41.79%  | -43.68%            |            5.53685e+07 | 42.86%               | 8.73%                 | 67.57%             | 148.55%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-02-29 | MRNA     |    25.93    | 27.36%   | 64.84%   | 60.84%             |            1.65444e+08 | 30.16%               | 8.73%                 | 83.11%             | 137.18%                  |                  1 |                         1 |                        1 |                    1 |
| historical_boom50_top5_examples   | 2020-03-31 | LEU      |     5.07    | -26.31%  | 38.90%   | 11.08%             |       310477           | 50.00%               | 14.29%                | 64.62%             | 98.03%                   |                  1 |                         1 |                        1 |                    0 |
| historical_boom50_top5_examples   | 2020-03-31 | WSM      |    18.6898  | -41.73%  | -36.62%  | -36.96%            |            5.74858e+07 | 19.84%               | 2.38%                 | 40.55%             | 97.49%                   |                  1 |                         1 |                        1 |                    0 |
| historical_mega100_examples       | 2020-03-31 | APA      |     3.53296 | -83.54%  | -83.36%  | -81.67%            |            1.29382e+08 | 31.75%               | 6.35%                 | 74.24%             | 223.92%                  |                  1 |                         1 |                        1 |                    1 |
| historical_mega100_examples       | 2020-03-31 | CVNA     |    11.018   | -40.15%  | -16.53%  | -30.26%            |            1.95395e+08 | 42.06%               | 11.11%                | 82.07%             | 118.19%                  |                  1 |                         1 |                        1 |                    1 |

## Latest clean panel sample
| month      | ticker   |   adj_close | mom_3m   | mom_6m   | core_mom_456_avg   |   avg_dollar_volume_3m | large_move_freq_6m   | up_big_move_freq_6m   | liquid_vol_score   | future_max_return_1_3m   |   label_boom30_top10_1_3m |   label_boom50_top5_1_3m |
|:-----------|:---------|------------:|:---------|:---------|:-------------------|-----------------------:|:---------------------|:----------------------|:-------------------|:-------------------------|--------------------------:|-------------------------:|
| 2026-12-31 | AMCR     |       40.55 | -1.68%   | -3.69%   | -6.56%             |            154,916,955 | 11.90%               | 0.00%                 | 26.53%             |                          |                         0 |                        0 |
| 2026-12-31 | AME      |      240    | -2.98%   | -0.52%   | 0.47%              |            362,351,860 | 10.32%               | 0.00%                 | 38.09%             |                          |                         0 |                        0 |
| 2026-12-31 | AMGN     |      475.54 | 13.47%   | 32.85%   | 23.01%             |          1,285,178,393 | 12.70%               | 0.79%                 | 62.80%             |                          |                         0 |                        0 |
| 2026-12-31 | AMP      |      470.05 | -4.20%   | 3.13%    | -8.31%             |            292,238,832 | 8.73%                | 0.00%                 | 30.24%             |                          |                         0 |                        0 |
| 2026-12-31 | AMT      |      198.26 | 21.12%   | 22.52%   | 17.39%             |            558,399,038 | 9.52%                | 0.79%                 | 50.98%             |                          |                         0 |                        0 |
| 2026-12-31 | AON      |      320.01 | 15.92%   | -3.05%   | -4.69%             |            446,931,616 | 11.11%               | 0.00%                 | 46.10%             |                          |                         0 |                        0 |
| 2026-12-31 | AOS      |       60.86 | 8.62%    | -1.79%   | 1.19%              |             96,586,486 | 9.52%                | 0.79%                 | 27.64%             |                          |                         0 |                        0 |
| 2026-12-31 | APA      |       40.28 | -2.54%   | 25.17%   | 9.16%              |            255,083,281 | 20.63%               | 3.17%                 | 61.16%             |                          |                         0 |                        0 |
| 2026-12-31 | APD      |      289.32 | 4.67%    | -0.05%   | -2.40%             |            318,030,159 | 3.17%                | 1.59%                 | 33.61%             |                          |                         0 |                        0 |
| 2026-12-31 | APH      |       78.62 | -6.74%   | -10.68%  | -4.45%             |          1,144,476,083 | 28.57%               | 6.35%                 | 89.27%             |                          |                         0 |                        0 |
| 2026-12-31 | APO      |      114.12 | -1.20%   | -2.67%   | -9.01%             |            438,948,136 | 19.84%               | 3.17%                 | 69.20%             |                          |                         0 |                        0 |
| 2026-12-31 | APTV     |       36.25 | -15.74%  | -40.94%  | -31.92%            |            137,055,127 | 18.25%               | 1.59%                 | 48.26%             |                          |                         0 |                        0 |
| 2026-12-31 | ARE      |       38.42 | -19.05%  | -26.21%  | -24.79%            |            136,045,550 | 21.43%               | 3.97%                 | 55.20%             |                          |                         0 |                        0 |
| 2026-12-31 | ARES     |      128.29 | 11.66%   | 17.77%   | 3.89%              |            266,123,287 | 22.22%               | 3.17%                 | 60.45%             |                          |                         0 |                        0 |
| 2026-12-31 | ATO      |      162.99 | 4.87%    | -4.20%   | -3.31%             |            195,604,762 | 0.79%                | 0.00%                 | 10.06%             |                          |                         0 |                        0 |
| 2026-12-31 | AVY      |      173.48 | 2.20%    | 8.06%    | 4.06%              |            110,583,850 | 7.14%                | 0.00%                 | 16.49%             |                          |                         0 |                        0 |
| 2026-12-31 | AWK      |      153.86 | 19.55%   | 18.42%   | 15.51%             |            294,504,867 | 3.17%                | 0.79%                 | 27.25%             |                          |                         0 |                        0 |
| 2026-12-31 | AXON     |      440.81 | 4.33%    | -21.37%  | -20.01%            |            523,740,608 | 42.86%               | 12.70%                | 85.82%             |                          |                         0 |                        0 |
| 2026-12-31 | AXP      |      302.22 | -0.31%   | -10.13%  | -9.38%             |            953,929,282 | 7.14%                | 0.00%                 | 44.29%             |                          |                         0 |                        0 |
| 2026-12-31 | AZO      |     2929.2  | 3.50%    | -8.35%   | -4.44%             |            698,610,835 | 13.49%               | 0.79%                 | 58.88%             |                          |                         0 |                        0 |
| 2026-12-31 | BA       |      156.34 | -15.97%  | -27.78%  | -26.73%            |          1,563,784,244 | 13.49%               | 0.79%                 | 68.50%             |                          |                         0 |                        0 |
| 2026-12-31 | BAC      |       46.56 | -13.88%  | -17.31%  | -21.73%            |          2,069,723,442 | 4.76%                | 0.00%                 | 44.61%             |                          |                         0 |                        0 |
| 2026-12-31 | BALL     |       62.34 | 11.60%   | 0.53%    | -1.07%             |            141,171,482 | 7.94%                | 0.79%                 | 24.89%             |                          |                         0 |                        0 |
| 2026-12-31 | BAX      |       25.75 | 7.33%    | 20.87%   | 6.15%              |            157,476,245 | 21.43%               | 3.97%                 | 53.77%             |                          |                         0 |                        0 |
| 2026-12-31 | BBY      |       95.92 | 9.82%    | 29.05%   | 21.58%             |            302,502,020 | 19.05%               | 3.97%                 | 62.21%             |                          |                         0 |                        0 |
| 2026-12-31 | BDX      |      207.93 | 16.75%   | 38.91%   | 25.86%             |            362,479,799 | 7.14%                | 0.79%                 | 38.35%             |                          |                         0 |                        0 |
| 2026-12-31 | BEN      |       31.12 | -3.11%   | -5.51%   | -6.87%             |            130,271,670 | 10.32%               | 0.79%                 | 29.61%             |                          |                         0 |                        0 |
| 2026-12-31 | BF-B     |       27.36 | 5.24%    | 4.35%    | 1.93%              |             72,326,369 | 15.08%               | 3.17%                 | 43.50%             |                          |                         0 |                        0 |
| 2026-12-31 | BG       |       87.03 | -18.03%  | -17.34%  | -19.62%            |            162,293,780 | 12.70%               | 0.00%                 | 33.04%             |                          |                         0 |                        0 |
| 2026-12-31 | BIIB     |      298.74 | 32.26%   | 38.27%   | 41.12%             |            354,458,804 | 14.29%               | 3.17%                 | 63.98%             |                          |                         0 |                        0 |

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