# Product Requirements Document (PRD)
## ICU Sepsis Risk Monitoring & Decision Support System

> Version: 2.0 (Three-View Architecture Update)  
> Owner: DSC 180 Team  
> Status: Active PRD  
> Last Updated: 2026-01-27

---

## 1. Problem Statement

Sepsis detection in the ICU is **not limited by a lack of predictive models**, but by a lack of **clinically usable decision support**.

Although many machine learning models can estimate the probability of sepsis onset, these outputs are frequently misaligned with real-world ICU workflows. ICU clinicians do not reason primarily in terms of probabilities or binary classifications. Instead, they rely on:

- Physiological trends over time  
- Patient-specific baselines  
- Known confounding conditions and therapies  
- Relative urgency across multiple patients  

As a result:

- A raw probability does not explain *why* a patient is deteriorating  
- It does not separate pathological change from expected variation  
- It does not help clinicians prioritize attention across patients  
- It fails to integrate into existing cognitive workflows  

Consequently, many sepsis prediction models—even those with strong retrospective performance—fail to achieve clinical adoption.

---

## 2. Domain

### Scope & Assumptions (Explicit Boundaries)

- Adult ICU patients only  
- Patients are **not septic at ICU admission**  
- First ICU admission per patient only  
- Continuous monitoring during ICU stay  
- Predictions stop after documented sepsis onset  
- Designed for ICU data density (hourly vitals, frequent labs)  

These constraints reduce ambiguity, improve label consistency, and align the product with realistic ICU deployment scenarios.

---

## 3. Core Stakeholders

### 3.1 Patients & Families (Data Sources & Context Providers)

**Role in System:**
- Primary data subjects and source of physiological measurements
- Providers of historical medical information at ICU admission
- Contributors of contextual information (via family members)
- Source of subjective experience data (pain, discomfort, mental state)

**Interaction Points:**
- **ICU Admission:** Historical medical data entry, baseline behaviors, family context
- **Throughout Stay:** Symptom reporting, comfort levels, subjective experiences
- **Family Input:** Medical history clarification, baseline functional status, behavioral norms

**Data Contributions:**
- Historical hospitalizations and chronic conditions
- Home medications and known allergies
- Recent symptom progression (family-reported)
- Baseline behaviors ("normally has low BP" vs. acute change)
- Patient-reported symptoms and comfort levels

### 3.2 ICU Nurses (Primary Data Collectors & First-Line Monitors)

**Core Responsibilities:**
- Continuous bedside monitoring and patient assessment
- Real-time data entry and clinical documentation
- Recording contextual notes from family and patient interactions
- First-level triage and attention prioritization
- Responding to deterioration signals and escalating concerns
- Shift-to-shift handoff and continuity of care

**Workflow Patterns:**
- **Shift Start:** Review Management View, identify attention priorities
- **Patient Intake:** Collect historical data, family context, establish initial baseline
- **Ongoing Monitoring:** Use Patient View for bedside documentation
- **Patient Discharge:** Final assessment, outcome recording, data closure
- **Clinical Documentation:** Real-time notes and observations

**Information Needs (Management & Patient Views):**
- Simplified, action-oriented displays
- "Who needs attention now" prioritization (Management View)
- Quick-access data entry and note templates (Patient View)
- Recent changes and 1-hour activity timeline (Patient View)
- Visual risk indicators (color-coded)

**Key User Goals:**
- Quickly identify which patients need immediate attention
- Document observations efficiently without workflow disruption
- Capture family/patient context that impacts clinical interpretation
- Maintain situation awareness across multiple patients
- Communicate effectively with physicians about changes

### 3.3 ICU Physicians (Clinical Decision Makers & Treatment Planners)

**Core Responsibilities:**
- Clinical assessment and diagnosis formulation
- Treatment planning and therapeutic ordering
- High-risk patient evaluation and intervention decisions
- Documentation of clinical reasoning and decision-making
- Discharge authorization and outcome determination

**Workflow Patterns:**
- **Rounds Start:** Review Management View (priority-ranked patients)
- **Patient Assessment:** Use Prediction View for historical trend analysis
- **Clinical Decisions:** Order interventions, adjust treatments, request consults
- **Documentation:** Comprehensive notes with data-linked reasoning
- **Discharge Planning:** Outcome labeling via Prediction View

**Information Needs (Management & Prediction Views):**
- Priority-ranked patient overview (Management View)
- Complete risk trajectory and historical predictions (Prediction View)
- Comprehensive vital and lab trends over entire ICU stay
- Baseline comparisons and deviation analysis
- Temporal patterns and risk evolution
- Clinical event correlation with risk changes

**Key User Goals:**
- Prioritize which patients to assess first during rounds
- Understand *why* a patient is deteriorating (not just *that* they are)
- Access complete clinical context for informed decision-making
- Document clinical reasoning linked to objective data
- Identify patients who need interventions vs. those who need watchful waiting

### Shared Design Principle

The system is explicitly designed to **support clinical cognition**, not replace clinical judgment. The three-view architecture provides different perspectives on the same underlying patient data, supporting distinct clinical workflows while maintaining data consistency.

