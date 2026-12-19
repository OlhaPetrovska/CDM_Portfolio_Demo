# 05 — Data Management Plan (Executive Summary)

> **Disclaimer:** Illustrative / mock DMP summary created solely for a Clinical Data Management portfolio demonstration. No real study, sponsor SOP, or patient data are referenced.

## 1. Purpose & Scope
This document outlines the high-level data management governance for the mock Phase II Type 2 Diabetes Mellitus study (30 subjects; visits `SCR`, `BL`, `W4`), covering data collection, edit checks, query management, coding concepts, reconciliation, and database lock readiness.

## 2. Roles & Responsibilities
- **Clinical Data Manager (CDM) / Lead:** Owns DMP, eCRF design input, edit check specifications, query oversight, reconciliation tracking, and database lock checklist.
- **Clinical Research Associate (CRA) / Site Staff:** Source data verification (SDV), timely eCRF entry, and responding to site queries.
- **Medical Monitor / Safety:** Reviews clinical plausibility of `AE`/`SAE` cases and medical coding escalations.
- **Biostatistics / Statistical Programming:** Defines analysis specifications, reviews `SDTM`-aligned outputs, and validates lock datasets.

## 3. Data Cleaning & Query Workflow
- **Automated & Programmatic Checks:** Run against `02_Edit_Checks/edit_checks.csv` on incoming datasets (`03_Data_Cleaning/raw_synthetic_data.csv`).
- **Severity Prioritization:** `Critical` (e.g., missing/invalid `SUBJID`, `ICF_DT`, `SBP <= DBP`, `AE_START < ICF_DT`, missing `AESER`) are triaged first, followed by `Major` and `Minor`.
- **Lifecycle:** `Open` → site clarification (`Answered`) → CDM verification against source logic → `Closed` (logged in `query_log.csv`).

## 4. Coding & Standards Governance
- **Illustrative Concept Only:** `04_CDISC_Mapping/mapping_draft.csv` demonstrates `CDASH`-to-`SDTM` alignment and conceptual references to `MedDRA` / `WHODrug` / `LOINC` without using licensed dictionaries or real patient records.
- **Audit Trail:** Changes in real EDC/CDM environments must preserve user ID, timestamp, old/new value, and reason for change.

## 5. Reconciliation & Quality Control
- **Safety / SAE Reconciliation:** Periodic cross-checks between clinical `AE` records and serious event flags (`AESER`).
- **Lab & Visit Review:** Verify missing baseline `HBA1C` (`VISIT == BL`), out-of-range values, and visit window deviations.

## 6. Database Lock (DBL) Readiness Checklist
- [ ] All `Critical` and `Major` queries resolved or formally documented.
- [ ] Required forms (`DM`, `VS`, `LB`, `CM`, `AE`) complete or justified as missing.
- [ ] Safety/SAE and lab reconciliations completed with no unresolved discrepancies.
- [ ] Final `cleaned_data.csv` / `SDTM`-mapped package archived with versioned documentation.
- [ ] Written DBL sign-off from CDM Lead, Biostatistician, and Study Lead.
