# Product Requirements Document (PRD)
## ICU Sepsis Risk Monitoring & Decision Support System

> Version: 1.1 (Snapshot-First Update)  
> Owner: DSC 180 Team  
> Status: Active PRD  
> Last Updated: 2026-01-21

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
- **Shift Start:** Review unit board, identify attention priorities, read handoff notes
- **Patient Intake:** Collect historical data, family context, establish initial baseline
- **Ongoing Monitoring:** Track vitals, record observations, document changes
- **Patient Discharge:** Final assessment, outcome recording, data closure
- **Clinical Documentation:** Quick notes, snapshot recording at key moments

**Information Needs (1st Level View):**
- Simplified, action-oriented displays
- "Who needs attention now" prioritization
- Quick-access data entry and note templates
- Recent changes and trend arrows
- AI-summarized previous shift notes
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
- **Rounds Start:** Review attention clusters (high-risk to low-risk)
- **Patient Assessment:** Deep dive into trends, labs, risk factors
- **Clinical Decisions:** Order interventions, adjust treatments, request consults
- **Documentation:** Comprehensive notes, clinical snapshots, reasoning capture
- **Discharge Planning:** Outcome labeling, final assessment, data for model feedback

**Information Needs (2nd Level View):**
- Detailed, analysis-oriented displays
- Comprehensive vital and lab trends (24-48 hours)
- Full clinical timeline with event correlations
- Baseline comparisons and deviation analysis
- AI-generated nursing note summaries
- Population grounding (comparable case outcomes)
- Detailed risk explanations and confounder analysis

**Key User Goals:**
- Prioritize which patients to assess first during rounds
- Understand *why* a patient is deteriorating (not just *that* they are)
- Access complete clinical context for informed decision-making
- Document clinical reasoning linked to objective data
- Identify patients who need interventions vs. those who need watchful waiting

### Shared Design Principle

The system is explicitly designed to **support clinical cognition**, not replace clinical judgment. It serves different needs for different roles while maintaining a unified understanding of patient state.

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

## 6. Multi-Level Information Architecture

The system presents information at two distinct levels, optimized for different user roles and workflow needs.

### 6.1 First-Level View (Nurse-Focused)

**Purpose:** Enable rapid assessment and action prioritization during active patient care.

**Design Philosophy:**
- Minimize cognitive load
- Emphasize actionable information
- Support quick documentation
- Facilitate rapid cross-patient triage

**Key Features:**
- **Simplified Patient Cards:** Essential vitals with simple trend indicators (↑↓→)
- **Visual Risk Indicators:** Color-coded status (Red/Yellow/Green)
- **Attention Flags:** "Needs attention now" prominent markers
- **Recent Changes:** Highlighted deltas from previous assessment
- **Quick-Access Actions:** One-click note entry, snapshot recording
- **Time-Since Indicators:** Hours since last assessment, last vital, last lab
- **AI-Summarized Notes:** 2-3 sentence summary of previous shift handoff

**Information Density:** Low to medium
- Current values with directional arrows
- Single most concerning change highlighted
- Active alerts only (no historical alert list)
- Most recent nursing note summary

**Interaction Model:**
- Touch/click optimized for bedside tablets
- Voice-to-text note entry
- Swipe gestures for quick navigation
- Minimal scrolling required

### 6.2 Second-Level View (Physician-Focused)

**Purpose:** Support detailed clinical analysis, pattern recognition, and diagnostic reasoning.

**Design Philosophy:**
- Provide comprehensive context
- Support clinical reasoning
- Enable pattern recognition across time
- Facilitate evidence-based decisions

**Key Features:**
- **Comprehensive Vital Trends:** 24-48 hour multi-variable time series
- **Complete Lab History:** All results with reference ranges and interpretations
- **Detailed Risk Trajectories:** Risk score evolution with acceleration indicators
- **Full Clinical Timeline:** All events (vitals, labs, meds, procedures) in context
- **AI-Generated Summaries:** Synthesized nursing notes across shifts
- **Comparable Cases:** Population outcomes for similar presentations
- **Treatment Response Patterns:** Historical response to antibiotics/interventions
- **Baseline Comparisons:** Patient-specific deviation analysis
- **Confounder Deep-Dive:** Medications, conditions affecting interpretation