---

## 4. Product Goal

Provide an **interpretable early warning signal** for sepsis risk within the **next 6 hours**, supporting prioritization and early clinical assessment in the ICU.

The system aims to:
- Identify ICU patients at elevated near-term risk  
- Rank patients at the unit level by relative urgency  
- Explain *why* risk is elevated using observable clinical signals  
- Surface contextual factors that affect interpretation  

---

## 5. Definition of Interpretability

Interpretability is defined as presenting risk alongside **human-readable, clinically grounded explanations**, including:

- Changes relative to patient-specific baselines  
- Temporal clustering of abnormal signals  
- Known confounders (e.g., beta blockers, chronic conditions)  

Model internals (e.g., coefficients, attention weights) are **not exposed**. Outputs are framed in clinical language consistent with ICU reasoning.

---

## 6. Three-View Information Architecture

The system presents information through three distinct views, each optimized for specific clinical tasks and information needs.

### 6.1 Management View (Landing Page)

**Purpose:** Unit-level oversight and patient prioritization across all ICU patients.

**Target Users:** Nurses, physicians, charge nurses, unit managers

**Design Philosophy:**
- Enable rapid triage across multiple patients
- Surface highest-priority patients first
- Minimize cognitive load with visual indicators
- Support shift start and ongoing monitoring workflows

**Key Features:**
- **Patient Grid/List:** All ICU patients displayed simultaneously
- **Priority Ranking:** Sorted by urgency (risk score + acceleration)
- **Color-Coded Status:** Red (critical), Yellow (elevated), Green (routine)
- **Trend Indicators:** Arrows showing risk trajectory (↑↓→)
- **At-a-Glance Metrics:** Current risk %, delta from 1 hour ago, time in ICU
- **Data Completeness Badges:** Visual indicator of measurement currency
- **Unit Summary:** Total patients, high-risk count, alert count

**Information Display Per Patient Card:**
```
┌─────────────────────────────────────┐
│ 🔴 Martinez, A  │  Bed 12  │  67M  │
│ Risk: 68% ↑ +12% (1h)               │
│ Priority: 86  │  ICU: 48h  │  ✓ 95%│
└─────────────────────────────────────┘
```

**Interactions:**
- Click patient card → Navigate to Patient View
- Click prediction icon → Navigate to Prediction View
- Sort/filter by risk level, trend, ICU duration
- Auto-refresh every 5 minutes

**Use Cases:**
- Shift start: Quick scan of all patients to identify priorities
- Ongoing monitoring: Continuous unit-level awareness
- Handoff preparation: Overview of unit status for incoming staff
- Management oversight: Track unit-level metrics and capacity

---

### 6.2 Patient View (Current State & Recent Activity)

**Purpose:** Real-time patient monitoring focused on the most recent 1-hour window.

**Target Users:** Bedside nurses, attending physicians

**Design Philosophy:**
- Focus on "what's happening right now"
- Support bedside documentation
- Enable quick assessment and intervention
- Minimize information overload

**Key Features:**
- **Current Vital Signs Panel:** Latest measurements with timestamps
  - Heart rate, blood pressure, respiratory rate, SpO2, temperature
  - Baseline comparison (e.g., "HR: 110 bpm, +18% from baseline 93")
- **1-Hour Activity Timeline:** Chronological event list
  - Vital measurements
  - Lab results
  - Medication administrations
  - Procedures
  - Nursing notes
- **Current Risk Assessment:** Latest risk score with brief explanation
- **Patient Demographics Header:** Age, sex, admission diagnosis, time in ICU
- **Active Medications:** Current infusions and recent administrations
- **Quick Documentation Tools:** Forms for notes and observations

**Information Organization:**
```
┌─────────────────────────────────────────────┐
│ Martinez, A │ 67M │ Post-op │ ICU: 48h     │
├─────────────────────────────────────────────┤
│ Current Vitals          │ 1-Hour Timeline  │
│ HR: 110 (+18% baseline) │ 10:25 HR=110     │
│ MAP: 78 (-9% baseline)  │ 10:15 Lactate=2.8│
│ Temp: 38.1°C            │ 09:45 Vanco 1g   │
│                         │                   │
│ Risk: 75% (high)        │ [Add Note]       │
│ ↑ +8% past hour         │ [Quick Assess]   │
└─────────────────────────────────────────────┘
```

**Interactions:**
- ← Back to Management View
- → View Prediction History (navigate to Prediction View)
- Add nursing note (text or voice-to-text)
- Record clinical observation
- Auto-refresh every 2-5 minutes

**Use Cases:**
- Bedside assessment: Current patient state review
- Real-time documentation: Record vitals and observations
- Pre-intervention baseline: Capture state before treatment
- Rapid evaluation: "What changed in the last hour?"

---

### 6.3 Prediction View (Historical Predictions & Trends)

**Purpose:** Historical analysis of risk predictions and long-term trend visualization over entire ICU stay.

**Target Users:** Physicians, clinical researchers, quality improvement teams

