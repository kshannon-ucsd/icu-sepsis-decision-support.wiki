# Technical Design Document (TDD)
## ICU Sepsis Risk Monitoring & Decision Support System

> Version: 2.0 (Engine-Based Architecture)  
> Owner: DSC 180 Team  
> Status: Active / Build-Ready  
> Last Updated: 2026-01-28

---

## 1. Purpose

This Technical Design Document specifies the **implementation-ready technical architecture** for the ICU Sepsis Risk Monitoring & Decision Support System, aligned directly with the finalized PRD.

The system provides an **interpretable, near-term (6-hour horizon) sepsis risk signal** to support ICU clinician prioritization and early assessment.

This TDD focuses on:
- **Engine-based architecture** with 3 controllers and 6 processing engines
- Replay-based ICU simulation using MIMIC
- State-based patient monitoring
- Model integration via black-box ML Engine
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

### 3.1 Architecture Pattern

**Engine-based architecture** with three controllers and six engines managing distinct responsibilities:

**Controllers (Orchestration Layer):**
1. **Ingestion Controller** — Coordinates data ingestion and feature engineering
2. **Scoring Controller** — Coordinates ML inference pipeline
3. **Rendering Controller** — API layer for frontend views

**Engines (Processing Layer):**
- **Backend Engines:**
  - **Upsert Engine** — Insert/update patient and event data
  - **DB Engine** — Feature engineering and model preparation
  - **ML Engine** — Sepsis risk prediction inference
- **View Engines:**
  - **Prediction Engine** — Format prediction history data
  - **Patient Engine** — Format current patient state data
  - **MGT Engine** — Format management view data

### 3.2 Architecture Diagram

![Data Product Architecture](DSC%20180%20Data%20Product%20Architecture.jpg)

*Figure 1: Complete system architecture showing controllers, engines, and data flow*

### 3.3 High-Level Data Flow

```
MIMIC Data (Raw Events)
    ↓
┌─────────────────────────────────────┐
│   INGESTION CONTROLLER              │
├─────────────────────────────────────┤
│   → Upsert Engine                   │
│      ↓                               │
│   Patients Table + Event Tables     │
│      ↓                               │
│   → DB Engine                        │
│      ↓                               │
│   Model Ready Table                 │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│   SCORING CONTROLLER                │
├─────────────────────────────────────┤
│   → ML Engine                       │
│      ↓                               │
│   Prediction Result Table           │
└─────────────────────────────────────┘
    ↓
┌─────────────────────────────────────┐
│   RENDERING CONTROLLER              │
├─────────────────────────────────────┤
│   → Prediction Engine → Prediction  │
│   → Patient Engine → Patient View   │
│   → MGT Engine → Management View    │
└─────────────────────────────────────┘
```

### 3.4 Architecture Component Mapping

**Diagram Names → Actual Database Tables:**

The architecture diagram uses simplified table names for clarity. Here's the mapping to actual implementation:

| Diagram Name | Actual Table Name | Purpose |
|--------------|-------------------|---------|
| **Patients Table** | `icu_stay_summary` | Patient demographics and baselines |
| **Event Description Table** | `feature_catalog` | Feature metadata dictionary |
| **Event Tables** | `icu_feature_events` | Raw timestamped clinical events |
| **Model Ready Table** | `icu_hourly_feature_matrix` | ML-ready feature vectors |
| **Prediction Result Table** | `icu_hourly_predictions` | Risk scores and predictions |

### 3.5 Controller & Engine Responsibilities

| Component | Type | Trigger/Call | Input | Output | Purpose |
|-----------|------|--------------|-------|--------|---------|
| **Ingestion Controller** | Controller | Periodic (hourly) | Raw events | Commands | Orchestrate data ingestion pipeline |
| **Upsert Engine** | Engine | From Ingestion | Event data | `icu_stay_summary`<br>`icu_feature_events` | Insert/update patients and events |
| **DB Engine** | Engine | From Ingestion | `icu_feature_events`<br>`feature_catalog` | `icu_hourly_feature_matrix` | Feature engineering & aggregation |
| **Scoring Controller** | Controller | Periodic (hourly) | Trigger | Commands | Orchestrate ML inference pipeline |
| **ML Engine** | Engine | From Scoring | `icu_hourly_feature_matrix` | `icu_hourly_predictions` | Run sepsis risk prediction model |
| **Rendering Controller** | Controller | API request | HTTP requests | JSON | Serve frontend API endpoints |
| **Prediction Engine** | Engine | From Rendering | `icu_hourly_predictions` | View JSON | Format prediction history |
| **Patient Engine** | Engine | From Rendering | Multiple tables | View JSON | Format current patient state |
| **MGT Engine** | Engine | From Rendering | Multiple tables | View JSON | Format management overview |

