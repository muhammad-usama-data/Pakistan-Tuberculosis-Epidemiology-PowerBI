# Pakistan Tuberculosis Epidemiological & Treatment Outcomes Analysis (2000–2025)

An end-to-end Power BI business intelligence project examining 25 years of Tuberculosis (TB) surveillance, case detection gaps, and drug-resistant TB (MDR/RR-TB and XDR-TB) treatment outcomes in Pakistan.

---

## Dashboard Preview

### 1. National Burden & Surveillance Trends (2000–2025)
![National Burden Dashboard](1.%20National%20Burden.png)

### 2. Drug-Resistant TB (MDR/RR-TB) & Regimen Outcomes
![Drug Resistant TB Dashboard](2.%20Drug%20Resistant%20TB.png)

---

## Project Purpose & Analytical Questions

Pakistan carries one of the highest Tuberculosis burdens globally. Evaluating public health performance requires looking beyond raw case counts to understand how many patients go undiagnosed and how effectively drug-resistant strains are treated.

This report was built to answer four practical questions:
1. **Burden vs. Detection:** How many estimated incident TB cases occur in Pakistan compared to cases officially notified and enrolled in treatment?
2. **COVID-19 Disruption & Recovery:** How did 2020 lockdowns affect case notifications, and how strongly did quarterly notifications rebound between 2020 and Q2 2025?
3. **Second-Line Treatment Bottleneck:** What share of estimated Rifampicin-Resistant / Multidrug-Resistant TB (RR/MDR-TB) patients actually start second-line therapy?
4. **Regimen Efficacy:** How have cure rates for RR-TB, Extensively Drug-Resistant TB (XDR-TB), and HIV-coinfected TB changed over time?

---

## Data Sources

All data comes from official **World Health Organization (WHO) Global Tuberculosis Programme** surveillance releases:

* **WHO Tuberculosis Indicators for Pakistan (`tuberculosis_indicators_pak.csv`):** Accessed via the Humanitarian Data Exchange (HDX). Contains 296 annual national records covering 16 epidemiological and clinical indicators from 2000 to 2025.
* **WHO Provisional TB Notifications (`TB_provisional_notification.csv`):** Accessed via the WHO Global TB Data portal. Provides quarterly case notification counts for Pakistan from Q1 2020 through Q2 2025.
* **WHO TB Data Dictionary:** Used to verify indicator definitions, reporting windows, and denominator rules.
---

## Data Preparation & Modeling (Power Query & Star Schema)

Rather than pre-cleaning the files in SQL or Excel, all data transformation and modeling were completed inside Power BI:

1. **Data Profiling & Audit:** Verified column quality across all rows, confirmed zero duplicate Year–Indicator combinations, and verified that demographic breakdown columns (`DIMENSION`) were unpopulated (confirming all rows represent national totals).
2. **Pivoting Long Data to Wide (`Fact_TB_Annual_Pakistan`):** The raw WHO CSV stacked all 16 metrics—mixing case counts, incidence rates per 100,000, and percentages—into a single `Numeric` column. Pivoting `GHO (DISPLAY)` reshaped the 296 rows into 26 clean annual records (2000–2025) with properly typed columns.
3. **Unpivoting Quarterly Surveillance (`Fact_TB_Quarterly_Pakistan`):** Filtered the global provisional dataset to Pakistan, retained `year` and `q_1`–`q_4`, and unpivoted the quarter columns into 18 chronological records (2020 Q1–2025 Q2) while automatically removing empty future/unreported quarters.
4. **Star Schema Modeling (`Dim_Year`):** Created a central `Dim_Year` dimension table (2000–2025) grouped into three public health policy eras (`MDG Era 2000–2012`, `End TB Expansion 2013–2019`, and `COVID & Post-COVID Surge 2020–2025`) connected via one-to-many (`1:*`), single-direction relationships to both fact tables.

---

## Key DAX Measures

All calculations are stored in a dedicated `_Measures` table, separating additive case counts (`SUM`) from non-additive rates and percentages (`AVERAGE` and `DIVIDE`):

* **Undetected Case Gap:** `Missing TB Cases = [Total Incident Cases] - [Total Notified Cases]`
* **Pediatric TB Share:** `Pediatric TB Share % = DIVIDE(SUM(Fact_TB_Annual_Pakistan[Incident_Cases_Children]), [Total Incident Cases], 0)`
* **MDR-TB Treatment Enrollment Rate:** Uses a blank guard (`IF(NOT ISBLANK([RR-TB Incident Cases]), DIVIDE([MDR Cases Started Tx], [RR-TB Incident Cases], 0), BLANK())`) so pre-2015 years—before WHO revised RR-TB incidence estimates—do not distort the ratio.

---

## Key Findings

* **7.63 Million Undetected Cases (2000–2025):** Across the 26-year span, Pakistan recorded an estimated **14.55M** incident TB cases against **6.92M** notified and treated cases—leaving roughly half of cumulative cases unnotified or treated outside national reporting systems.
* **Post-2020 Surveillance Recovery:** Treatment coverage dipped sharply during 2020 COVID-19 disruptions before climbing above **70%** by 2024–2025. Quarterly notifications rebounded from a Q2 2020 low (~50K cases) to nearly **130K cases per quarter** by Q2 2025.
* **MDR-TB Enrollment Gap (21.3%):** Between 2015 and 2025, only **21.3%** of estimated RR/MDR-TB cases were enrolled on second-line treatment (`42K` started on treatment from 2008–2025 vs. `196K` estimated RR-TB cases from 2015–2025), pointing to a critical diagnostic-to-treatment linkage bottleneck.
* **XDR-TB Cure Rate Surge:** Treatment success for Extensively Drug-Resistant TB (XDR-TB) rose from roughly **31% in 2015** to over **75% by 2023**, aligning with the transition from lengthy injectable regimens to shorter, all-oral bedaquiline-based regimens.

---

## Dataset Limitations

* **National Aggregation:** The WHO public files used here report national-level figures and do not include provincial (Punjab, Sindh, KP, Balochistan) or district-level breakdowns.
* **Reporting Lag on Treatment Outcomes:** Because MDR/XDR-TB regimens take 9–20 months to complete, WHO reports treatment success rates two years behind case notifications (covering cohorts up to 2023 in this release).

---

## Repository Structure

* `1. National Burden.png` — Page 1 dashboard export (National Burden & Quarterly Surveillance)
* `2. Drug Resistant TB.png` — Page 2 dashboard export (MDR/RR-TB & Regimen Outcomes)
* `1_Raw Data/` — Original WHO & HDX CSV files
* `Pbix/` — Power BI Desktop report file (`.pbix`)
* `README.md` — Project documentation