**Design Philosophy:**
- Enable pattern recognition across time
- Support clinical reasoning about deterioration
- Facilitate retrospective analysis
- Provide complete prediction history

**Key Features:**
- **Risk Trajectory Graph:** Time-series plot of all historical predictions
  - X-axis: Hours since ICU admission (0 to discharge)
  - Y-axis: Risk score (0-100%)
  - Threshold lines (70% high-risk, 30% moderate)
  - Trend line with acceleration indicators
- **Prediction History Table:** Tabular view of all predictions
  - Timestamp, risk_6h, risk_12h, delta_1h, model version
  - Sortable and filterable
- **Clinical Event Overlay:** Key events superimposed on graph
  - Medication starts/stops (antibiotics, vasopressors)
  - Lab result annotations
  - Procedures (intubation, lines)
  - Sepsis diagnosis marker (if occurred)
- **Vital Trends (Multi-Day):** Long-term vital sign evolution
  - HR, MAP, temperature over entire ICU stay
  - Baseline reference lines
- **Model Transparency Panel:**
  - Model version used for each prediction
  - Data completeness at each timepoint
  - Calibration information

**Information Organization:**
```
┌──────────────────────────────────────────────────┐
│ Martinez, A │ Prediction History │ ICU Stay 0-72h│
├──────────────────────────────────────────────────┤
│            Risk Trajectory                       │
│  100% ┤                                          │
│   70% ┼─────────────────⚠️━━━━━━━━━━━━━━━━━━━━ │
│   30% ┼────────────────────────────────────────  │
│    0% └──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──      │
│          0  6  12 18 24 30 36 42 48 54 60 66    │
│          ▼ Antibiotics    ▲ Sepsis diagnosed     │
├──────────────────────────────────────────────────┤
│ Time    | Risk 6h | Delta 1h | Data % | Model  │
│ 48h     | 0.75    | +0.08    | 95%    | v2.1   │
│ 47h     | 0.67    | +0.05    | 93%    | v2.1   │
└──────────────────────────────────────────────────┘
```

**Interactions:**
- Click on graph → Show detailed prediction at that timepoint
- Zoom in/out → Adjust time window (1h to full stay)
- Toggle event overlays → Show/hide medication/procedure markers
- Export → Download prediction history as CSV
- Compare → Side-by-side with another patient (research use)

**Use Cases:**
- Clinical review: "How did risk evolve over the ICU stay?"
- Outcome analysis: "Did the model predict sepsis accurately?"
- Discharge documentation: Review complete risk trajectory
- Research: Export data for retrospective studies
- Quality improvement: Identify deterioration patterns

---

### 6.4 View Navigation & Data Consistency

**Navigation Flow:**
```
Management View (landing page)
    │
    ├→ Click patient card → Patient View
    │   └→ Click "View History" → Prediction View
    │
    └→ Click prediction icon → Prediction View
        └→ Click "Current State" → Patient View
```

**Breadcrumb Navigation:**
- Management View: (home, no breadcrumb)
- Patient View: Management > Patient [Name]
- Prediction View: Management > Patient [Name] > Prediction History

**Data Consistency Guarantees:**
- All views query same backend database tables
- Risk scores synchronized across views
- Patient demographics consistent everywhere
- Clear timestamps on all displayed data
- Real-time updates for Management and Patient Views
- Prediction View shows historical snapshots

**View Accessibility:**
- All clinical users have access to all three views
- No role-based restrictions (nurses and physicians see same data)
- Management View is default landing page
- User can bookmark specific views for quick access

---

## 7. Workflow-Specific Features

### 7.1 Patient Admission & Intake Workflow

**Trigger:** New patient admitted to ICU (not septic at admission per scope)

**Required Actions:**

**Step 1: Basic Demographics**
- Patient name, medical record number
- Age, sex, admission source (ED, OR, ward transfer)
- ICU admission timestamp
- Attending physician assignment

**Step 2: Historical Data Collection**
- **Previous Hospitalizations:** Import from EHR if available, manual entry otherwise
- **Chronic Conditions:** Checkboxes for common comorbidities + free text
- **Home Medications:** Drug name, dose, frequency
- **Known Allergies:** Medications, environmental
- **Baseline Functional Status:** ADL independence, cognitive baseline

**Step 3: Family-Provided Context** (Critical for interpretation)
- Recent symptom timeline from family perspective
- Baseline behavioral norms: "Mom is always confused" vs. "This is new"
- Patient baseline vital tendencies: "BP always runs low"
- Recent medical events: "Just finished chemotherapy last week"
- Advance directives and code status
- Family contact information for updates

**Step 4: Initial Clinical Assessment**
- Admission vitals (automatically imported if available)
- Initial physical exam findings
- Reason for ICU admission (free text)
- Initial impression and concerns

**UI Component:** Guided Intake Form
- Progressive disclosure (sections expand as completed)
- Required fields marked with asterisks
- Auto-save every 30 seconds
- Voice-to-text option for narrative sections
- "Import from previous admission" button if patient has ICU history
- Estimated completion time: 5-7 minutes