**Information Density:** High
- Multi-variable correlations and relationships
- Statistical summaries (trends, volatility, thresholds)
- Detailed temporal event clustering
- Full medication and procedure timeline
- Complete confounder analysis with clinical relevance scoring

**Interaction Model:**
- Desktop optimized for rounds and documentation
- Drill-down exploration (click to expand)
- Time-range adjustment (zoom in/out)
- Multi-patient comparison tools
- Export to note template functions

### 6.3 View Transition & Consistency

**Seamless Navigation:**
- Clicking on any patient card in 1st level opens 2nd level detail
- Breadcrumb navigation to return to unit board
- Consistent patient identifiers across both levels
- Synchronized data (same backend state)

**Role-Based Defaults:**
- Nurses land on 1st level unit board by default
- Physicians can toggle between views
- User preference remembered across sessions

**Data Consistency:**
- Both views draw from same patient state
- Updates propagate to both views in real-time
- Snapshot recording available in both views
- Risk scores identical across levels (presentation differs)

---

## 7. Workflow-Specific Features

### 7.1 Patient Intake Workflow (Nurse)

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
- Creates patient record in `patient_state_hourly` table
- Initializes baseline calculation window
- Begins risk score tracking (first score at T+1 hour)
- Notifies physician of new admission

### 7.2 Shift Start Workflow (Nurse)

**Trigger:** Nurse logs into system at beginning of shift

**Landing View:** Unit Board (1st Level)

**Display Configuration:**
- All patients assigned to this nurse (typically 2-4 ICU patients)
- Sorted by Priority Score (highest to lowest)
- Badge indicators: "New this shift" "Deteriorating" "Stable >12h"

**Key Information Per Patient:**
- Name, bed number, admission date
- Current risk level with trend: `68% ↑ +12% (1h)`
- Priority score: 86 (for sorting transparency)
- Color indicator (🔴🟡🟢)

**Handoff Note Summary:**
- AI-generated 2-3 sentence summary per patient
- Key events from previous shift
- Pending actions or concerns
- Click to expand full handoff note

**Actions Available:**
- ✓ Mark patient as "Shift-start reviewed"
- 📋 Add initial shift assessment
- 🔔 Flag for physician review
- 📸 Record shift-start snapshot

**Workflow:** Nurse reviews each patient (5-10 min total), marks as reviewed, adds initial assessment, then begins bedside rounds.

### 7.3 Ongoing Monitoring Workflow (Nurse)

**Continuous Background Features:**
- Auto-refresh patient cards every 5 minutes
- Push notifications for:
  - Risk score jumps (>15% increase in 1 hour)
  - Vital threshold crossings (MAP <65, HR >120, etc.)
  - Critical lab results
  - Physician orders entered

**Recording Patient Subjective Experience:**

**UI Component:** Quick Assessment Panel
- **Pain Scale:** 0-10 slider with face icons
- **Mental Status:** Alert / Confused / Lethargic / Unresponsive (dropdown)
- **Comfort Level:** Comfortable / Mild distress / Moderate distress / Severe distress
- **Patient-Reported Symptoms:** Checkboxes (SOB, nausea, dizziness, chest pain, etc.) + free text
- **Family Concerns:** Free text field for family observations
- Timestamp auto-applied, saves to `patient_subjective_data` table

**Quick Note Templates:**
- "Patient resting comfortably, no acute concerns"
- "Patient reporting increased SOB, MD notified"
- "Family at bedside, patient calm and oriented"
- "Restless, attempted to pull lines, reoriented"
- Custom note (free text with voice-to-text)

**Frequency:** Every 1-2 hours or as needed for changes

### 7.4 Clinical Snapshot System (Nurse & Physician)

**Concept:** "Git commit" for clinical state — immutable point-in-time record

**Purpose:**
- Document baseline before interventions
- Capture deterioration episodes
- Support shift handoffs with concrete reference points
- Provide high-quality training data for model improvement