### 3.6 Deployment Model

**Replay Mode (MVP):**
- All controllers and engines run on single server
- Time-stepped simulation through historical ICU data
- SQLite or PostgreSQL database
- Controllers triggered sequentially per timestep
- Engines called synchronously by controllers

**Production Mode (Future):**
- Ingestion Controller + Upsert/DB Engines: Real-time event processor
- Scoring Controller + ML Engine: Scheduled batch inference (e.g., every 10 min)
- Rendering Controller + View Engines: Always-on API service
- Database: PostgreSQL with replication
- Engines can be distributed as microservices

---

## 4. Data Schema

### 4.1 Entity-Relationship Diagram

```mermaid
erDiagram

  icu_stay_summary {
    int stay_id PK
    int subject_id
    int hadm_id
    datetime intime
    datetime outtime
    int age_at_admit
    string sex
    string ethnicity
    string insurance
    string first_careunit
    string admission_type
    string admission_source
    int elixhauser_score
    string elixhauser_flags
    string chronic_conditions_text
    float baseline_creatinine
    float baseline_lactate
    float baseline_sofa
  }

  feature_catalog {
    int feature_id PK
    string feature_name
    string feature_category
    string unit
    string description
    string value_type
  }

  icu_feature_events {
    int event_id PK
    int stay_id FK
    int feature_id FK
    datetime event_time
    float value_numeric
    string value_text
    string source_table
    string confidence_flag
    datetime windowed_hour
  }

  icu_hourly_feature_matrix {
    int stay_id FK
    datetime state_time
    float hours_since_icu
    float hr_last
    float hr_mean_1h
    float hr_slope_3h
    float map_last
    float map_min_3h
    float rr_last
    float temp_last
    float spo2_last
    float wbc_last
    float lactate_last
    float lactate_max_6h
    float creatinine_last
    float urine_6h
    float fluids_6h
    boolean on_vasopressor
    boolean on_antibiotics
    float data_completeness
    boolean missing_hr_flag
    string phenotype_cluster
    string trajectory_cluster
    float gcs_last
    float bilirubin_last
    string vent_status
  }

  icu_hourly_predictions {
    int score_id PK
    int stay_id FK
    datetime state_time
    string model_name
    float risk_6h
    float risk_12h
    float risk_delta_1h
    string calibration_bin
    string model_version
  }

  icu_stay_summary ||--o{ icu_feature_events : "has_events"
  feature_catalog ||--o{ icu_feature_events : "describes_feature"
  icu_stay_summary ||--o{ icu_hourly_feature_matrix : "has_hourly_state"
  icu_stay_summary ||--o{ icu_hourly_predictions : "has_predictions"
```

### 4.2 Table Descriptions

#### icu_stay_summary
**Purpose:** Patient demographics, admission details, and baseline clinical values.

**Key Fields:**
- `stay_id` — Primary identifier for ICU stay
- `intime/outtime` — ICU admission/discharge timestamps
- `elixhauser_score` — Comorbidity burden index
- `baseline_*` — Baseline clinical values for deviation calculation

**Cardinality:** 1 row per ICU stay

**Used By:** All views (demographics display), Ingestion Controller (baseline calculation)

---

#### feature_catalog
**Purpose:** Metadata registry for all clinical features (data dictionary).

**Key Fields:**
- `feature_name` — Standardized feature name (e.g., "heart_rate")
- `feature_category` — vital / lab / medication / procedure / derived
- `unit` — Measurement unit for display (bpm, mmHg, etc.)

**Cardinality:** ~100-300 rows (feature types)

**Used By:** Rendering Controller (add units to API responses), UI (display metadata)

---

#### icu_feature_events
**Purpose:** Raw timestamped clinical events (normalized event store).

**Key Fields:**
- `event_time` — Exact timestamp of event
- `feature_id` — References feature_catalog
- `value_numeric / value_text` — Event value
- `windowed_hour` — Pre-computed hourly bin for aggregation

**Cardinality:** ~100-500 events per patient-hour

**Used By:** 
- Ingestion Controller (source data for feature engineering)
- Patient View (1-hour activity timeline)

**Data Flow:** MIMIC raw data → ETL → icu_feature_events

---

#### icu_hourly_feature_matrix
**Purpose:** Pre-computed hourly feature vectors ready for ML inference.

**Primary Key:** Composite key on (`stay_id`, `state_time`)