**System Actions:**
- Creates patient record in `icu_stay_summary` table
- Initializes baseline calculation window
- Begins event ingestion to `icu_feature_events`
- Ingestion Controller starts hourly feature computation
- ML Controller generates first risk score at T+1 hour
- Patient appears in Management View

### 7.2 Management View Workflows

#### 7.2.1 Shift Start Workflow

**Trigger:** Clinician logs into system at beginning of shift

**Landing View:** Management View (default)

**Display Configuration:**
- All ICU patients displayed (nurses see assigned patients, physicians see all)
- Sorted by Priority Score (highest to lowest)
- Color-coded status indicators (🔴🟡🟢)

**Key Information Per Patient Card:**
- Name, bed, age, sex
- Current risk: `68% ↑ +12% (1h)`
- Priority score: 86
- Time in ICU, data completeness badge

**Actions:**
- Scan for high-priority patients (red cards at top)
- Click patient card → Navigate to Patient View for detailed assessment
- Click prediction icon → Navigate to Prediction View for history

**Typical Workflow:**
1. Nurse/physician logs in (5-10 sec)
2. Scans Management View for critical patients (1-2 min)
3. Clicks highest-priority patient card
4. Navigates to Patient View for bedside assessment

#### 7.2.2 Ongoing Monitoring Workflow

**Continuous Features:**
- Auto-refresh Management View every 5 minutes
- Visual alerts for risk changes (cards flash/highlight)
- Priority score updates automatically

**Use Cases:**
- Keep Management View open on unit workstation
- Glance at screen to check unit status
- Identify newly deteriorating patients
- Support cross-patient triage decisions

**Notifications:**
- Risk score jumps >15% in 1 hour
- New critical-risk patient (red threshold crossed)
- Data completeness drops below 70%

#### 7.2.3 Handoff Workflow

**Use Case:** Shift change handoff between clinicians

**Workflow:**
1. Outgoing clinician opens Management View
2. Reviews each patient card with incoming clinician
3. Filters to show only high/moderate risk patients
4. Clicks through to Patient View for detailed handoff on critical patients
5. Incoming clinician marks each patient as "Reviewed"

**Benefits:**
- Structured, priority-based handoff
- Visual risk indicators support communication
- Complete unit overview at a glance

---

### 7.3 Patient View Workflows

#### 7.3.1 Bedside Assessment Workflow

**Trigger:** Clinician navigates from Management View to patient bedside

**Workflow:**
1. Open Patient View (from Management View)
2. Review current vitals panel
   - Compare to baselines
   - Note deviations
3. Scroll through 1-hour activity timeline
   - Recent vitals, labs, medications
   - Note any concerning changes
4. Review current risk assessment and explanation
5. Add nursing note or clinical observation
6. Return to Management View

**Time Required:** 2-5 minutes per patient

#### 7.3.2 Real-Time Documentation Workflow

**Use Case:** Bedside nurse documenting observations

**Workflow:**
1. Open Patient View on bedside tablet
2. Review 1-hour timeline for context
3. Add observation using quick forms:
   - Pain scale
   - Mental status
   - Comfort level
   - Patient-reported symptoms
4. Use voice-to-text for free-form notes
5. System saves to icu_feature_events automatically
6. Return to Management View

**Quick Documentation Templates:**
- "Patient resting comfortably"
- "Increased respiratory distress, MD notified"
- "Family at bedside, patient oriented"
- Custom note (voice or text)

#### 7.3.3 Pre-Intervention Baseline Workflow

**Use Case:** Document patient state before starting treatment

**Workflow:**
1. Physician decides to start antibiotics
2. Opens Patient View
3. Reviews current vitals and 1-hour timeline
4. Notes current risk score
5. Records clinical note: "Pre-antibiotic baseline, suspicion for sepsis"
6. Initiates treatment orders
7. Can later compare to post-treatment state in Prediction View

**Benefits:**
- Clear baseline before intervention
- Supports treatment response evaluation
- Documented reasoning linked to data

---

### 7.4 Prediction View Workflows

#### 7.4.1 Clinical Review Workflow

**Trigger:** Physician wants to understand patient trajectory over ICU stay

**Workflow:**
1. Navigate to Prediction View from Patient View
2. Review risk trajectory graph
   - Identify periods of elevated risk
   - Note trend acceleration/deceleration
3. Correlate risk spikes with clinical event overlay
   - Medications (antibiotics, vasopressors)
   - Lab results
   - Procedures
4. Examine prediction history table
   - Data completeness at each timepoint
   - Model versions used
5. Document clinical impression
6. Return to Management View

**Use Cases:**
- Morning rounds: Review overnight trajectory
- Pre-discharge: Complete stay review
- Consultation: Provide history to specialist

#### 7.4.2 Discharge Documentation Workflow

**Trigger:** Patient ready for ICU discharge

**Workflow:**
1. Open Prediction View
2. Review complete risk trajectory
3. Identify if/when sepsis occurred
4. Complete discharge form (accessed from Prediction View):
   - Sepsis diagnosis (Y/N)
   - If yes: Onset time
   - Infection source
   - Treatment response
