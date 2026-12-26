# 10-Domain Real-Data Alarm-Flood Benchmark Cheat Sheet (Safe Zone)

> **Scope**: Pre-deployment C1–C6 audit benchmarks across 10 public real-world datasets (15,627 unseen normal hours + 39,523 LLM training steps), evaluated with strict zero-leakage train-normal 95th-percentile thresholding and standard causal hysteresis gating (`min_persist = 3`, `release_ratio = 0.7`).
> *Diagnostic note*: Contains statistical benchmark summaries only; no proprietary adaptation algorithms or source implementations are included.

| # | Domain / Dataset | Scale & Unseen Normal | AUROC | Pt-F1 | Feas (C6) | AR_10m (Raw → Gate) | Toggles/hr (Raw → Gate) | FPR_norm | v1.0 C1–C6 |
|---|---|---|---:|---:|---:|---:|---:|---:|---|
| D1 | ASHRAE RP-1043 Chiller | 41 fault runs, 14.42 h | 0.9452 | 0.9131 | 100% | 0.95 → 0.17 | 11.2 → 2.0 | 5.12% | PASS (6/6) |
| D2 | SKAB Water Pump/Valve | 34 runs, 8 ch, 5.30 h | 0.6573 | 0.5289 | 100%* | 11.20 → 3.21 | 134.4 → 32.5 | 92.42% | FAIL (C3, C4, C5) |
| D3 | HAI 21.03 ICS Boiler/Turbine | 5 attacks, 55 ch, 11.83 h | 0.9538 | 0.1204 | 100% | 34.32 → 5.10 | 412.2 → 61.6 | 21.12% | FAIL (C3, C4, C5) |
| D4 | UCI MetroPT-3 Air Compressor | 4 failures, 7 ch, 285.94 h | 0.9828 | 0.4341 | 75% (2h) / 100% (24h) | 1.06 → 0.15 | 12.7 → 1.8 | 5.90% | FAIL (5/6: C6 at 2h) |
| D5 | CHB-MIT Scalp EEG (`chb01`) | 4 seizures, 22 ch, 1.00 h | 0.8679 | 0.4206 | 75% (3/4) | 16.10 → 2.40 | 214.0 → 24.0 | 2.42% | FAIL (C3, C4, C6) |
| D6 | ParVL 1B/2B/8B LLM Training | 11 runs, 39,523 steps | 0.5244 | 0.0028 | 4% | 0.62 → 0.03 /600st | 7.5 → 0.4 /3600st | 0.02% | FAIL (C6) |
| D7 | NASA SMAP/MSL Spacecraft | 67 ep, 55 cont. ch, 3,346.65 h | 0.6888 | 0.2938 | 36% | 0.19 → 0.03 | 2.28 → 0.35 | 10.46% | FAIL (C5, C6) |
| D8 | OmniAnomaly SMD Server | 8 machines, 112 ep, 3,043.87 h | 0.8150 | 0.1719 | 92%* | 0.47 → 0.07 | 5.61 → 0.79 | 51.34% | FAIL (5/6: C5) |
| D9 | NAB Cloud/Web | 24 streams, 48 win, 8,698.42 h | 0.6451 | 0.2110 | 25% | 0.05 → 0.02 | 0.62 → 0.28 | 12.74% | FAIL (C5, C6) |
| D10 | USGS Ridgecrest 2019 M7.1 | 7,003 quakes, 5 ch, 219.33 h (n=1) | 0.8924 | 0.8356 | 100% | 0.026 → 0.0015 | 0.31 → 0.018 | 0.38% | PASS (6/6) |

*\*Note on fake zero-latency illusion*: In D2 SKAB and D8 SMD, baseline drift left alarms latched ON during normal segments (`FPR_norm` 92.42% / 51.34%), inflating apparent feasibility rates. Always verify C5 (`FPR_norm <= 6.0%`) and C2 (`Flood% == 0.0%`) before trusting `median_t_detect_s == 0`.

## Key Takeaways (Standard Hysteresis Gate Only)
- Standard 3-step persistence + hysteresis (`release = 0.7 × thr`) cut chattering (`Toggles/hr`) by **54%–97%** across all 10 domains.
- **2 of 10 domains** passed all 6/6 non-compensatory constraints (C1–C6) under static train-normal 95th-percentile thresholding (D1 ASHRAE Chiller, D10 USGS Ridgecrest `n=1`).
- High AUROC alone did **not** guarantee deployment readiness: **D3 HAI 21.03** (`AUROC 0.9538`) failed C3/C4/C5 and **D4 MetroPT-3** (`AUROC 0.9828`) missed C6 in a 2-hour window (4/4 caught in 24h window).