**What Gets Captured in Snapshot:**
```
Snapshot ID: [UUID]
Timestamp: [ISO8601]
Captured by: [User ID + Role]

Clinical State:
  - All current vitals (HR, BP, RR, SpO2, Temp)
  - Latest lab values (within 24h)
  - Active medications and infusions
  - Ventilator settings (if applicable)
  - Current risk score + explanation
  - Alert status
  - Priority score (R(t) + k×Δ+)
  - Trend: Δ1h, arrow direction

User Context:
  - Free-text note: "Why I'm recording this"
  - Clinical impression (optional)

System Metadata:
  - Data completeness score
  - Time since last vital measurement
  - Model version used for risk score

Full-State Capture (Level 1 + Level 2):
  - Level 1 bundle (for rapid review):
    • All card display fields (name, bed, age, risk, Δ%, arrow, color)
    • Current vitals panel
    • Priority score at time of capture
  
  - Level 2 bundle (for detailed analysis):
    • Risk trajectory summary (24h history)
    • Baseline comparisons for all vitals
    • Signal contribution rankings (top 5 signals)
    • Confounders/context panel state
    • Population grounding data
    • System transparency metrics
    • All interpretability engine outputs
```

**Triggering Mechanisms:**

**1. Manual (User-Initiated):**
- Prominent "📸 Record Snapshot" button on patient view
- Use cases:
  - Before starting antibiotics ("Pre-sepsis workup baseline")
  - During concerning changes ("Rapid deterioration at 14:30")
  - Before procedures ("Pre-intubation state")
  - After significant interventions ("1 hour post-fluid bolus")

**2. Automatic (System-Initiated):**
- Risk score increases >25% in 1 hour
- New high-risk alert triggered
- Shift change times (0700, 1500, 2300)
- Patient discharge initiated
- User notified: "Auto-snapshot recorded due to risk increase"

**3. Event-Based:**
- New sepsis diagnosis documented
- ICU discharge triggered
- Escalation of care (e.g., intubation, pressors started)

**Snapshot History View:**
- Timeline visualization of all snapshots
- Click any snapshot to see full state at that time
- Side-by-side comparison tool (compare snapshot A vs. snapshot B)
- Highlight differences in vitals, labs, risk score
- Show time elapsed between snapshots

**Storage:** Immutable records in `clinical_snapshots` table
- Never deleted or modified
- Audit trail for clinical decisions
- Training data for model refinement

### 7.5 Patient Discharge Workflow (Nurse & Physician)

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
- Mark patient record as "discharged" in database
- Stop continuous risk score updates
- Archive monitoring data
- Add record to `patient_outcomes` table
- Queue for weekly model retraining pipeline
- Generate performance metric:
  - True Positive / True Negative / False Positive / False Negative
  - Time-to-detection (hours before actual sepsis onset)

**Critical for TDD:**
This workflow ensures:
- Ground truth labels for model validation
- Feedback loop for continuous model improvement
- Performance tracking (precision, recall, lead time)
- False positive/negative analysis

### 7.6 Attention Clusters (Physician)

**Purpose:** Organize patients by clinical urgency to optimize rounding efficiency

**Cluster Definitions:**

**🔴 Critical Attention Cluster**
- Current risk score >70%
- Risk increased >30% in last 6 hours
- New high-risk alert in last 2 hours
- Physician-flagged for immediate review

**Display:** Red background, top of list

**🟡 Elevated Attention Cluster**
- Current risk score 30-70%
- Stable but with concerning trends
- Known risk factors (immunosuppression, post-op, etc.)
- Data completeness issues flagged

**Display:** Yellow background, middle of list

**🟢 Routine Monitoring Cluster**
- Current risk score <30%
- Stable trends for >12 hours
- No active alerts
- Expected discharge planning

**Display:** Green background, bottom of list

**Within-Cluster Sorting:**
- Primary: Risk score (high to low)
- Secondary: Time since last physician assessment
- Tertiary: ICU length of stay (longer stays higher)

