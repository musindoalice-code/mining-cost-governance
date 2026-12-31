# Mining Cost-per-Tonne & Operational Risk Governance Pipeline

An end-to-end **Data, Risk, Compliance, and AI Governance** reference implementation built on **Databricks (Unity Catalog + Medallion Architecture + AI/BI Dashboards)** using South African gold mining operational disclosures.

> **Why this project exists:** Standard BI dashboards show *what* happened to unit costs. This solution proves *whether the underlying data can be trusted*, enforces automated **Data Quality (DQ) quarantine controls**, monitors **Key Risk Indicators (KRIs)** aligned to JSE/SAMREC and MHSA/DMRE standards, and documents **AI model risk controls**.

---

## 1. Architecture & Governance Controls

```text
[Raw Quarterly CSVs] ──► [Bronze: Unity Catalog Volume & Raw Table]
                              │  • Classification Tags (Internal_Financial, JSE_SAMREC)
                              │  • Immutable Ingestion Timestamp & Source Lineage
                              ▼
                         [Silver: Automated DQ Gatekeeper]
                           ├──► [silver.quarterly_ops_clean] (Passed + Steward Warnings)
                           ├──► [silver.quarterly_ops_quarantine] (Blocked Bad Records)
                           └──► [silver.dq_audit_log] (Rule Pass/Fail Telemetry)
                              │
                              ▼
                         [Gold: Executive KPIs & KRI Thresholds]
                           └──► [gold.cost_per_tonne_kris]
                                 • Cost/Tonne (ZAR/t) & QoQ Variance %
                                 • Cost Spike KRIs (>5% Amber, >10% Red)
                                 • Safety LTIFR KRIs (>1.20 Amber, >1.50 Red)
```

### Key Governance Capabilities Demonstrated
* **Unity Catalog Metadata & Lineage:** Table/column documentation, regulatory tagging (`JSE_SAMREC`), and automated column-level lineage from raw file ingestion to executive KPIs.
* **Preventative Data Quality Quarantine:** Invalid records (e.g., negative tonnes milled, zero operating cost) are isolated into `silver.quarterly_ops_quarantine` with explicit failure codes (`ERR_01`, `ERR_02`) rather than silently corrupting unit cost calculations.
* **Second-Line Override Tracking:** Records originating from `MANUAL_ADJ` are tagged (`WARN_01`) for Financial Controller sign-off prior to disclosure.
* **AI Model Risk Governance:** Includes a [NIST AI RMF / ISO 42001 Model Card](governance/ai_model_card.md) governing a simulated ore-grade and mill-throughput optimizer (drift thresholds, human-in-the-loop sign-off, deterministic fallback).

---

## 2. Repository Structure

```text
mining-cost-governance/
├── data/
│   └── sa_mining_quarterly_ops.csv        # Quarterly shaft production, cost & LTIFR dataset
├── notebooks/
│   ├── 01_bronze_ingest.py                # Unity Catalog setup, raw ingest & metadata tagging
│   ├── 02_silver_dq_quarantine.py         # DQ validation rules, quarantine routing & audit log
│   └── 03_gold_kpis_governance.py         # Cost/tonne calculations & Red/Amber/Green KRIs
├── sql/
│   └── dashboard_queries.sql              # 6 SQL datasets powering the Databricks AI/BI Dashboard
├── governance/
│   ├── data_dictionary.md                 # Metric definitions, formulas & data owners
│   ├── control_matrix.csv                 # Risk-to-control mapping, frequency & audit evidence
│   └── ai_model_card.md                   # AI risk assessment & human-in-the-loop controls
└── docs/
    ├── dashboard_operational.png          # [Add screenshot of Dashboard Tab 1]
    ├── dashboard_governance.png           # [Add screenshot of Dashboard Tab 2]
    └── unity_catalog_lineage.png          # [Add screenshot of Unity Catalog Lineage Graph]
```

---

## 3. Control Matrix Summary

| Control ID | Risk Domain | Control Objective | Automated Technical Control | Owner |
| :--- | :--- | :--- | :--- | :--- |
| **MIN-DQ-01** | Financial Integrity | Prevent negative/zero production or cost rows from distorting Cost/Tonne | `ERR_01` & `ERR_02` quarantine routing in `02_silver_dq_quarantine.py` | Mine Finance Data Steward |
| **MIN-DQ-02** | Auditability | Flag unapproved manual adjustments for second-line review | `WARN_01` tagging on `MANUAL_ADJ` source records | Group Financial Controller |
| **MIN-REG-01** | Safety & Regulatory | Escalate rising injury rates aligned to MHSA / DMRE thresholds | Automated `safety_kri_status` alert when `LTIFR > 1.50` | VP Health & Safety |
| **MIN-AI-01** | AI Model Risk | Prevent ore-grade model drift from driving uneconomic mine plans | Geologist HITL sign-off gate & drift threshold in `ai_model_card.md` | Chief Mineral Resource Manager |

---

## 4. Dashboard Views (Databricks AI/BI)

### Tab 1: Operational Cost & Production Performance
* **KPI Counters:** Portfolio Cost per Tonne (ZAR/t), Total Gold Produced (kg), Average AISC (ZAR/kg), Portfolio LTIFR.
* **Visuals:** Quarterly Cost per Tonne trend by shaft (`Tshepong North`, `Moab Khotsong`, `Mponeng`) and Recovered Grade (g/t) vs. Unit Cost correlation.
*(Insert `docs/dashboard_operational.png` here)*

### Tab 2: Governance, Data Quality & KRI Risk Telemetry
* **DQ Telemetry:** Stacked pass/warning/quarantine breakdown per quarter from `silver.dq_audit_log`.
* **Exception Registers:** Live KRI breach register highlighting >10% QoQ cost spikes, LTIFR breaches, and quarantined rows awaiting remediation.
*(Insert `docs/dashboard_governance.png` here)*

---

## 5. How to Reproduce
1. Clone this repository into **Databricks Workspace → Git folders**.
2. Upload `data/sa_mining_quarterly_ops.csv` to `/Volumes/mining_gov/bronze/raw_files/`.
3. Run notebooks `01_bronze_ingest.py`, `02_silver_dq_quarantine.py`, and `03_gold_kpis_governance.py` sequentially on Serverless compute.
4. Import `sql/dashboard_queries.sql` into **Databricks AI/BI Dashboards** to render both executive tabs.