**Key Fields:**
- `state_time` — Hourly timestamp (e.g., 2026-01-27 10:00:00)
- `hr_last, hr_mean_1h, hr_slope_3h` — Vital sign features (current + temporal)
- `lactate_last, lactate_max_6h` — Lab features with lookback windows
- `on_vasopressor, on_antibiotics` — Therapy indicators
- `data_completeness` — Fraction of features present (0.0-1.0)

**Cardinality:** 1 row per patient per hour

**Used By:**
- Ingestion Controller (writes rows)
- ML Controller (reads for inference)
- Prediction View (feature inspection)

**Feature Engineering:** 
- Temporal aggregates (mean, min, max, slope)
- Baseline deviations (computed using icu_stay_summary)
- Missingness indicators

---

#### icu_hourly_predictions
**Purpose:** Model predictions and risk scores.

**Key Fields:**
- `state_time` — Links to icu_hourly_feature_matrix.state_time
- `risk_6h / risk_12h` — Predicted sepsis probability (0.0-1.0)
- `risk_delta_1h` — Change from previous hour
- `model_version` — Model version used for inference

**Cardinality:** 1 row per patient per hour (typically)

**Used By:**
- ML Controller (writes predictions)
- Rendering Controller (serves to all views)
- Management View (current risk display)
- Prediction View (historical risk trajectory)

---

### 4.3 Data Pipeline Flow

```
┌─────────────────────────────────────────────────┐
│ Stage 1: Data Preparation (Offline)            │
├─────────────────────────────────────────────────┤
│ MIMIC → ETL → icu_stay_summary                 │
│                  ├→ feature_catalog              │
│                  └→ icu_feature_events          │
└─────────────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────┐
│ Stage 2: Feature Engineering (Ingestion)       │
├─────────────────────────────────────────────────┤
│ Ingestion Controller:                           │
│  - Read icu_feature_events (hourly window)     │
│  - Aggregate vitals (mean, min, max, slope)    │
│  - Compute baseline deviations                  │
│  - Write → icu_hourly_feature_matrix           │
└─────────────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────┐
│ Stage 3: ML Inference (ML Controller)          │
├─────────────────────────────────────────────────┤
│ ML Controller:                                  │
│  - Read icu_hourly_feature_matrix              │
│  - Load trained model                           │
│  - Run inference (predict sepsis risk)          │
│  - Write → icu_hourly_predictions              │
└─────────────────────────────────────────────────┘
                     ↓
┌─────────────────────────────────────────────────┐
│ Stage 4: Frontend Serving (Rendering)          │
├─────────────────────────────────────────────────┤
│ Rendering Controller:                           │
│  - Query all tables                             │
│  - Join, aggregate, format                      │
│  - Serve JSON via API endpoints                 │
│  - Push to Management/Patient/Prediction Views  │
└─────────────────────────────────────────────────┘
```

### 4.4 Temporal Alignment Strategy

**Key Principle:** All tables use `state_time` aligned to hourly boundaries.

**Example Timeline:**
```
Event Time         Windowed Hour    Feature Matrix    Prediction
──────────────────────────────────────────────────────────────────
09:03 HR=95        09:00:00         hr_last=95        —
09:17 HR=98        09:00:00         hr_mean_1h=96.5   —
09:42 Lactate=2.1  09:00:00         lactate_last=2.1  —
                                    ↓
                                   [Ingestion Controller]
                                    ↓
                   10:00:00         (aggregated)      —
                                    ↓
                                   [ML Controller]
                                    ↓
                   10:00:00         —                 risk_6h=0.68
```

**Processing Logic:**
1. Events timestamped with exact `event_time`
2. `windowed_hour` pre-computed for grouping (e.g., 09:03 → 09:00)
3. Ingestion Controller aggregates events into hourly features
4. ML Controller predicts at top of hour (10:00, 11:00, etc.)

### 4.5 Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Normalized event store** (icu_feature_events) | Flexibility to add new features without schema changes |
| **Pre-computed hourly matrix** | Separate feature engineering from ML inference |
| **JSONB for comorbidities** | Elixhauser flags vary, avoid 30+ boolean columns |
| **Temporal features in matrix** | Slopes and aggregates pre-computed for efficiency |
| **windowed_hour pre-computation** | Faster GROUP BY queries in Ingestion Controller |
| **Separate predictions table** | Enables multi-model comparison and versioning |

### 4.6 Missing Data Strategy

**Explicit Tracking:**
- `data_completeness` score (0.0 to 1.0) in feature matrix
- `missing_hr_flag` and similar boolean flags
- `confidence_flag` in events table (high/medium/low/imputed)

**Display:**
- Management View: Data completeness badge (🟢🟡🔴)
- Patient View: "Last measured X hours ago" indicators
- Prediction View: Overlay missingness patterns on trajectory graph