5. System generates model feedback metrics
6. Archives patient data

**System Actions:**
- Marks patient as discharged in icu_stay_summary
- Stops Ingestion and ML Controllers for this patient
- Preserves all historical data for analysis
- Generates performance metrics (TP/TN/FP/FN)

#### 7.4.3 Retrospective Analysis Workflow

**Use Case:** Quality improvement, research, case review

**Workflow:**
1. Access Prediction View for historical patient
2. Analyze risk trajectory vs. actual outcome
3. Identify model strengths/weaknesses:
   - Did model predict sepsis accurately?
   - How many hours of lead time?
   - Were there false alarms?
4. Export prediction data as CSV
5. Use for:
   - Case conferences
   - Model retraining
   - Quality metrics

**Features:**
- Export full prediction history
- Side-by-side patient comparison
- Model performance analysis

---

### 7.5 Patient Discharge & Outcome Labeling

**Trigger:** Physician authorizes ICU discharge

**Critical Importance:** This step provides ground truth labels for model validation and retraining.

**Required Data Collection:**

**1. Final Clinical Assessment (Nurse)**
- Discharge timestamp
- Final vital signs
- Final risk score (last score before discharge)
- Clinical status at discharge (improved/stable/transferred/deceased)

**2. Outcome Labeling (Physician - MANDATORY)**
- **Sepsis Diagnosis:**
  - [ ] Not septic during ICU stay
  - [ ] Possible sepsis (clinical suspicion, not confirmed)
  - [ ] Confirmed sepsis (Sepsis-3 criteria met)
  - [ ] Septic shock

- **If Septic - Time of Onset:**
  - Date and time of sepsis criteria fulfillment
  - Method of determination (clinical diagnosis, retrospective chart review)
  - Confidence level (definite / probable / possible)

- **Infection Source (if identified):**
  - Pneumonia / UTI / Abdominal / Bloodstream / Skin/Soft tissue / Other / Unknown

**3. Treatment Data (System-Captured + Physician Validation)**
- Antibiotics administered (names, start times, duration)
- Fluid resuscitation volume and timeline
- Vasopressor use (yes/no, duration)
- Other interventions (intubation, dialysis, etc.)

**4. Outcome Metrics**
- ICU length of stay (days)
- Discharge disposition (home, ward, death, transfer)
- 28-day mortality (tracked via EHR follow-up)

**5. Model Feedback (System-Generated)**
- Was patient ever flagged high-risk? (Yes/No)
- If yes, how many hours before sepsis onset?
- False positive assessment: Was alert appropriate in retrospect?
- False negative assessment: Was sepsis missed by system?

**UI Component:** Discharge Summary Form
- Pre-populated with known data
- Required fields cannot be skipped
- Physician e-signature required
- Estimated completion time: 3-5 minutes

**System Actions:**
- Mark patient record as "discharged" in icu_stay_summary
- Stop Ingestion and ML Controllers for this patient
- Archive monitoring data
- Generate performance metrics:
  - True Positive / True Negative / False Positive / False Negative
  - Time-to-detection (hours before actual sepsis onset)
- Queue for weekly model retraining pipeline

**Critical for Model Improvement:**
This workflow ensures:
- Ground truth labels for model validation
- Feedback loop for continuous improvement
- Performance tracking (precision, recall, lead time)
- False positive/negative analysis

---

## 8. User Stories (Multi-Role)

### 8.1 Nurse User Story: Shift Start & Bedside Assessment

**Scenario:** Sarah (RN) arrives for day shift at 0700. She's assigned 3 ICU patients.

**Workflow:**
1. **Login → Management View**
   - Sees 3 patient cards sorted by priority score (highest to lowest)
   - Patient Martinez: 🔴 68% ↑ +12% (1h) — Priority: 86
   - Patient Chen: 🟡 45% → +0% (1h) — Priority: 45
   - Patient Johnson: 🟢 12% ↓ -3% (1h) — Priority: 12

2. **Priority Assessment:**
   - Identifies Martinez as highest priority (red card, top of list)
   - Clicks Martinez card → Navigates to Patient View

3. **Patient View (Martinez):**
   - Reviews current vitals:
     - HR: 110 bpm (+18% from baseline 93)
     - MAP: 78 mmHg (-9% from baseline 85)
     - Temp: 38.1°C
   - Scrolls through 1-hour timeline:
     - 06:45: Temp increased from 37.2 to 38.1
     - 06:30: WBC resulted at 18K (was 14K yesterday)
     - 06:00: 1L fluid bolus given
   - Current risk: 68% (elevated, increasing)
   - Adds note: "Shift start assessment. Patient alert, reports feeling 'off'. Family notes behavioral change."

4. **Returns to Management View:**
   - Checks Chen and Johnson (both stable)
   - Prioritizes Martinez for frequent monitoring