**Physician Unit Board Features:**
- Toggle between "Cluster View" and "All Patients Ranked"
- One-click to open 2nd level detail
- "Round-in-order" mode: Navigate patient-by-patient down the list
- Check-off: Mark patient as "Assessed" during rounds
- Cross-patient comparison: Select 2-3 patients, view side-by-side trends

**Workflow Example:**
1. Physician logs in, sees 12 ICU patients
2. 2 in Critical cluster → Rounds on these first
3. 5 in Elevated cluster → Rounds after critical
4. 5 in Routine cluster → Brief check-in or delegate to resident

### 7.7 Physician Documentation & Clinical Reasoning

**Enhanced Note-Taking Features:**

**Structured Assessment Template:**
- Problem list linked to objective data
- "Concerning because..." → auto-links to risk factors and vital trends
- "Differential diagnosis" → structured entry
- "Plan" → intervention orders linked to reasoning

**Clinical Reasoning Capture:**
- "Why I AM concerned about sepsis:"
  - Checkboxes for risk factors (links to data)
  - Free text clinical gestalt
  - Snapshot reference (e.g., "See snapshot from 08:45")

- "Why I am NOT concerned about sepsis:"
  - Document clinical judgment that overrides model
  - Link to confounders ("Patient always tachycardic baseline")
  - Alternative explanations ("Tachycardia due to pain, not sepsis")

**Treatment Response Tracking:**
- Link interventions to subsequent snapshots
- "Pre-antibiotic baseline" → "4 hours post-antibiotic"
- System auto-generates "Response summary":
  - Risk score change
  - Vital trend changes
  - Lab improvement/worsening

**Integration with Snapshot System:**
- Reference specific snapshots in notes
- "Clinical deterioration evident in snapshot [UUID]"
- Clickable links to view referenced snapshot

---

## 8. User Stories (Multi-Role)

### 8.1 Nurse User Story: Shift Start & Patient Intake

**Scenario:** Sarah (RN) arrives for day shift at 0700. She's assigned 3 ICU patients.

**Workflow:**
1. **Login → Unit Board (1st Level)**
   - Sees 3 patient cards sorted by priority score (highest to lowest)
   - Patient Martinez: 🔴 68% ↑ +12% (1h) — Priority: 86
   - Patient Chen: 🟡 45% → +0% (1h) — Priority: 45
   - Patient Johnson: 🟢 12% ↓ -3% (1h) — Priority: 12
   - Single action per card: 📸 Snapshot

2. **AI Summary Review:**
   - Martinez: "Increasing tachycardia, MAP trending down, WBC 14→18K. Night shift gave 1L bolus. MD aware."
   - Chen: "Post-op day 2, stable vitals, low-grade fever persisting."
   - Johnson: "Improving, possible discharge tomorrow."

3. **Priority Assessment:**
   - Starts bedside rounds with Martinez (highest priority score)
   - Clicks 📸 Snapshot button
   - Modal opens: "Why are you recording this snapshot?"
   - Voice-to-text: "Shift start assessment 0715. Patient alert, reports feeling 'off', denies specific complaints. Family notes he's 'not himself.'"
   - Clicks "Record Snapshot"
   - System captures full Level 1 + Level 2 state at 07:15

4. **New Admission at 0830:**
   - Patient Williams transferred from ED post-operatively
   - Sarah uses guided intake form:
     - Basic demographics (2 min)
     - Family provides context: "She has diabetes, recently on antibiotics for UTI"
     - Records baseline: "Family states BP normally runs 100/60, doesn't tolerate tachycardia well"
   - System begins risk tracking at 0930 (T+1 hour)

5. **Throughout Shift:**
   - Quick assessments every 2 hours using templated forms
   - Records patient subjective data: Pain levels, comfort, mental status
   - System auto-refreshes, alerts Sarah when Martinez's risk jumps to 75%
   - Records snapshot: "Pre-sepsis workup 1145, MD initiating blood cultures and antibiotics"

### 8.2 Physician User Story: Morning Rounds with Attention Clusters

**Scenario:** Dr. Patel begins ICU rounds at 0800, 12 patients on service.