**Model Handling:**
- Missingness as explicit features (e.g., `time_since_last_hr`)
- Imputation strategy documented in ML Controller
- Predictions flagged when data completeness < threshold

---

## 5. Ingestion Controller Specification

### 5.1 Overview
The Ingestion Controller orchestrates the data ingestion pipeline, coordinating the Upsert Engine and DB Engine to transform raw events into ML-ready hourly features.

**Responsibilities:**
- Coordinate ingestion of new raw events
- Invoke Upsert Engine to insert/update patient and event data
- Invoke DB Engine to aggregate events and engineer features
- Monitor pipeline health and data quality
- Manage processing cadence (hourly updates)

**Architecture:**
```
Raw MIMIC Events
    ↓
Ingestion Controller
    ├→ Upsert Engine → icu_stay_summary + icu_feature_events
    └→ DB Engine → icu_hourly_feature_matrix
```

### 5.2 Feature Engineering Pipeline

**Feature Families:**

| Family | Examples | Computation |
|--------|----------|-------------|
| **Current Value** | hr_last, map_last | Most recent value in window |
| **Temporal Aggregates** | hr_mean_1h, map_min_3h | Mean, min, max over lookback |
| **Trends** | hr_slope_3h | Linear regression slope |
| **Baseline Deviation** | hr_delta_baseline | (current - baseline) / baseline |
| **Cumulative** | urine_6h, fluids_6h | Sum over lookback window |
| **Therapy Indicators** | on_vasopressor | Boolean presence in window |
| **Data Quality** | data_completeness | Fraction of non-null features |

### 5.3 Baseline Strategy
- Patient-specific baselines stored in icu_stay_summary
- Computed from early stable ICU window (first 6-12 hours)
- Fields: baseline_creatinine, baseline_lactate, baseline_sofa
- Used to compute deviation features

### 5.4 Processing Cadence
- **Trigger:** Hourly (on wall-clock hour boundaries)
- **Lookback:** Configurable windows (1h, 3h, 6h, 12h, 24h)
- **Output:** One row per patient per hour in icu_hourly_feature_matrix

### 5.5 Upsert Engine Specification

**Purpose:** Insert and update patient demographics and raw event data.

**Operations:**
1. **Patient Upsert:**
   - Check if `stay_id` exists in `icu_stay_summary`
   - If new: INSERT patient record with demographics
   - If existing: UPDATE fields (e.g., discharge time, outcome labels)
   
2. **Event Insert:**
   - Validate event against `feature_catalog`
   - Insert into `icu_feature_events` with timestamp
   - Pre-compute `windowed_hour` for aggregation efficiency

**Data Quality:**
- Validate required fields before insertion
- Flag suspicious values with `confidence_flag`
- Handle duplicates (same stay_id, feature_id, event_time)

**Output:** Populated `icu_stay_summary` and `icu_feature_events` tables

### 5.6 DB Engine Specification

**Purpose:** Feature engineering - transform raw events into ML-ready hourly features.

**Processing Steps:**

1. **Hourly Aggregation:**
   - Query `icu_feature_events` grouped by `windowed_hour`
   - Extract latest values (hr_last, map_last, etc.)
   - Compute temporal aggregates (mean, min, max)

2. **Temporal Feature Computation:**
   - Calculate slopes over lookback windows (3h, 6h)
   - Compute cumulative sums (urine_6h, fluids_6h)
   - Generate therapy indicators (on_vasopressor, on_antibiotics)

3. **Baseline Deviation:**
   - Load patient baselines from `icu_stay_summary`
   - Compute % deviation: `(current - baseline) / baseline`
   - Create deviation features (hr_delta_baseline, etc.)

4. **Data Quality Metrics:**
   - Calculate `data_completeness` score
   - Set missingness flags (missing_hr_flag, etc.)
   - Track time since last measurement

**Output:** One row per patient per hour in `icu_hourly_feature_matrix`

**Feature Catalog Integration:**
- Uses `feature_catalog` to identify feature types
- Applies correct aggregation based on feature_category (vital vs lab vs medication)

---

## 6. Scoring Controller Specification

### 6.1 Overview
The Scoring Controller orchestrates the ML inference pipeline, coordinating the ML Engine to generate sepsis risk predictions.

**Responsibilities:**
- Identify new feature rows ready for prediction
- Invoke ML Engine for batch inference
- Compute derived metrics (risk deltas, trends)
- Monitor prediction latency and quality
- Manage model versions