5. **New Admission at 0830:**
   - Patient Williams transferred from ED post-operatively
   - Sarah completes admission intake form:
     - Demographics, comorbidities (diabetes)
     - Baseline from family: "BP usually runs 100/60"
   - Williams appears in Management View
   - System begins risk tracking at 0930 (T+1 hour)

6. **Throughout Shift:**
   - Uses Patient View for bedside documentation
   - Records vitals, observations, patient comfort
   - Martinez's risk jumps to 75% → Sarah notified
   - Navigates to Patient View, adds note: "MD initiating sepsis workup"

### 8.2 Physician User Story: Morning Rounds with Risk Analysis

**Scenario:** Dr. Patel begins ICU rounds at 0800, 12 patients on service.

**Workflow:**
1. **Login → Management View**
   - Sees all 12 patients sorted by priority
   - 2 high-risk (red cards at top)
   - 6 moderate-risk (yellow)
   - 4 low-risk (green at bottom)

2. **Critical Patient: Martinez (Priority: 86)**
   - Clicks Martinez card → Opens Prediction View
   - **Risk Trajectory Graph:** Shows sharp rise starting at 0400
     - Risk: 45% at midnight → 68% at 0800
     - Acceleration visible on graph
     - Antibiotics marker overlaid at 0630 (started by night team)
   - **Prediction Table:** Scrolls to recent predictions
     - 0800: Risk 68%, delta +12%
     - 0700: Risk 56%, delta +11%
     - Data completeness: 95%
   - **Clinical Event Overlay:**
     - 0600: Temp spike to 38.1°C
     - 0600: WBC 18K (up from 14K)
     - 0715: Lactate 2.8 (was 1.2 yesterday)

3. **Switches to Patient View (Martinez):**
   - Reviews current vitals with baseline comparison:
     - HR: 110 (+18% from baseline 93)
     - MAP: 78 (-9% from baseline 85)
   - Reads 1-hour timeline for recent context
   - Current risk explanation: "Elevated risk due to rising HR, declining MAP, elevated lactate"

4. **Clinical Decision:**
   - Documents reasoning in Patient View: "Concerning for early sepsis. Lactate trending up, clinical picture consistent. Continuing sepsis workup."
   - Orders: Repeat lactate in 2 hours, continue antibiotics, fluid resuscitation
   - Returns to Management View

5. **Moderate-Risk Patient: Chen (Priority: 45)**
   - Clicks Chen → Opens Prediction View
   - Risk trajectory shows stable 40-45% for past 24 hours
   - Post-op day 2, low-grade fever
   - No acceleration in risk
   - **Clinical Judgment:** "Fever likely surgical, not septic. Continue monitoring."
   - Returns to Management View

6. **Follow-Up (1400):**
   - Returns to Martinez in Management View (now priority: 72, decreased)
   - Clicks → Prediction View
   - Risk trajectory shows downward trend:
     - 1400: Risk 62% (down from 75% at 1100)
   - Clinical events show response to treatment
   - Documents: "Good response to early intervention. Continue current management."

### 8.3 Discharge & Outcome Recording Story

**Scenario:** Patient Johnson improving, ready for ICU discharge (Day 3).

**Workflow:**
1. **Physician Opens Prediction View (Johnson):**
   - Reviews complete risk trajectory over 72-hour stay
   - Risk remained 10-15% throughout (consistently low)
   - No periods of elevated risk
   - Clinical events show improvement trend

2. **Initiates Discharge:**
   - Clicks "Initiate Discharge" button in Prediction View
   - Discharge form appears

3. **Outcome Labeling (Mandatory):**
   - Sepsis diagnosis: ✓ Not septic during ICU stay
   - Infection source: N/A
   - ICU LOS: 3 days
   - Discharge disposition: Transfer to medical ward
   - Clinical summary: "Resolved respiratory distress, antibiotics completed for pneumonia."

4. **System Actions:**
   - Marks Johnson as discharged in icu_stay_summary
   - Stops controllers for this patient
   - Generates model feedback:
     - **True Negative:** Never flagged high-risk, did not develop sepsis
     - Validates model's low-risk assessment

5. **Contrast: Martinez Outcome (Day 5):**
   - Physician opens Prediction View for Martinez
   - Risk trajectory shows spike on Day 2 (0400-1200)
   - System flagged high-risk at 0400
   - Clinical sepsis diagnosis at 1000
   - **Discharge Form:**
     - Sepsis diagnosis: ✓ Confirmed sepsis (Sepsis-3 criteria)
     - Onset time: Day 2, 10:00 AM
     - Source: Pneumonia
     - Treatment: Antibiotics, fluids (good response)
     - Outcome: Improved, transferred to ward
   - **Model Feedback:**
     - **True Positive:** Flagged high-risk 6 hours before diagnosis
     - Lead time: 6 hours (within 6-hour prediction horizon)
     - Validates model effectiveness

---

## 9. Product Description

The product is a **continuous surveillance and triage support system** for ICU clinicians, providing three distinct views optimized for specific clinical workflows.

### 9.1 Patient Data Lifecycle