**Workflow:**
1. **Login → Unit Board (Physician View with Attention Clusters)**
   - 🔴 Critical: 2 patients
   - 🟡 Elevated: 6 patients  
   - 🟢 Routine: 4 patients

2. **Critical Patient: Martinez**
   - Clicks card → Opens 2nd Level Detail View
   - **Risk Trajectory:** Shows sharp rise starting at 0400
   - **Deterioration Timeline:** 
     - 0400: HR 95→110, MAP 85→78
     - 0600: Temp 37.2→38.1, WBC 14→18
     - 0715: Lactate resulted: 2.8 (was 1.2 yesterday)
   - **Signal Explanations:**
     - "Tachycardia: 110 bpm, 18% above patient baseline of 93"
     - "MAP trending down: -9% over 6 hours"
     - "Rising WBC with temperature spike"
     - "Lactate elevation suggesting tissue hypoperfusion"
   - **Confounders Panel:** None flagged (not on beta blockers, no chronic tachycardia)
   - **AI Nursing Summary:** Synthesizes overnight notes highlighting subtle mental status changes

3. **Clinical Decision:**
   - Records snapshot: "Pre-intervention baseline 0815"
   - Documents reasoning: "Concerning for early sepsis. Lactate trending up, clinical picture consistent. Initiating sepsis workup."
   - Orders: Blood cultures, antibiotics, fluid bolus, repeat lactate in 2 hours
   - System tracks Martinez in Critical cluster

4. **Elevated Patient: Chen**
   - Post-op day 2, persistent low-grade fever
   - 2nd Level View shows stable vital trends, no clustering of concerning changes
   - **Population Grounding:** "Similar post-op patients: 8% developed sepsis, typically after day 3"
   - **Clinical Judgment:** "Fever likely surgical, not septic. Continue monitoring."
   - Documents: "Why I'm NOT concerned: Stable hemodynamics, expected post-op course, no organ dysfunction."

5. **Follow-Up (1400):**
   - Returns to Martinez
   - **Snapshot Comparison Tool:** Compares 0815 baseline vs. 1400 state
   - Lactate: 2.8 → 2.1 (improving)
   - MAP: 78 → 82 (improved post-fluids)
   - Risk: 75% → 62% (trending down)
   - Documents: "Good response to early intervention. Continue antibiotics, monitor closely."

### 8.3 Discharge & Outcome Recording Story

**Scenario:** Patient Johnson improving, ready for ICU discharge.

**Workflow:**
1. **Physician Triggers Discharge (Day 3 ICU):**
   - Opens Johnson's record
   - Clicks "Initiate Discharge"

2. **Outcome Labeling (Mandatory Form):**
   - Sepsis diagnosis: ✓ Not septic during ICU stay
   - Infection source: N/A
   - ICU LOS: 3 days
   - Discharge disposition: Transfer to medical ward
   - Clinical summary: "Resolved respiratory distress, antibiotics completed for pneumonia."

3. **System Actions:**
   - Stops risk monitoring
   - Archives data
   - Adds to model feedback:
     - "True Negative: Never flagged high-risk, did not develop sepsis"
     - Validates model's low-risk assessment was correct

4. **Contrast: Martinez Outcome (Day 5):**
   - Discharge diagnosis: ✓ Confirmed sepsis (Sepsis-3 criteria)
   - Onset time: Day 2, 10:00 AM (documented in chart)
   - Source: Pneumonia
   - Treatment: Antibiotics, fluids, no vasopressors needed
   - Outcome: Improved, transferred to ward

5. **Model Feedback Analysis:**
   - "True Positive: Flagged high-risk 6 hours before clinical diagnosis"
   - System alerted at 0400, sepsis diagnosed at 1000
   - Lead time: 6 hours (within prediction horizon)
   - Validates model effectiveness

---

## 9. Product Description (Enhanced Architecture)

The product is a **continuous surveillance and triage support system** for ICU clinicians, supporting distinct workflows for nurses and physicians through multi-level information presentation.

### 9.1 Patient Data Lifecycle

