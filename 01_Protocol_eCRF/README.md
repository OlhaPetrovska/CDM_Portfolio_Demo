# 01 — Mock Protocol & eCRF Specification

> **Disclaimer:** Synthetic / mock study designed solely for a Clinical Data Management portfolio demonstration. No real patients, clinical sites, sponsors, or confidential data are used.

## Mock Study Overview
- **Indication:** Type 2 Diabetes Mellitus (illustrative Phase II, open-label, 30 subjects, 3 visits: Screening, Baseline/Day 1, Week 4)
- **Primary Endpoint:** Change in HbA1c / blood pressure stability and safety monitoring
- **Scope:** Core eCRF structure supporting edit checks (`02_Edit_Checks`), synthetic data cleaning (`03_Data_Cleaning`), and CDISC mapping (`04_CDISC_Mapping`)

## eCRF Forms Specification

| Form | Variable | Data Type | Allowed Range / Values | Required | Notes |
|---|---|---|---|---|---|
| `DM` | `SUBJID` | String | `SUBJ-001` .. `SUBJ-030` | Yes | Unique subject ID |
| `DM` | `ICF_DT` | Date (`YYYY-MM-DD`) | `<=` first visit | Yes | Informed consent date |
| `DM` | `AGE` | Integer | `18`–`85` | Yes | At consent |
| `DM` | `SEX` | Coded | `M`, `F` | Yes | Biological sex |
| `VS` | `VISIT` | Coded | `SCR`, `BL`, `W4` | Yes | Visit code |
| `VS` | `VS_DT` | Date (`YYYY-MM-DD`) | Within visit window | Yes | Assessment date |
| `VS` | `SBP` | Integer (mmHg) | `70`–`240` | Yes | Must be `> DBP` |
| `VS` | `DBP` | Integer (mmHg) | `40`–`140` | Yes | Must be `< SBP` |
| `LB` | `HBA1C` | Decimal (%) | `4.0`–`15.0` | Yes | Central/local lab |
| `CM` | `CMTRT` | String | Free text (mock) | Conditional | Concomitant medication |
| `CM` | `CM_START` | Date (`YYYY-MM-DD`) | Valid date | Conditional | Flag if prior to `ICF_DT` |
| `AE` | `AETERM` | String | Free text (mock) | Conditional | Adverse event term |
| `AE` | `AE_START` | Date (`YYYY-MM-DD`) | `>= ICF_DT` | Conditional | Check against `SAE` flag |
| `AE` | `AESER` | Coded | `Y`, `N` | Conditional | Serious AE indicator |