**Architecture:**
```
icu_hourly_feature_matrix
    ↓
Scoring Controller
    ├→ ML Engine → icu_hourly_predictions
    └→ Compute risk_delta_1h, trends
```

### 6.2 Workflow
1. Query `icu_hourly_feature_matrix` for unpredicted rows
2. Invoke ML Engine with feature batch
3. Receive predictions from ML Engine
4. Compute `risk_delta_1h` (change from previous hour)
5. Write to `icu_hourly_predictions` with metadata

### 6.3 Processing Cadence
- **Trigger:** Periodic (every 10-60 minutes)
- **Input:** Unpredicted rows from `icu_hourly_feature_matrix`
- **Output:** New rows in `icu_hourly_predictions`

### 6.4 ML Engine Specification

**Purpose:** Execute sepsis risk prediction model inference.

**Model Integration Pattern:**
- **Black-box adapter:** Model is treated as replaceable component
- Supports multiple model types (logistic regression, XGBoost, neural networks)
- Model versioning for A/B testing and rollback

**Interface:**
```python
class MLEngine:
    def predict_sepsis_risk(self, features: pd.DataFrame) -> pd.DataFrame:
        """
        Input: features from icu_hourly_feature_matrix
               columns: hr_last, map_last, lactate_last, etc.
        
        Output: DataFrame with predictions
                columns: risk_6h, risk_12h, model_version
        """
        pass
    
    def load_model(self, model_version: str) -> None:
        """Load specific model version from registry"""
        pass
```

**Inference Process:**
1. Load trained model from registry (pickle, ONNX, etc.)
2. Validate input features (check for required columns)
3. Handle missing data per model strategy
4. Run batch inference (vectorized for efficiency)
5. Return predictions with confidence scores

**Model Versioning:**
- Multiple model versions stored in model registry
- Predictions tagged with `model_version`
- Enables A/B testing and performance comparison
- Rollback capability if new model underperforms

**Performance:**
- Batch inference for efficiency (process all patients simultaneously)
- Target latency: < 1 second for 100 patients
- GPU support optional for complex models

---

## 7. Rendering Controller Specification

### 7.1 Overview
The Rendering Controller orchestrates the frontend API, coordinating three view engines to serve data for the Management, Patient, and Prediction views.

**Responsibilities:**
- Expose REST API endpoints for frontend
- Route requests to appropriate view engine
- Coordinate data aggregation across tables
- Generate interpretability explanations
- Manage caching and real-time updates

**Architecture:**
```
Frontend Views
    ↓
Rendering Controller (API Layer)
    ├→ MGT Engine → Management View Data
    ├→ Patient Engine → Patient View Data
    └→ Prediction Engine → Prediction View Data
            ↓
    All Database Tables
```

### 7.2 View Engine Specifications

#### 7.2.1 MGT Engine (Management View)

**Purpose:** Format unit-level patient overview with priority ranking.

**Data Sources:**
- `icu_stay_summary` (demographics)
- `icu_hourly_predictions` (latest risk scores)
- `icu_hourly_feature_matrix` (data completeness)

**Processing:**
1. Query latest predictions for all active patients
2. Compute priority scores: `risk_6h + 1.5 × max(0, risk_delta_1h)`
3. Rank patients by priority (descending)
4. Assign color codes (red/yellow/green) based on thresholds
5. Calculate trend indicators (↑↓→)
6. Format unit summary statistics

**Output:** JSON for Management View (see Section 10.1)

#### 7.2.2 Patient Engine (Current State View)

**Purpose:** Format current patient state with 1-hour activity timeline.

**Data Sources:**
- `icu_stay_summary` (demographics, baselines)
- `icu_feature_events` (recent events, filtered to last 1 hour)
- `icu_hourly_predictions` (current risk score)
- `feature_catalog` (units, descriptions for display)

**Processing:**
1. Query patient demographics and baselines
2. Get latest vitals with baseline comparisons
3. Query all events in past hour, sorted chronologically
4. Format timeline with human-readable descriptions
5. Generate current risk explanation
6. Add units from `feature_catalog`

**Output:** JSON for Patient View (see Section 10.2)

#### 7.2.3 Prediction Engine (Historical Predictions)

**Purpose:** Format complete prediction history and risk trajectory.

**Data Sources:**
- `icu_hourly_predictions` (all predictions for patient)
- `icu_stay_summary` (admission time for x-axis)
- `icu_feature_events` (clinical events for overlay)

**Processing:**
1. Query all predictions for patient's ICU stay
2. Calculate hours since admission for x-axis
3. Identify significant clinical events (antibiotics, procedures)
4. Format trajectory data for graph rendering
5. Create prediction table with sortable columns
6. Flag data quality issues