**Phase 1: ICU Admission (T=0)**
- Patient enters ICU (not septic at admission per scope)
- Nurse collects historical data via guided intake form
- Family provides contextual information and baseline behaviors
- System initializes patient record and baseline calculation
- First risk score generated at T+1 hour

**Phase 2: Active ICU Monitoring (T=0 to discharge)**
- **Continuous Ingestion:**
  - Vitals: Every 5-15 minutes from bedside monitors
  - Labs: Periodic (q6h-q24h depending on test)
  - Medications: Event-based (administration times)
  - Nursing notes: Ad-hoc (hourly to q4h)
  - Patient subjective data: As needed
  - Physician assessments: Daily rounds + as needed

- **Risk Score Updates:** Hourly (configurable)
- **Alert Generation:** When risk crosses thresholds
- **Snapshot Recording:** 
  - User-triggered (before interventions, during changes)
  - Auto-triggered (risk jumps, shift changes)
  - Event-triggered (procedures, deterioration)

- **Baseline Tracking:**
  - Patient-specific baselines updated using rolling windows
  - Accounts for expected ICU trajectory (e.g., post-op improvement)

**Phase 3: ICU Discharge (T=end)**
- Physician completes outcome labeling form (mandatory)
- Final assessment and risk score recorded
- Ground truth sepsis label applied:
  - Septic (Y/N)
  - If yes: Time of onset
  - Infection source
  - Treatment response
- Data archived for model retraining
- Snapshot history preserved as immutable record
- Model feedback metrics calculated (TP/TN/FP/FN, lead time)

### 9.2 System Processing Flow

At regular intervals (e.g., hourly), the system:
1. Ingests real-time vitals, labs, medications, and contextual notes
2. Aligns data to a fixed temporal grid
3. Constructs trend- and baseline-aware features
4. Estimates sepsis risk for the next 6 hours
5. Generates interpretable clinical explanations
6. Updates unit-level ranking and attention clusters
7. Surfaces confounders and contextual factors
8. Delivers role-appropriate views (1st level for nurses, 2nd level for physicians)

The system continuously emphasizes:
- **WHO** to worry about (ranked board, attention clusters)
- **WHY** they are concerning (signal explanations, baselines)
- **HOW** risk is changing over time (trajectories, snapshots)
- **WHAT** to consider (confounders, population grounding)

---

## 10. User Interface (UI) - Multi-Level Design

### Design Principles
- Interpretability over raw complexity  
- Trends over isolated values  
- Prioritization over alerts  
- Minimal cognitive load  
- Transparency over black-box outputs
- Role-appropriate information density

---

### Core Views

### 10.1 Unit-Level Board (1st Level - Nurse View)

**Purpose:** Rapid triage and attention prioritization

**Layout:**
- Grid or list of patient cards
- Sorted by Priority Score (global ranking, see Section 10.1.1)
- 3-6 patients visible without scrolling (typical nurse assignment)

**Per-Patient Card Contents:**
- Patient name, bed number, age
- Large color-coded risk indicator (🔴🟡🟢 + percentage)
- Trend arrow with delta percentage: `🔴 68% ↑ +12% (1h)`
- Single action button: 📸 Snapshot

**Interactions:**
- Click card → Opens simplified patient detail (still 1st level)
- Swipe right → Mark as "Reviewed"
- Swipe left → Flag for physician
- Pull to refresh

**Color Coding:**
- Red border: Critical attention (risk >70% or rapid rise)
- Yellow border: Elevated attention (risk 30-70%)
- Green border: Routine monitoring (risk <30%)

### 10.1.1 Ranking Algorithm: Risk + Trend Composite

**Objective:** Surface patients who are both high-risk AND rapidly worsening ahead of stable high-risk patients.

**Algorithm:**

Let:
- R(t) = current risk score (%)
- R(t-1h) = risk score 1 hour ago
- Δ1h = R(t) - R(t-1h)
- Δ+ = max(0, Δ1h) (only worsening counts)

Priority Score = R(t) + k × Δ+

where k = 1.5 (tunable parameter)

