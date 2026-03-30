# SBA Business Valuation & Risk Assessment System

**From Manual Excel Valuation → Automated Azure Pipeline**

**Author:** Anthony Njuguna Wangari
**Timeline:** 6 weeks (~6 hrs/week = 36 total hours)
**Stack:** Excel → Azure Data Factory → Azure SQL Database → Python → Power BI
**GitHub repo name:** `sba-valuation-engine`

---

## 1. Business context

Small business acquisitions — through SBA lending, M&A deals, and search fund entrepreneurship — rely heavily on manual valuation processes. A typical business broker or lender analyst spends hours in Excel pulling industry benchmarks, calculating valuation multiples, and scoring risk factors by hand. The results are static, non-reproducible, and inconsistent across analysts.

This project demonstrates the full transformation: starting with a realistic manual valuation workflow, then engineering an automated system that ingests real SBA lending data, economic indicators, and industry benchmarks to produce quantitative risk scores and valuation outputs surfaced through an interactive Power BI dashboard.

**Direct relevance to Value Buddy:** This project mirrors the core product — AI-powered business valuations for SBA lenders and M&A professionals. Every component maps to a Value Buddy JD responsibility.

---

## 2. Skills demonstrated (mapped to Value Buddy JD)

| JD Responsibility | Project Component |
|---|---|
| Risk assessment analytics | 4-category risk scoring framework |
| Financial performance benchmarking | Industry comparison using BLS/Census data |
| SBA loan default risk analysis | Historical 7(a) default rate modeling |
| Supply chain & tariff risk | Trade exposure analysis by NAICS code |
| Financial & transaction data analysis | Valuation multiples, financial statement analysis |
| Data visualization & reporting | Power BI interactive dashboard |
| Excel / Python / SQL proficiency | Used across all phases |

---

## 3. Data sources (all free, publicly available)

### Primary: SBA 7(a) Loan Data
- **Source:** https://data.sba.gov/dataset/7-a-504-foia
- **What:** Historical loan-level data including loan amount, NAICS code, state, approval/charge-off status, bank, term, jobs supported
- **Size:** ~1.5M+ records (2010-present)
- **Use:** Default rate analysis by industry, geography, loan size; lending risk indicators

### Secondary: FRED Economic Indicators
- **Source:** https://fred.stlouisfed.org/docs/api/fred/ (free API key)
- **Key series:**
  - FEDFUNDS (Federal Funds Rate)
  - GDP (Gross Domestic Product)
  - UNRATE (Unemployment Rate)
  - CPIAUCSL (Consumer Price Index)
  - State-level unemployment (e.g., KYUR for Kentucky)
- **Use:** Economic context for risk scoring, macro trend overlay on dashboard

### Secondary: BLS Industry Data
- **Source:** https://www.bls.gov/cew/ (Quarterly Census of Employment and Wages)
- **What:** Industry-level employment, wages, establishment counts by NAICS code
- **Use:** Industry benchmarking, peer comparison for valuation context

### Secondary: US Census Trade Data (for tariff exposure)
- **Source:** https://usatrade.census.gov/ or https://dataweb.usitc.gov/
- **What:** Import/export values by commodity/country
- **Use:** Supply chain exposure scoring by industry

---

## 4. Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  DATA SOURCES                                                │
│  SBA 7(a) CSV  │  FRED API  │  BLS QCEW  │  Census Trade   │
└───────┬─────────────┬────────────┬──────────────┬───────────┘
        │             │            │              │
        ▼             ▼            ▼              ▼