**Output:** JSON for Prediction View (see Section 10.3)

### 7.3 Interpretability Engine

**Shared across all view engines:**

**Explanation Generation:**
- Trend-based explanations (e.g., "HR increasing by 15% over 3 hours")
- Baseline-relative explanations (e.g., "MAP 12% below patient baseline")
- Human-readable clinical language
- Deterministic (template-based, no model internals exposed)

**Confounder Detection:**
- Rule-based confounder identification
- Examples: Beta blockers masking tachycardia, chronic lab abnormalities
- Sourced from `icu_stay_summary.elixhauser_flags` and medication data

**Clinical Language Templates:**
```python
def generate_explanation(features, baseline):
    if features['hr_last'] > baseline['hr'] * 1.15:
        return f"Heart rate elevated {percent_change}% above baseline"
    # ... more templates
```

### 7.4 Caching Strategy
- **Real-time (no cache):** Current risk scores, recent events (Patient Engine)
- **Short cache (5 min):** Management view data (MGT Engine)
- **Medium cache (1 hour):** Historical predictions (Prediction Engine)
- **Long cache (24 hours):** Demographics, feature catalog

### 7.5 API Response Format
All engines return standardized JSON with:
- `timestamp`: When data was generated
- `data`: View-specific payload
- `metadata`: Data quality, staleness indicators
- `errors`: Any warnings or issues

---

## 8. Unit-Level Ranking & Priority

### 8.1 Priority Score Algorithm

**Objective:** Surface patients who are both high-risk AND rapidly worsening.

**Formula:**
```
Priority Score = risk_6h + k × max(0, risk_delta_1h)

where:
  risk_6h = current risk score from icu_hourly_predictions
  risk_delta_1h = change from previous hour
  k = 1.5 (tunable parameter)
```

**Sorting:** All patients sorted by Priority Score descending

### 8.2 Trend Indicators

**Display rules (threshold X = 5 percentage points):**
- ↑ if risk_delta_1h ≥ +0.05
- ↓ if risk_delta_1h ≤ -0.05
- → otherwise

### 8.3 Color Thresholds
- Red: risk_6h ≥ 0.70 or risk_delta_1h ≥ +0.25
- Yellow: risk_6h 0.30-0.70
- Green: risk_6h < 0.30

---

## 9. Transparency & Trust Signals

### 9.1 System Transparency
Exposed to frontend:
- Prediction horizon (6 hours)
- Model firing rate (unit-level)
- Precision at operating point
- Data completeness indicators
- Refresh cadence
- Model version in use

### 9.2 Trust Building
- No hidden logic or silent thresholds
- All decisions explainable
- Data quality explicitly shown
- Model uncertainty communicated when appropriate

---

## 10. API Contracts (Rendering Controller Endpoints)

### 10.1 Management View Endpoints

**GET `/api/v1/management/patients`**

Returns list of all active ICU patients with current risk status.

**Response:**
```json
{
  "patients": [
    {
      "stay_id": 30001,
      "bed": "ICU-12",
      "age": 67,
      "sex": "M",
      "hours_in_icu": 48.3,
      "current_risk": {
        "risk_6h": 0.68,
        "risk_delta_1h": 0.12,
        "trend": "increasing",
        "category": "high"
      },
      "priority_score": 86.0,
      "data_completeness": 0.95,
      "last_update": "2026-01-27T10:00:00Z"
    }
  ],
  "summary": {
    "total_patients": 15,
    "high_risk_count": 3,
    "moderate_risk_count": 7,
    "low_risk_count": 5
  },
  "timestamp": "2026-01-27T10:30:00Z"
}
```

**Data Sources:**
- icu_stay_summary (demographics)
- icu_hourly_predictions (latest risk score)
- icu_hourly_feature_matrix (data completeness)

---

### 10.2 Patient View Endpoints

**GET `/api/v1/patient/{stay_id}/current`**

Returns current patient state and 1-hour activity timeline.

**Response:**
```json
{
  "patient": {
    "stay_id": 30001,
    "demographics": {
      "age": 67,
      "sex": "M",
      "admission_time": "2026-01-25T14:30:00Z",
      "hours_in_icu": 48.3
    },
    "comorbidities": ["diabetes", "hypertension"]
  },
  "current_vitals": {
    "heart_rate": {
      "value": 110,
      "time": "2026-01-27T10:25:00Z",
      "baseline": 93,
      "unit": "bpm"
    },
    "map": {
      "value": 78,
      "time": "2026-01-27T10:25:00Z",
      "baseline": 85,
      "unit": "mmHg"
    }
  },
  "one_hour_timeline": [
    {
      "time": "2026-01-27T10:25:00Z",
      "feature": "heart_rate",
      "value": 110,
      "unit": "bpm"
    },
    {
      "time": "2026-01-27T10:15:00Z",
      "feature": "lactate",
      "value": 2.8,
      "unit": "mmol/L"
    }
  ],
  "current_risk": {
    "risk_6h": 0.75,
    "explanation": "Elevated risk due to rising heart rate (+18% from baseline), declining MAP, and elevated lactate."
  },
  "timestamp": "2026-01-27T10:30:00Z"
}
```