**Sorting:** All patients sorted by Priority Score in descending order (global ranking, not bucketed by color).

**Example:**
- Patient A: R(t) = 72%, Δ1h = +2% → Priority = 72 + 1.5×2 = 75
- Patient B: R(t) = 55%, Δ1h = +18% → Priority = 55 + 1.5×18 = 82
- Result: Patient B ranks higher despite lower absolute risk

**Trend Arrow Display:**

Display rules (tunable threshold X = 5 percentage points):
- ↑ if Δ1h ≥ +5
- ↓ if Δ1h ≤ -5
- → otherwise

Show Δ1h explicitly: `+12% (1h)` or `-6% (1h)`

**Color Thresholds (preserved for visual urgency):**
- Red: risk ≥70% or Δ1h ≥ +25%
- Yellow: risk 30-70%
- Green: risk <30%

Note: Color indicates urgency level but does NOT determine sort order.

---

### 10.2 Unit-Level Board (Physician View with Attention Clusters)

**Purpose:** Organize patients by urgency for efficient rounding

**Layout:**
- Three distinct clusters: Critical / Elevated / Routine
- Within each cluster, patients sorted by risk score (high to low)
- Expandable/collapsible cluster sections
- Shows all ICU patients on service (typically 8-15)

**Per-Patient Card Contents (More Detail than Nurse View):**
- All 1st level info PLUS:
- Risk score with 6-hour trend sparkline
- Key vital deviations from baseline (e.g., "HR +18% from baseline")
- Most concerning signal highlighted
- Time since last physician assessment
- Active alerts count
- Data completeness indicator

**Cluster Headers:**
- 🔴 **Critical Attention** (2 patients)
- 🟡 **Elevated Attention** (5 patients)
- 🟢 **Routine Monitoring** (8 patients)

**Interactions:**
- Click card → Opens 2nd level detail view
- "Round in order" button → Navigate sequentially
- Check-off → Mark patient as "Assessed"
- Compare mode → Select 2-3 patients, view side-by-side

### 10.3 Patient Detail View (1st Level - Nurse)

**Simplified single-patient view for bedside documentation**

**Components:**

**a. Current Status Panel**
- Current vitals (HR, BP, RR, SpO2, Temp) with trend arrows
- Last measurement time
- Risk score with simple explanation: "Concerning due to rising heart rate and dropping blood pressure"

**b. Recent Changes (Last 6 Hours)**
- Timeline of significant events
- Medication administrations
- Lab results (critical only)

**c. Quick Documentation**
- Pain scale slider
- Mental status dropdown
- Comfort level buttons
- Free-text note with voice-to-text
- Templated common observations

**d. Action Buttons**
- 📸 Record Snapshot
- 🔔 Flag for MD review
- 📋 Add detailed note
- ↩️ Return to unit board

### 10.4 Patient Detail View (2nd Level - Physician)

**Comprehensive analysis view for clinical decision-making**

**Components:**

#### a. Risk Trajectory Panel
- 24-hour risk score history (line graph)
- De-emphasized future projections (dotted line)
- Clear indication of acceleration vs stability
- Threshold lines (e.g., 70% high-risk threshold)

#### b. Deterioration Timeline / Clinical Event Log
- Time-ordered clinically meaningful events
- Vital threshold crossings and rapid changes
- Lab results with abnormal values highlighted
- Medication administrations
- Procedures and interventions
- Nursing notes (AI-summarized)
- Emphasis on temporal clustering of concerning events

#### c. Signal-Based Risk Explanation Panel
- Ranked list of contributing factors:
  - "Tachycardia: 115 bpm, 22% above baseline of 94"
  - "MAP declining: 72 mmHg, -12% over 6 hours"
  - "Lactate trending up: 2.8, was 1.2 yesterday"
- Magnitude bars showing relative contribution
- Comparisons to patient-specific baselines
- Observable, actionable signals only

#### d. Context & Confounders Panel
- **Comorbidities:** Checkboxes with active conditions
- **Medications Affecting Interpretation:**
  - Beta blockers → "May mask tachycardia"
  - Immunosuppression → "Increased infection risk"
