# ICU Sepsis Risk Monitoring & Decision Support System

Welcome to the project wiki! This system provides interpretable early warning signals for sepsis risk in the ICU through a three-view architecture optimized for clinical workflows.

## 📋 Recent Updates (Version 2.0)

**Architecture Redesign (January 2026):**
- Migrated from two-level (nurse/physician) to **three-view architecture**
- Implemented **engine-based backend** (3 controllers, 6 engines)
- Redesigned **database schema** with 5 core tables
- Updated all workflows to support new view paradigm
- Added architecture diagram to TDD

## 🏗️ Architecture Overview

### Three-View Frontend
1. **Management View** — Unit-level patient board with priority ranking
2. **Patient View** — Real-time monitoring with 1-hour activity timeline
3. **Prediction View** — Historical risk trajectory over entire ICU stay

### Engine-Based Backend

**3 Controllers (Orchestration):**
1. **Ingestion Controller** — Coordinates data ingestion and feature engineering
2. **Scoring Controller** — Coordinates ML inference pipeline
3. **Rendering Controller** — API layer for frontend views

**6 Engines (Processing):**
- **Backend Engines:** Upsert, DB, ML
- **View Engines:** Prediction, Patient, MGT

### Database Schema
- `icu_stay_summary` — Patient demographics and baselines
- `feature_catalog` — Feature metadata dictionary
- `icu_feature_events` — Raw timestamped clinical events
- `icu_hourly_feature_matrix` — ML-ready feature vectors
- `icu_hourly_predictions` — Risk scores and predictions

## 📚 Documentation

### [Product Requirements Document (PRD)](PRD.md)
**Version 2.0** | Updated: 2026-01-27

Complete product specification including:
- Three-view information architecture
- View-specific workflows
- User stories aligned with new architecture
- Updated UI specifications

### [Technical Design Document (TDD)](TDD.md)
**Version 2.0** | Updated: 2026-01-27

Technical implementation details:
- Engine-based architecture (3 controllers, 6 engines)
- Architecture diagram with data flow
- Data schema with ER diagrams (5 tables)
- Engine specifications (Upsert, DB, ML, Prediction, Patient, MGT)
- API contracts for three views

## 🎯 Key Features

- **Priority-based triage:** Patients ranked by risk + trend composite
- **1-hour timeline:** Recent activity at a glance (Patient View)
- **Complete history:** Full risk trajectory (Prediction View)
- **Interpretable explanations:** Clinical language, not model internals
- **Baseline tracking:** Patient-specific deviation analysis
- **Outcome labeling:** Ground truth for model improvement

## 🔄 Data Pipeline Flow

```
Raw Events
    ↓
Ingestion Controller
    ├→ Upsert Engine → Patients & Events Tables
    └→ DB Engine → Feature Matrix
         ↓
Scoring Controller
    └→ ML Engine → Predictions Table
         ↓
Rendering Controller
    ├→ MGT Engine → Management View
    ├→ Patient Engine → Patient View
    └→ Prediction Engine → Prediction View
```

![Architecture Diagram](DSC%20180%20Data%20Product%20Architecture.jpg)

## 🚀 Quick Start

1. **Read the PRD** — Understand product vision and workflows
2. **Review the TDD** — Understand technical architecture
3. **Explore database schema** — See ER diagram in TDD Section 4
4. **Check API contracts** — See TDD Section 10 for endpoints

## 📊 System Scope

- **Population:** Adult ICU patients (not septic at admission)
- **Prediction horizon:** 6 hours
- **Update frequency:** Hourly
- **Data sources:** Vitals, labs, medications, procedures, notes

---

*Last updated: 2026-01-28 | Version 2.0 (Engine-Based Architecture)*