**Phase 1: ICU Admission (T=0)**
- Patient enters ICU (not septic at admission per scope)
- Nurse collects historical data via guided intake form
- Family provides contextual information and baseline behaviors
- System creates record in `icu_stay_summary` table
- Raw events begin flowing to `icu_feature_events`
- First risk score generated at T+1 hour

**Phase 2: Active ICU Monitoring (T=0 to discharge)**
- **Event Collection:**
  - Vitals: Every 5-15 minutes from bedside monitors → `icu_feature_events`
  - Labs: Periodic (q6h-q24h depending on test) → `icu_feature_events`
  - Medications: Event-based (administration times) → `icu_feature_events`
  - Nursing notes: Ad-hoc documentation via Patient View

- **Ingestion Controller:** (Runs hourly)
  - Aggregates events into hourly windows
  - Computes temporal features (trends, slopes, aggregates)
  - Calculates baseline deviations
  - Writes to `icu_hourly_feature_matrix`

- **ML Controller:** (Runs hourly)
  - Reads from `icu_hourly_feature_matrix`
  - Runs sepsis risk prediction model
  - Writes predictions to `icu_hourly_predictions`
  - Computes risk deltas for trend analysis

- **Rendering Controller:** (Always-on API)
  - Serves Management View (unit-level priorities)
  - Serves Patient View (1-hour activity timeline)
  - Serves Prediction View (historical risk trajectory)

**Phase 3: ICU Discharge (T=end)**
- Physician completes outcome labeling via Prediction View
- Ground truth sepsis label recorded in `icu_stay_summary`
- Ingestion and ML Controllers stop for this patient
- Data archived for model retraining
- Model feedback metrics calculated (TP/TN/FP/FN, lead time)

### 9.2 System Processing Flow

**Hourly Pipeline:**
1. **Ingestion Controller:**
   - Queries `icu_feature_events` for new events
   - Aggregates by hourly windows
   - Computes features with lookback (1h, 3h, 6h windows)
   - Calculates baseline deviations using `icu_stay_summary.baseline_*`
   - Writes row to `icu_hourly_feature_matrix`

2. **ML Controller:**
   - Reads new rows from `icu_hourly_feature_matrix`
   - Loads trained model
   - Predicts 6-hour sepsis risk
   - Computes risk_delta_1h
   - Writes to `icu_hourly_predictions`

3. **Rendering Controller:**
   - Management View: Queries latest predictions, computes priority scores, ranks patients
   - Patient View: Queries recent events (last hour) and current vitals
   - Prediction View: Queries full prediction history for patient

The system continuously emphasizes:
- **WHO** to worry about (Management View: priority-ranked patients)
- **WHAT** is happening now (Patient View: 1-hour timeline)
- **HOW** risk evolved (Prediction View: complete trajectory)
- **WHY** risk is elevated (Rendering Controller generates explanations)

---

## 10. User Interface (UI) - Three-View Design

### Design Principles
- Interpretability over raw complexity  
- Trends over isolated values  
- Prioritization over alerts  
- Minimal cognitive load  
- Transparency over black-box outputs
- View-appropriate information density

---

### 10.1 Management View UI Specification

**Purpose:** Unit-level patient oversight and priority-based triage

**Layout:**
- Grid or list of patient cards
- Sorted by Priority Score (Risk + Trend Composite)
- All ICU patients displayed (or filtered to user assignment)

**Per-Patient Card:**
```
┌────────────────────────────────────┐
│ 🔴 Martinez, A │ Bed 12 │ 67M    │
│ Risk: 68% ↑ +12% (1h)              │
│ Priority: 86 │ ICU: 48h │ ✓ 95%  │
└────────────────────────────────────┘
```

**Card Fields:**
- Name, bed number, age, sex
- Color-coded border (🔴🟡🟢)
- Risk score percentage
- Trend arrow (↑↓→) with delta from 1 hour ago
- Priority score (for sorting transparency)
- Hours in ICU
- Data completeness badge (percentage)

**Interactions:**
- Click card → Navigate to Patient View
- Click risk score → Navigate to Prediction View
- Auto-refresh every 5 minutes
- Filter/sort controls

**Priority Ranking Algorithm:**
```
Priority Score = risk_6h + (1.5 × max(0, risk_delta_1h))
```

**Color Thresholds:**
- Red: risk ≥ 70% or delta ≥ +25%
- Yellow: risk 30-70%
- Green: risk < 30%

**Unit Summary Panel:**
- Total patients in ICU
- High-risk count (red)
- Moderate-risk count (yellow)
- Low-risk count (green)

---

### 10.2 Patient View UI Specification

**Purpose:** Real-time patient monitoring focused on most recent 1 hour