- **Recent Procedures:** Surgery, lines, procedures
- **Chronic Baseline Abnormalities:** Known deviations

#### e. Therapy & Antibiotic Context
- Active antimicrobial therapy timeline
- Antibiotic start times
- Empiric vs. culture-directed
- Days of therapy
- Presented as context, not model inputs

#### f. Population Grounding (Comparable Historical Cases)
- "Among 127 similar ICU stays (post-op, age 65-75, elevated WBC):"
  - 23% developed sepsis
  - Median time to sepsis: 36 hours
  - 8% progressed to septic shock
- Used to support clinical intuition, not prediction

#### g. Clinical Snapshots Timeline
- Visual timeline of recorded snapshots
- User-triggered and auto-captured snapshots
- Click to view snapshot details
- Compare snapshots side-by-side
- Shows treatment response over time

#### h. System Transparency Section
- Model firing rate at unit level (e.g., "Currently alerting on 3/15 patients")
- Intended prediction window: "6-hour risk estimate"
- Precision at current operating point: "78% of high-risk alerts confirmed sepsis"
- Data completeness indicators: "HR: continuous, Labs: 12h old"
- Last model update timestamp

#### i. Physician Documentation Area
- Structured assessment template
- Clinical reasoning capture ("Why I AM / am NOT concerned")
- Link to specific signals and snapshots
- Treatment plan with linked orders

---

### 10.5 Clinical Snapshot System UI

**Purpose:** Git-like version control for clinical states

**Snapshot Recording Interface:**

**Button Placement:**
- Prominent "📸 Record Snapshot" button
- Available in both 1st and 2nd level patient views
- Color-coded: Green (ready), Yellow (recording), Blue (saved)

**Recording Modal:**
```
┌─────────────────────────────────────────┐
│  📸 Record Clinical Snapshot            │
├─────────────────────────────────────────┤
│  Why are you recording this snapshot?   │
│  [                                   ]  │
│  (Voice-to-text enabled)                │
│                                         │
│  [Cancel]              [Record Snapshot]│
└─────────────────────────────────────────┘
```

**Rationale:** Tags removed to reduce documentation friction. The free-text note with voice-to-text provides flexible context capture without constraining clinical reasoning to predefined categories.

**Snapshot Timeline View:**
- Horizontal timeline at bottom of patient detail view
- Icons represent snapshots: 📸 (user), 🤖 (auto), ⚠️ (event)
- Click snapshot → Opens snapshot detail modal
- Hover → Shows tooltip with timestamp and user note

**Snapshot Detail Modal:**
```
┌─────────────────────────────────────────────────────────┐
│  Snapshot: Pre-antibiotic baseline                      │
│  2026-01-20 08:15:32  |  Recorded by: Dr. Patel        │
├─────────────────────────────────────────────────────────┤
│  Vitals:                                                │
│    HR: 110 bpm (↑ 18% from baseline)                   │
│    MAP: 78 mmHg (↓ 9% from baseline)                   │
│    Temp: 38.1°C                                         │
│    RR: 22, SpO2: 96%                                    │
│                                                         │
│  Labs (within 24h):                                     │
│    WBC: 18 K/μL (↑ from 14)                            │
│    Lactate: 2.8 mmol/L (↑ from 1.2)                    │
│                                                         │
│  Risk Score: 75% (6-hour sepsis risk)                  │
│                                                         │
│  Clinician Note:                                        │
│  "Concerning for early sepsis. Lactate trending up,    │
│   clinical picture consistent. Initiating workup."     │
│                                                         │
│  [Compare to Another Snapshot]  [Export]  [Close]      │
└─────────────────────────────────────────────────────────┘
```

**Snapshot Comparison Tool:**
- Side-by-side view of two snapshots
- Differences highlighted in color (red = worse, green = better)
- Time elapsed between snapshots shown prominently
- Automatic calculation of % changes

**Auto-Snapshot Notifications:**
- Toast notification: "📸 Auto-snapshot recorded due to risk increase"
- Non-intrusive, dismissible
- Shows in notification center
- Can review later
