# Technical Design Document (TDD)
## ICU Sepsis Risk Monitoring & Decision Support System

> Version: 1.1 (PRD-Aligned)  
> Owner: DSC 180 Team  
> Status: Active / Build-Ready  
> Last Updated: 2026-01-20

---

## 1. Purpose

This Technical Design Document specifies the **implementation-ready technical architecture** for the ICU Sepsis Risk Monitoring & Decision Support System, aligned directly with the finalized PRD.

The system provides an **interpretable, near-term (6-hour horizon) sepsis risk signal** to support ICU clinician prioritization and early assessment.

This TDD focuses on:
- Replay-based ICU simulation using MIMIC
- State-based patient monitoring
- Model integration via a black-box adapter
- Interpretability and confounder surfacing
- Ranking, smoothing, and alert lifecycle logic
- Auditability, reproducibility, and demo readiness

---

## 2. Scope and Constraints

### In Scope
- Adult ICU patients only
- Continuous monitoring during ICU stay
- Hourly (or fixed-step) updates
- Near-term sepsis risk inference (6 hours)
- Interpretability via trend-based explanations
- Unit-level ranking + patient-level inspection

### Explicit Non-Goals
- No treatment recommendations
- No autonomous clinical decisions
- No ED or general ward support
- No real-time EHR integration (prototype uses replay)

### Boundary Conditions
- Patients not septic at ICU admission
- First ICU admission per patient only
- Predictions stop after sepsis onset
- No future data leakage at any stage

---

## 3. System Architecture (Build Target)

### Architecture Pattern
**Modular monolith** with clearly defined internal modules and contracts.

### High-Level Data Flow

```
MIMIC Data
   ↓
Replay Engine
   ↓
Unified Events Store
   ↓
Patient State Store
   ↓
Model Adapter (Black Box)
   ↓
Post-Processing (Smoothing + Ranking)
   ↓
API Layer
   ↓
Frontend (Unit Board + Patient View)
```

---

## 4. Core Backend Modules

### 4.1 Replay Engine
**Purpose:** Make retrospective ICU data behave like a live ICU.

Responsibilities:
- Select N ICU stays
- Maintain per-patient time cursor
- Advance time in fixed steps (default: 1 hour)
- Emit events up to current simulated time

Key invariants:
- Deterministic stepping
- No access to future events
- Clear separation between observed vs simulated time

---

### 4.2 Unified Event Ingestion

**Table:** `events_unified`

- Normalizes vitals, labs, meds, and procedures
- Stores raw timestamped events
- Acts as single source of truth for replay

Fields (conceptual):
- stay_id
- event_time
- event_type (vital, lab, med, procedure)
- name
- value
- units
- source

---

### 4.3 Patient State Store

**Table:** `patient_state_hourly`

Stores the **latest known state at each timestep**.

Includes:
- Latest vitals/labs
- Time since last measurement
- Measurement frequency per variable
- Missingness indicators
- Patient baseline values

This table is the primary input to the model adapter.

---

## 5. Feature Construction

### Feature Families
- Current value (at time t)
- Trend features (slopes, deltas)
- Volatility (range, std)
- Threshold crossings
- Measurement intensity
- Baseline deviations
- Context (age, comorbidities, meds)

### Baseline Strategy
- Computed per patient
- Derived from early stable ICU window or rolling robust baseline
- Stored and versioned separately from features

---

## 6. Model Integration

### Model Adapter (Black-Box Interface)

**Table:** `model_scores`

The model is treated as a black box.

Inputs:
- PatientState at time t

Outputs:
- risk_raw (P(sepsis within 6h))
- model_version
- inference_time

No model internals are exposed downstream.

---

## 7. Alert Lifecycle & Ranking

### Alert Objects

**Table:** `alerts`
- alert_id
- stay_id
- start_time
- end_time
- current_status (active/resolved)

**Table:** `alert_history`
- alert_id
- timestamp
- risk_raw
- risk_smoothed

### Alert Logic
- Threshold-based activation
- Debounce logic to prevent flicker
- Episode-based grouping
- Alerts resolve when risk drops below threshold for N steps

### Unit-Level Ranking
Ranking score may combine:
- Smoothed risk
- Risk acceleration
- Newly high-risk flag
- Data completeness

Exact weights configurable and documented.

---

## 8. Interpretability Pipeline

### Explanation Objects

**Table:** `alert_explanations`
- alert_id
- signal_name
- explanation_text
- magnitude
- direction

Explanations are:
- Trend-based
- Baseline-relative
- Human-readable
- Deterministic (template-based)

### Confounder Engine

**Table:** `alert_confounders`
- alert_id
- confounder_type
- description

Rules include:
- Beta blockers
- Chronic tachycardia
- Chemotherapy / immunosuppression
- Known chronic lab abnormalities

---

## 9. Transparency & Trust Signals

Exposed to frontend:
- Prediction horizon (6 hours)
- Model firing rate (unit-level)
- Precision at operating point
- Data completeness indicators
- Refresh cadence

No hidden logic or silent thresholds.

---

## 10. API Contracts (Core)

### `/unit-board`
Returns ranked list of patients with:
- risk_smoothed
- trend label
- newly_high flag
- data_quality badge

### `/patient/{stay_id}`
Returns:
- risk trajectory
- deterioration timeline
- explanations
- confounders
- therapy context

### `/alerts/{alert_id}`
Returns:
- alert history
- explanation breakdown
- transparency metadata

---

## 11. Demo / Replay Mode

### ICU Shift Simulation
- Step-based or continuous play
- Clearly labeled simulated time
- Curated 2–3 ICU stays

### Non-Goals
- No clinician interaction affecting model
- No treatment simulation

---

## 12. Auditability & Reproducibility

- All inferences logged with timestamps
- Feature pipeline versioned
- Deterministic replay from raw data
- Reproducible from fresh clone using Docker

---

## 13. Risks & Mitigations

| Risk | Mitigation |
|----|----|
| Alert fatigue | High-specificity thresholds |
| Missing data | Explicit indicators + UI cues |
| Confounders | Rule-based confounder engine |
| Overfitting | Patient-level splits |
| Misinterpretation | Strong interpretability + transparency |

---

## 14. Build Readiness Checklist

- [x] Architecture locked
- [x] Core schemas defined
- [x] Data contracts specified
- [x] Model treated as replaceable
- [x] Replay-first development
- [x] PRD-aligned features only

---

*End of TDD.*