┌─────────────────────────────────────────────────────────────┐
│  AZURE DATA FACTORY                                          │
│  Pipeline: ingest_sba_loans                                  │
│  Pipeline: ingest_fred_indicators                            │
│  Pipeline: ingest_industry_benchmarks                        │
│  Schedule: Weekly refresh (or manual trigger)                │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  AZURE SQL DATABASE (free tier)                              │
│                                                              │
│  Raw layer:    raw.sba_loans, raw.fred_series,              │
│                raw.industry_benchmarks, raw.trade_data       │
│                                                              │
│  Staging:      stg.sba_loans_cleaned,                       │
│                stg.economic_indicators_pivoted                │
│                                                              │
│  Analytics:    dim_industry, dim_geography, dim_date         │
│                fact_sba_loans, fact_risk_scores               │
│                fact_valuation_outputs                         │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  PYTHON RISK SCORING ENGINE                                  │
│  risk_scorer.py — reads from Azure SQL, writes scores back  │
│                                                              │
│  Score 1: Financial Health (0-25 pts)                        │
│  Score 2: SBA Default Probability (0-25 pts)                 │
│  Score 3: Industry Benchmark Position (0-25 pts)             │
│  Score 4: Tariff/Supply Chain Exposure (0-25 pts)            │
│  Composite: Total Risk Score (0-100)                         │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│  POWER BI DASHBOARD                                          │
│  Page 1: Valuation Summary (multiples, comps, risk score)   │
│  Page 2: SBA Lending Landscape (defaults by industry/geo)   │
│  Page 3: Risk Deep Dive (4-category breakdown, trends)      │
│  Page 4: Tariff & Supply Chain Exposure                      │
└─────────────────────────────────────────────────────────────┘
```

### Azure Resources (within free tier / $100 student credits)

| Resource | SKU | Est. Monthly Cost |
|---|---|---|
| Azure SQL Database | Free offer (100K vCore-sec, 32GB) | $0 |
| Azure Data Factory | First 5 activities free | ~$0-2 |
| Azure Blob Storage | 5GB (staging CSVs) | <$1 |
| **Total** | | **<$3/month** |

---

## 5. Phase-by-phase build plan

### PHASE 1: Excel "Before" Workbook (Week 1-2, ~12 hrs)

**Goal:** Build a professional, realistic manual valuation workbook for a synthetic small business. This IS a deliverable — it showcases your finance knowledge.

**The synthetic business:**
- "Metro Mechanical Services LLC" — a Louisville-based HVAC company
- Revenue: $2.8M, EBITDA: $420K, SDE: $520K
- 12 employees, 8 years in operation
- Seeking SBA 7(a) loan for ownership transfer
- NAICS code: 238220 (Plumbing, Heating, AC Contractors)

**Workbook tabs:**

1. **Company Overview** — Business description, key metrics, ownership structure
2. **Financial Statements** — 3 years of income statement, balance sheet (simplified)
3. **Valuation Multiples** — SDE multiple method (2.5-3.5x for HVAC), EBITDA multiple method, asset-based backup
4. **Risk Assessment** — Manual scoring grid:
   - Financial Health: margin trends, debt-to-equity, revenue growth (0-25)
   - Lending Risk: loan-to-value, DSCR, industry default rate estimate (0-25)
   - Industry Position: market share proxy, employee retention, customer concentration (0-25)
   - External Exposure: supply chain risk, tariff sensitivity, regulatory risk (0-25)
5. **Valuation Output** — Final range, risk-adjusted discount, recommended offer price
6. **Assumptions & Sources** — Document every assumption (this shows professionalism)

**Deliverables:**
- [ ] Excel workbook: `Metro_Mechanical_Manual_Valuation.xlsx`
- [ ] 1-page summary explaining methodology (for GitHub README)

**Time estimate:** 10-12 hours

---

### PHASE 2: Azure Infrastructure + Data Ingestion (Week 2-3, ~8 hrs)

**Goal:** Stand up the Azure environment and ingest real SBA data.

**Steps:**

1. **Azure setup (1 hr)**
   - Create resource group: `rg-sba-valuation`
   - Provision Azure SQL Database (free tier)
   - Create storage account for staging: `stsbavaluationdata`
   - Provision Azure Data Factory: `adf-sba-valuation`

2. **Schema creation (1 hr)**
   - Create raw, staging, and analytics schemas in Azure SQL
   - Build dimension tables: `dim_industry` (NAICS codes), `dim_geography` (state/MSA), `dim_date`
   - Build fact tables: `fact_sba_loans`, `fact_economic_indicators`

3. **SBA data ingestion (3 hrs)**
   - Download SBA 7(a) FOIA data (CSV)
   - Upload to Blob Storage
   - Build ADF pipeline: Blob → Azure SQL `raw.sba_loans`
   - Write SQL transformation: raw → staging (clean nulls, standardize NAICS, parse dates)
   - Load staging → `fact_sba_loans`

4. **FRED data ingestion (2 hrs)**
   - Register for FRED API key
   - Write Python script: `ingest_fred.py` (pulls key series via API, writes to Azure SQL)
   - ADF pipeline to orchestrate the Python script
   - Load to `fact_economic_indicators`

5. **Industry benchmark data (1 hr)**
   - Download BLS QCEW annual averages
   - Load to `dim_industry` enrichment columns

**Deliverables:**
- [ ] Azure resource group with all services running
- [ ] 3 ADF pipelines (SBA, FRED, BLS)
- [ ] Populated Azure SQL database with raw + staging + analytics layers
- [ ] `ingest_fred.py` script
- [ ] Screenshot of successful pipeline runs for README

**Time estimate:** 7-8 hours

---

### PHASE 3: Risk Scoring Automation (Week 3-4, ~8 hrs)

**Goal:** Translate the manual Excel scoring logic into an automated Python model that scores ANY business by NAICS code and geography.

**Risk scoring framework:**

```
COMPOSITE RISK SCORE (0-100)
├── Financial Health Score (0-25)
│   ├── Revenue growth trend (0-8)
│   ├── Profit margin vs industry avg (0-8)
│   └── Debt-to-equity ratio (0-9)
│
├── SBA Default Probability (0-25)
│   ├── Industry-level default rate from SBA data (0-10)
│   ├── Geographic default rate (0-8)
│   └── Loan size risk bucket (0-7)
│
├── Industry Benchmark Position (0-25)
│   ├── Establishment growth trend (0-8)
│   ├── Wage growth vs inflation (0-8)
│   └── Employment concentration (0-9)
│
└── Tariff/Supply Chain Exposure (0-25)
    ├── Import dependency ratio by NAICS (0-10)
    ├── Top trading partner concentration (0-8)
    └── Tariff rate exposure (0-7)