**Layout:**
```
┌──────────────────────────────────────────────┐
│ ← Management │ Martinez, A │ 67M │ ICU: 48h │
├──────────────────────────────────────────────┤
│ Current Vitals    │ 1-Hour Activity Timeline│
│ HR: 110 (+18%)    │ 10:25 - HR 110 bpm      │
│ MAP: 78 (-9%)     │ 10:15 - Lactate 2.8     │
│ Temp: 38.1°C      │ 10:00 - Temp 38.1°C     │
│ RR: 22, SpO2: 96% │ 09:45 - Vancomycin 1g   │
│                   │ 09:30 - BP 120/65       │
│ Risk: 75% (high)  │ 09:15 - HR 108 bpm      │
│ ↑ +8% past hour   │                         │
│                   │ [Add Note] [Quick Assess│
│ → View History    │                         │
└──────────────────────────────────────────────┘
```

**Components:**

**a. Patient Header**
- Navigation: ← Back to Management View
- Patient: Name, age, sex, hours in ICU

**b. Current Vitals Panel (Left)**
- Latest measurements with timestamps
- Baseline comparison (e.g., HR: 110 (+18% from baseline 93))
- Color-coded deviations
- Current risk score with trend

**c. 1-Hour Activity Timeline (Right)**
- Chronological list of all events in past hour
- Event types: Vitals, labs, medications, procedures, notes
- Time, description, value, units
- Auto-refresh every 2 minutes

**d. Quick Documentation Area (Bottom)**
- Add nursing note (text or voice-to-text)
- Quick assessment forms:
  - Pain scale
  - Mental status
  - Comfort level
  - Patient symptoms
- Template buttons for common observations

**Interactions:**
- → View History → Navigates to Prediction View
- ← Back → Returns to Management View
- Auto-refresh timeline every 2 minutes
- Voice-to-text for documentation

---

### 10.3 Prediction View UI Specification

**Purpose:** Historical risk trajectory and complete prediction history

**Layout:**
```
┌──────────────────────────────────────────────────┐
│ ← Management │ Martinez, A │ Prediction History │
├──────────────────────────────────────────────────┤
│            Risk Trajectory (0-72 hours)          │
│  100% ┤                                          │
│   70% ┼─────────────────⚠━━━━━━━━━━━━━━━━━━━━━ │
│   30% ┼────────────────────────────────────────  │
│    0% └─┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──       │
│         0  6 12 18 24 30 36 42 48 54 60 66      │
│         ▼ Antibiotics   ▲ Sepsis diagnosed       │
├──────────────────────────────────────────────────┤
│ Time  │ Risk 6h │ Delta 1h │ Data % │ Model   │
│ 48h   │ 0.75    │ +0.08    │ 95%    │ v2.1    │
│ 47h   │ 0.67    │ +0.05    │ 93%    │ v2.1    │
│ 46h   │ 0.62    │ +0.03    │ 92%    │ v2.1    │
│ ...   │         │          │        │         │
│                                                  │
│ [Zoom 1h][Zoom 6h][Zoom 24h][Full] [Export CSV]│
└──────────────────────────────────────────────────┘
```

**Components:**

**a. Patient Header**
- Navigation: ← Back to Management View
- Patient: Name, prediction history title
- ICU stay duration

**b. Risk Trajectory Graph (Top)**
- X-axis: Hours since ICU admission
- Y-axis: Risk score (0-1.0 or 0-100%)
- Line graph: Risk over time
- Threshold lines: 70% (high-risk), 30% (moderate)
- Clinical event markers overlaid:
  - ▼ Medication starts (antibiotics, vasopressors)
  - ⚕ Procedures (intubation, lines)
  - ⚠ Sepsis diagnosis (if occurred)
  - 🧪 Significant lab results

**c. Prediction History Table (Bottom)**
- Columns:
  - Time (hours since admission)
  - Risk 6h (predicted 6-hour risk)
  - Risk 12h (optional, if available)
  - Delta 1h (change from previous hour)
  - Data % (completeness)
  - Model (version)
- Sortable, filterable
- Click row → Highlight corresponding point on graph

**d. Controls**
- Zoom buttons: Adjust time window (1h, 6h, 24h, Full stay)
- Toggle event overlays: Show/hide specific event types
- Export CSV: Download prediction history
- Compare: Side-by-side with another patient (optional)

**e. Discharge Form Access**
- "Initiate Discharge" button (if authorized)
- Opens outcome labeling form
- Pre-populated with patient data
- Required for discharge

**Interactions:**
- Click graph point → Show detailed prediction at that time
- Hover event marker → Show event details
- Zoom controls → Adjust visible time range
- Export → Download data
- ← Back → Return to Management View
- "Current State" button → Navigate to Patient View

---

### 10.4 Navigation & Cross-View Consistency

**Breadcrumb Navigation:**
- Management View: (Home)
- Patient View: Management > Martinez, A
- Prediction View: Management > Martinez, A > History

**Common Elements Across Views:**
- Patient identifier (name, age, sex) always visible
- Time indicators (current time, ICU duration)
- Risk score displayed in all views (different formats)
- Consistent color coding (red/yellow/green)

**Data Refresh:**
- Management View: Auto-refresh every 5 minutes
- Patient View: Auto-refresh timeline every 2 minutes
- Prediction View: Manual refresh (historical data)

**Access Control:**
- All views accessible to all clinical users
- No role-based view restrictions
- Management View is default landing page
