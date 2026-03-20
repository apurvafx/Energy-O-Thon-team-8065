# ⚡ AI-Based Energy Management System
### Energy-O-Thon 2026 · Qualifying Round · Concept & Design Stage

> A predictive, optimization-driven AI dispatcher that resolves industrial power deficits **15 minutes before they occur** — balancing cost, carbon emissions, and operational risk in real time.

📄 **View the full solution write-up:** [https://solution-team8065.netlify.app](https://solution-team8065.netlify.app)

---

## 🚨 The Problem

Modern industrial plants (metallurgical facilities, oil refineries) run on hybrid energy systems — grid power + renewables. A single weather anomaly can collapse renewable generation within minutes:

| Parameter | Value |
|---|---|
| Total plant consumption | 500 MW |
| City grid hard limit | 350 MW |
| Renewable drop (storm) | 150 MW → 60 MW |
| **Instant power deficit** | **90 MW** |

Traditional systems react *after* the deficit occurs. With diesel generators needing 5–10 minutes to warm up, reactive dispatch always arrives late — incurring full startup delay penalties.

---

## 🧠 Solution Overview

A closed-loop AI pipeline that **predicts** deficits 15 minutes ahead and dispatches resources optimally before the event materializes.

```
IoT Sensors → Fault Detection → LSTM Forecast → LP Optimizer → Actuators → ESG Report
                                    ↑_______________________________________|
                                              Closed-loop feedback
```

---

## 📐 Mathematical Framework

### Loss Function

$$Z_{\text{total}} = \underbrace{150D}_{\text{fuel cost}} + \underbrace{\beta(0.9D \cdot 90)}_{\text{ESG penalty}} + \underbrace{C_{\text{shed}}(L)}_{\text{production loss}} + \underbrace{P_{\text{def}} \cdot \Delta t \cdot \lambda}_{\text{risk}}$$

Where:
- `D` = diesel power dispatched (MW)
- `L` = load shedding applied (MW)
- `β` = ESG weight factor (1.0 normal / 3.0 report day / 2.0 audit)
- `λ` = equipment damage rate coefficient

### LP Constraints

```
D + L = P_def          # power balance (hard equality)
0 ≤ D ≤ 90 MW          # diesel generator capacity
0 ≤ L ≤ 90 MW          # max sheddable load
L_critical = 0         # critical process — NEVER shed
```

### Load Shedding Cost

```
C_shed(L) = 3,000 · L_HVAC  +  5,000 · L_pump  +  15,000 · L_mill
```

---

## 🏗️ System Architecture

### Layer 1 — IoT Data Collection
Real-time multi-source acquisition: electrical parameters (V, I, MW, MVAR, cosφ), per-subsystem load monitoring, renewable generation telemetry, weather API. Electrical sensors at 1-second intervals.

### Layer 2 — Fault Detection
Four-layer guard against corrupted sensor data (critical during storms when up to 20% of sensors may fail):

| Method | Trigger | Response |
|---|---|---|
| Z-Score `\|Z\| > 3` | `Z = (x − μ) / σ` | Flag anomaly |
| Threshold check | Out-of-range reading | Flag as faulty |
| Trend analysis | Stuck value > 30s | Flag as faulty |
| Kalman filter | Confidence < 0.5 | Interpolate value |

Confidence score: `c = 1 − (methods_flagged / total_methods)`

### Layer 3 — Predictive Analysis (LSTM)
15-minute ahead deficit forecasting using a hybrid model:

```
ŷ(t+15) = f_LSTM(X_t) + f_XGB(X_t)
```

- 3-layer LSTM (128 units) + XGBoost ensemble
- Ensemble of 3 models with majority vote
- Pessimistic confidence interval used to avoid under-preparation
- Weekly retraining with drift detection

### Layer 4 — Decision Core (Linear Programming)
Constrained optimization solved every minute. Outputs optimal `(D*, L*)` that minimizes total loss while satisfying all hard constraints.

### Layer 5 — Actuation
Commands dispatched via SCADA IEC 61850 protocol. Pre-checks verify diesel fuel level, load safety, and critical process status before execution.

### Layer 6 — ESG Reporting
- CO₂ tracking: `CO₂ = 0.9 × D` tonnes per MWh
- Immutable decision ledger (SHA-256 hash chain)
- ISO 50001 energy management report export
- GRI 302 energy consumption disclosure export

---

## 📊 Numerical Results — 90 MW Deficit, β = 1.0

| Scenario | Diesel | Op. Cost/hr | CO₂ Cost/hr | Shed Cost/hr | **Total Loss** |
|---|---|---|---|---|---|
| A: Diesel only | 90 MW | $13,500 | $7,290 | $0 | $20,790 |
| B: All load-shed | 0 MW | $0 | $0 | $23,000 | $23,000 |
| **C: Shed HVAC+Pump + 40MW Diesel** ✓ | **40 MW** | **$6,000** | **$3,240** | **$8,000** | **$17,240** |
| D: All shed + 20MW Diesel | 20 MW | $3,000 | $1,620 | $23,000 | $27,620 |

**Option C** (chosen by LP optimizer) saves **$3,550/hr** vs diesel-only and **$5,760/hr** vs full load-shed.

---

## 🚀 Key Innovations

| # | Innovation | Detail |
|---|---|---|
| 1 | **Predictive Control** | 15-min advance decision eliminates warmup delay penalty |
| 2 | **Hybrid ML Model** | LSTM (temporal) + XGBoost (nonlinear) additive ensemble |
| 3 | **LP Optimizer** | Globally optimal, interpretable, auditable every minute |
| 4 | **ESG-Native Objective** | Carbon cost is a first-class term in Z — not a footnote |
| 5 | **Fault-Tolerant Data** | 4-layer sensor guard + Kalman interpolation |
| 6 | **Closed-Loop Feedback** | Post-actuation sensor confirmation triggers re-evaluation |

---

## ✅ Engineering Integrity

| Check | Status | Detail |
|---|---|---|
| MW ≠ MWh | ✓ | Power (MW) is instantaneous; cost = MW × hours. All financials in $/hr |
| Diesel startup delay | ✓ | 5–10 min warmup. LSTM 15-min forecast pre-triggers dispatch |
| Sensor failure handling | ✓ | Z-score + threshold + trend + Kalman filter + confidence score |
| Critical process protection | ✓ | Hardcoded as `L_critical = 0` in LP — penalty > $1M if violated |

---

## 📁 Repository Contents

```
├── index.html        # Solution write-up (single self-contained HTML document)
└── README.md         # This file
```

This repository contains the **concept & design solution document** for the Energy-O-Thon 2026 qualifying round. It is a static write-up presenting the problem analysis, mathematical framework, system design, and numerical results — not a runnable application.

---

## 📋 Compliance Standards Referenced

- **ISO 50001** — Energy management system
- **GRI 302** — Energy consumption disclosure
- **SHA-256** hash chain for immutable audit trail

---

*Energy-O-Thon 2026 · Qualifying Round · Concept & Design Stage*