```

**Implementation:**

1. **`risk_scorer.py`** — Main scoring engine
   - Connects to Azure SQL via `pyodbc`
   - Accepts NAICS code + state + financial inputs as parameters
   - Queries historical SBA default rates for that industry/geo
   - Queries economic indicators for macro context
   - Computes each sub-score using quantile-based thresholds
   - Writes composite score to `fact_risk_scores`
   - Returns JSON output with score breakdown

2. **`scoring_config.yaml`** — Scoring weights and thresholds
   - Externalizes all magic numbers for easy tuning
   - Documents the methodology

3. **Validation**
   - Run scorer against the synthetic Metro Mechanical business
   - Compare automated output to manual Excel scores
   - Document any discrepancies (this is great interview material)

**Deliverables:**
- [ ] `risk_scorer.py` with full scoring logic
- [ ] `scoring_config.yaml` with documented thresholds
- [ ] Validation comparison: manual vs automated scores
- [ ] Unit tests for edge cases

**Time estimate:** 7-8 hours

---

### PHASE 4: Power BI Dashboard (Week 4-5, ~6 hrs)

**Goal:** Build an interactive dashboard that a lender or broker could actually use.

**Connection:** Power BI Desktop → Azure SQL Database (DirectQuery or Import)

**Dashboard pages:**

**Page 1: Valuation Summary**
- Card visuals: estimated valuation range, composite risk score, risk grade (A-F)
- Gauge: risk score with color bands (green/yellow/red)
- Table: valuation by method (SDE multiple, EBITDA multiple, asset-based)
- Slicer: select NAICS code to re-run for different industries

**Page 2: SBA Lending Landscape**
- Map visual: default rates by state (choropleth)
- Bar chart: top 10 industries by loan volume
- Line chart: SBA lending trends over time
- Scatter: loan size vs default rate

**Page 3: Risk Deep Dive**
- Radar/spider chart: 4-category risk breakdown
- Trend lines: how each risk factor has moved over time
- Comparison: selected business vs industry average across all 4 categories
- Table: detailed sub-score breakdown with explanations

**Page 4: Tariff & Supply Chain Exposure**
- Treemap: import dependency by industry sector
- Bar chart: top exposed industries to China/Mexico/Canada tariffs
- Matrix: NAICS code × country exposure heatmap

**Deliverables:**
- [ ] Power BI file: `SBA_Valuation_Dashboard.pbix`
- [ ] Screenshots of each page for README/portfolio
- [ ] Published to Power BI Service (free) for live link

**Time estimate:** 5-6 hours

---

### PHASE 5: Documentation & Polish (Week 5-6, ~4 hrs)

**Goal:** Make this portfolio-grade — the README and project narrative matter as much as the code.

**GitHub repository structure:**
```
sba-valuation-engine/
├── README.md                          # The hero — project narrative + screenshots
├── docs/
│   ├── architecture_diagram.png
│   ├── before_after_comparison.md
│   └── risk_scoring_methodology.md
├── excel/
│   └── Metro_Mechanical_Manual_Valuation.xlsx
├── etl/
│   ├── ingest_fred.py
│   ├── ingest_sba.sql
│   └── transform_staging.sql
├── scoring/
│   ├── risk_scorer.py
│   ├── scoring_config.yaml
│   └── tests/
│       └── test_risk_scorer.py
├── sql/
│   ├── schema_creation.sql
│   ├── dimension_tables.sql
│   └── fact_tables.sql
├── dashboard/
│   ├── SBA_Valuation_Dashboard.pbix
│   └── screenshots/
└── requirements.txt
```

**README sections:**
1. Project overview (the before/after story)
2. Business context (why SBA valuation matters)
3. Architecture diagram
4. Data sources and methodology
5. Screenshots (Excel before → Dashboard after)
6. How to run locally
7. Key findings from the SBA data analysis
8. Future enhancements (ML-based scoring, real-time API, etc.)

**Deliverables:**
- [ ] Complete GitHub repo with clean commit history
- [ ] README with before/after screenshots
- [ ] Risk scoring methodology doc
- [ ] Portfolio site project page (once site is updated)

**Time estimate:** 3-4 hours

---

## 6. Total time budget

| Phase | Hours | Cumulative |
|---|---|---|
| Phase 1: Excel workbook | 10-12 | 10-12 |
| Phase 2: Azure + data ingestion | 7-8 | 17-20 |
| Phase 3: Risk scoring engine | 7-8 | 24-28 |
| Phase 4: Power BI dashboard | 5-6 | 29-34 |
| Phase 5: Documentation | 3-4 | 32-38 |
| **Total** | **32-38 hrs** | ~6 weeks @ 6 hrs/wk |

**Buffer:** Built-in flexibility. If Phase 2 takes longer (Azure setup issues), Phase 5 can be compressed. If things go smoothly, use extra time to add ML-based default prediction as a bonus feature.

---

## 7. Risk mitigation

| Risk | Mitigation |
|---|---|
| Azure free tier limits hit | Monitor usage weekly; SQL free tier gives 100K vCore-sec which is ample for this scale |
| SBA data too large to process | Filter to 2015-present and top 20 NAICS codes for MVP |
| Power BI publishing issues | Power BI Desktop works offline; screenshots sufficient for portfolio |
| Scope creep | Each phase has a clear deliverable checklist — ship each one before starting the next |
| Time squeeze from job search | Phase 1 (Excel) is the minimum viable portfolio piece on its own |

---

## 8. Presentation talking points

When discussing this project in interviews or with Ace at Value Buddy:

1. **"I started with the finance, not the engineering."** The Excel workbook proves you understand valuation methodology. The automation proves you can scale it.

2. **"The risk scoring framework is quantitative and reproducible."** Unlike manual assessments that vary by analyst, this produces consistent scores grounded in real SBA lending data.

3. **"I used real government data — 1.5 million loan records."** This isn't a toy dataset. The default rate analysis and geographic trends come from actual SBA lending history.

4. **"The before-and-after story shows ROI."** Manual valuation: 2-4 hours per business. Automated: seconds. Same methodology, dramatically different throughput.

5. **"I designed for extension."** The scoring framework accepts new data sources and categories. Adding an ML layer on top of the rule-based scoring is a natural next step.
