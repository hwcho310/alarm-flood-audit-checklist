# Alarm-Flood & Zero-Leakage 5-Minute Audit Kit (`C1-C6`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-green.svg)](https://www.python.org/)
[![Standard: ANSI/ISA-18.2 & IEC 61511](https://img.shields.io/badge/Standard-ISA--18.2%20%7C%20IEC--61511-orange.svg)](#non-compensatory-hard-gates-c1-c6)

**Your anomaly detector has 0.95 AUROC — and still triggers 23 false alarms/hour in production.**

Drop in any anomaly detector's continuous score CSV and run **one command** to generate a board-ready **Go / No-Go HTML Audit Report** (with inline timeline SVG + Fake Zero-Latency Illusion detection) grounded in **ANSI/ISA-18.2** and **IEC 61511 Process Safety Time (PST)**.

---

## 30-Second Quickstart

```bash
pip install -r requirements.txt

# 1. Instant 2-second built-in demo (no CSV required)
python3 alarm_flood_audit_kit_v2.py --demo

# 2. Audit your own model CSV (columns: score, label [, split])
python3 alarm_flood_audit_kit_v2.py --csv my_predictions.csv --dt 60 --pst 1800 --act 600 --out-html audit_report.html
```

---

## Why This Exists: 1,012 Real Chronological Streams Benchmark

We audited **1,012 100% real public & field chronological streams** (**53,920 real incidents**, **811,323 unseen normal hours** across OT/ICS, Network/Botnet, Cloud/AIOps, and Industrial Sensors — zero synthetic curves, zero shuffled tables, strict Zero-Leakage calibration):

| Method | 6/6 Hard-Gate Pass | 5+/6 Pass | Zero-Flood | Mean FPR | Mean Toggles/hr |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Raw Thresholding (`p99`) | 167 (16.5%) | 670 (66.2%) | 859 (84.9%) | 20.80% | 22.92 /h |
| Standard Hysteresis (`Safe Gate`) | 121 (12.0%) | 779 (77.0%) | 1,011 (99.9%) | 21.04% | 1.03 /h |
| **Enterprise Mode A (Max-AUROC / Zero-Flood)** | **385 (38.0%)** | **898 (88.7%)** | **1,012 (100.0%)** | **8.46%** | 1.77 /h |
| **Enterprise Mode B (Ultra-Low-FPR / High-GO)** | **442 (43.7%)** | **915 (90.4%)** | **1,010 (99.8%)** | **5.57%** | 1.67 /h |

See [`1012_Real_Streams_SafeZone_Benchmark_Summary.csv`](1012_Real_Streams_SafeZone_Benchmark_Summary.csv) for the full 4-axis breakdown.

---

## Non-Compensatory Hard Gates (C1-C6)

A detector earns **`GO (PASS 6/6)`** only if it satisfies **every** constraint simultaneously:
1. **C1 — Zero-Leakage**: Threshold calibrated strictly on healthy `train_normal` scores.
2. **C2 — Zero Alarm Flood (`Flood == 0.0%`)**: Never exceeds 10 alarms per 10-minute window on unseen normal operation (ANSI/ISA-18.2).
3. **C3 — Sustainable Alarm Rate (`AR_10m <= 2.0`)**: Average normal alarm rate within operator cognitive load limits.
4. **C4 — Anti-Chattering (`Toggles/hr <= 5.0`)**: Prevents rapid ON/OFF alarm fatigue.
5. **C5 — Normal FPR Bound (`FPR <= 6.0%`)**: Limits time spent in false alarm state.
6. **C6 — IEC 61511 PST Margin (`Feasible Rate >= 80.0%`)**: Detects incidents early enough to leave positive operator action margin (`PST - (T_detect + T_action) > 0`).

---

## Pro Starter Bundle ($15) & Enterprise B2B PoC

- **Complete $15 Starter Bundle (Gumroad)**: Includes printable English & Korean C1-C6 PDF Checklists, the bilingual 1,012-stream Executive 1-Pager HTML brief, Colab starter notebook, and team audit templates -> `https://hwcho.gumroad.com/l/alarm-flood-audit-kit`
- **Enterprise B2B PoC**: Failed C1-C6 on your plant, SOC, or cloud telemetry due to baseline drift or latency lag? Contact **hwcho3100@gmail.com** to run a private PoC with our Enterprise Causal Engine (**3.65x higher 6/6 pass rate** and **5.57% avg FPR** across 1,012 real streams).

---
**Open-source repository (MIT)**: https://github.com/hwcho310/alarm-flood-audit-checklist  
**Author**: HW Cho (`hwcho3100@gmail.com`)