**Data Sources:**
- icu_stay_summary (demographics, baselines)
- icu_feature_events (timeline, filtered to last hour)
- icu_hourly_predictions (current risk)
- feature_catalog (units, descriptions)

---

### 10.3 Prediction View Endpoints

**GET `/api/v1/patient/{stay_id}/predictions`**

Returns complete prediction history for a patient.

**Query Parameters:**
- `start_time` (optional): Filter predictions after this time
- `end_time` (optional): Filter predictions before this time
- `limit` (optional): Max number of results

**Response:**
```json
{
  "stay_id": 30001,
  "patient": {
    "admission_time": "2026-01-25T14:30:00Z",
    "total_icu_hours": 48.3
  },
  "predictions": [
    {
      "state_time": "2026-01-27T10:00:00Z",
      "risk_6h": 0.75,
      "risk_12h": 0.68,
      "risk_delta_1h": 0.08,
      "model_version": "v2.1",
      "data_completeness": 0.95
    },
    {
      "state_time": "2026-01-27T09:00:00Z",
      "risk_6h": 0.67,
      "risk_12h": 0.62,
      "risk_delta_1h": 0.05,
      "model_version": "v2.1",
      "data_completeness": 0.93
    }
  ],
  "clinical_events": [
    {
      "time": "2026-01-26T14:00:00Z",
      "type": "medication",
      "description": "Antibiotics started"
    }
  ],
  "timestamp": "2026-01-27T10:30:00Z"
}
```

**Data Sources:**
- icu_hourly_predictions (all predictions for stay)
- icu_stay_summary (admission time for x-axis)
- icu_feature_events (clinical events for overlay)

---

### 10.4 Additional Endpoints

**GET `/api/v1/patient/{stay_id}/features/{state_time}`**

Returns detailed feature values at specific time point (for debugging/inspection).

**GET `/api/v1/system/status`**

Returns system health, controller status, and processing delays.

**Response:**
```json
{
  "controllers": {
    "ingestion": {
      "status": "healthy",
      "last_run": "2026-01-27T10:00:00Z",
      "processing_lag_minutes": 2,
      "engines": {
        "upsert": "healthy",
        "db": "healthy"
      }
    },
    "scoring": {
      "status": "healthy",
      "last_run": "2026-01-27T10:05:00Z",
      "model_version": "v2.1",
      "engines": {
        "ml": "healthy"
      }
    },
    "rendering": {
      "status": "healthy",
      "response_time_ms": 45,
      "engines": {
        "mgt": "healthy",
        "patient": "healthy",
        "prediction": "healthy"
      }
    }
  },
  "database": {
    "status": "healthy",
    "total_stays": 150,
    "active_stays": 15,
    "tables": {
      "icu_stay_summary": 150,
      "icu_feature_events": 2500000,
      "icu_hourly_feature_matrix": 10800,
      "icu_hourly_predictions": 10800
    }
  }
}
```

---

## 11. Demo / Replay Mode

### 11.1 ICU Shift Simulation

**Replay Architecture:**
- Time-stepped simulation through icu_feature_events
- Controllers process data sequentially at each timestep
- Clearly labeled simulated time vs wall-clock time

**Replay Workflow:**
1. Load N ICU stays from icu_stay_summary
2. Initialize simulation clock (T=0 = earliest admission time)
3. **Step forward (e.g., 1 hour):**
   - Ingestion Controller processes events up to T
   - ML Controller generates predictions at T
   - Rendering Controller serves current state
4. Repeat until all stays complete

**Demo Configuration:**
- Curated 2-3 ICU stays with different trajectories
- One develops sepsis, one remains stable, one borderline
- Demonstrates all three views with realistic data

### 11.2 Non-Goals
- No clinician interaction affecting model
- No treatment simulation
- No real-time EHR integration

---

## 12. Auditability & Reproducibility

### 12.1 Logging & Provenance
- All predictions logged in icu_hourly_predictions with timestamps
- Model version tracked for every inference
- Feature engineering pipeline versioned
- All data transformations deterministic

### 12.2 Reproducibility Requirements
- Deterministic replay from raw MIMIC data
- Docker container with pinned dependencies
- Reproducible from fresh clone
- Seed control for any stochastic components

### 12.3 Audit Trail
- Full lineage: raw event → feature → prediction → API response
- Immutable prediction records
- Query history available for review

---

## 13. Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| **Alert fatigue** | High-specificity thresholds, priority ranking |
| **Missing data** | Explicit indicators, data completeness scores |
| **Confounders** | Rule-based confounder detection, baseline tracking |
| **Overfitting** | Patient-level splits, temporal validation |
| **Misinterpretation** | Strong interpretability, transparency signals |
| **Controller failures** | Health checks, graceful degradation |
| **Data pipeline lag** | Processing delay monitoring, alerts |
| **Model drift** | Version tracking, performance monitoring |

---

## 14. Build Readiness Checklist

- [x] Architecture locked (engine-based with 3 controllers, 6 engines)
- [x] Core schemas defined (5 tables with ER diagram)
- [x] Table naming mapped (diagram names ↔ actual table names)
- [x] Data contracts specified (API endpoints)
- [x] Model treated as replaceable (black-box ML Engine)
- [x] Replay-first development (time-stepped simulation)
- [x] PRD-aligned features (three views, three controllers)
- [x] Controller & engine specifications complete
- [x] Missing data strategy defined
- [x] Architecture diagram embedded in TDD

---

## 15. Next Steps

### Phase 1: Data Pipeline (Weeks 1-2)
**Backend: Ingestion Controller + Upsert Engine + DB Engine**

1. **ETL Setup:**
   - Extract MIMIC data → icu_stay_summary, feature_catalog, icu_feature_events
   - Validate table schemas match TDD specifications
   - Populate feature_catalog with metadata

2. **Upsert Engine Implementation:**
   - Build patient upsert logic (insert/update icu_stay_summary)
   - Build event insert logic (icu_feature_events)
   - Add data validation and quality checks

3. **DB Engine Implementation:**
   - Implement hourly aggregation queries
   - Build temporal feature computation (slopes, trends, aggregates)
   - Add baseline deviation calculations
   - Write to icu_hourly_feature_matrix

4. **Ingestion Controller:**
   - Orchestrate Upsert and DB engines
   - Implement hourly scheduling
   - Add error handling and logging

5. **Validation:**
   - Test on 2-3 sample patients
   - Verify feature matrix correctness
   - Check temporal alignment

### Phase 2: ML Integration (Weeks 3-4)
**Backend: Scoring Controller + ML Engine**

6. **ML Engine Implementation:**
   - Build black-box model adapter interface
   - Implement model loading from registry
   - Add batch inference capability
   - Test with stub model (random predictions)

7. **Model Training:**
   - Train baseline sepsis prediction model (logistic regression or XGBoost)
   - Validate on held-out patients
   - Save model to registry with version tag

8. **Scoring Controller:**
   - Orchestrate ML Engine
   - Implement prediction scheduling
   - Compute risk_delta_1h
   - Write to icu_hourly_predictions

9. **Validation:**
   - Verify predictions generated for all patients
   - Check model version tracking
   - Test prediction latency

### Phase 3: API & Frontend (Weeks 5-6)
**Frontend: Rendering Controller + 3 View Engines**

10. **View Engine Implementation:**
    - **MGT Engine:** Priority ranking, unit-level overview
    - **Patient Engine:** 1-hour timeline, current vitals
    - **Prediction Engine:** Historical trajectory, graph data

11. **Rendering Controller:**
    - Implement REST API endpoints (Section 10)
    - Route requests to appropriate engines
    - Add caching strategy
    - Implement interpretability engine

12. **Frontend Development:**
    - Build Management View UI (priority-ranked cards)
    - Build Patient View UI (vitals + timeline)
    - Build Prediction View UI (trajectory graph + table)

13. **Integration:**
    - Connect frontend to Rendering Controller API
    - Add navigation between views
    - Implement auto-refresh

### Phase 4: Integration & Demo (Week 7)
**End-to-End Testing & Demo Preparation**

14. **Replay Mode Setup:**
    - Implement time-stepped simulation
    - Curate 2-3 demo ICU stays (varied trajectories)
    - Test full pipeline: Ingestion → Scoring → Rendering → Frontend

15. **Performance Optimization:**
    - Profile database queries
    - Optimize engine processing times
    - Add caching where appropriate
    - Target: < 2 sec API response times

16. **Documentation & Demo:**
    - Create demo script
    - Document setup instructions
    - Prepare presentation materials
    - Test reproducibility from fresh clone

---

*End of TDD.*
