# SYNARA
### Intelligent Data Integration & Analytics Platform

**Transforming fragmented government data into reliable, connected intelligence.**

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-blue?logo=python" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" />
  <img src="https://img.shields.io/badge/DuckDB-Analytics-yellow?logo=duckdb" />
  <img src="https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Data%20Source-data.gov.in-green" />
</p>

---

## 01. Introduction

**SYNARA** is a machine-learning-driven data integration and intelligence platform designed to standardise, validate, and connect fragmented government datasets.

Government data published across different ministries often suffers from inconsistent naming conventions, incompatible reporting periods, missing values, duplicate records, and the absence of common identifiers.

SYNARA addresses these challenges through an end-to-end data engineering and machine learning pipeline that transforms heterogeneous government datasets into structured, validated, and analytically meaningful information.

The platform focuses on six South Indian regions:

- Tamil Nadu
- Karnataka
- Kerala
- Andhra Pradesh
- Telangana
- Puducherry

Its primary application is an interactive **Electric Vehicle (EV) Infrastructure Coverage Explorer**, enabling comparative analysis of charging infrastructure and registered electric vehicle statistics using official government datasets.

**The central idea:** Build a transparent, reproducible, and statistically defensible data integration system without compromising data integrity.

## 02. Core Capabilities

### Data Engineering & Standardisation
- Automated ingestion of official government datasets.
- Four-layer DuckDB architecture: Raw, Staging, Clean, and Metadata.
- Data type conversion and normalisation.
- Duplicate detection and removal.
- Postal code and geographical coordinate validation.
- Dataset reconciliation and provenance tracking.

### Machine Learning-Based Entity Resolution

A hybrid district-matching engine designed to identify inconsistent geographical names across government ministries.

**Matching approaches:**
- Exact Normalised String Matching.
- Character N-gram TF-IDF with Cosine Similarity.
- RapidFuzz Token Sort Ratio.
- Logistic Regression-based classification.

**Advanced feature engineering:**
- Levenshtein similarity.
- Token-sort similarity.
- Partial string similarity.
- Consonant skeleton similarity.
- First-character matching.
- Character-length difference.

**Confidence-based classification:**

| Confidence | Decision |
|---|---|
| ≥ 0.85 | Automatic Linking |
| 0.50–0.85 | Manual Review |
| < 0.50 | Unresolved |

Strict state-level blocking prevents false matches across different states.

### Interactive Entity Resolution Studio
- Top-five matching candidates.
- Similarity evidence for individual candidates.
- Configurable matching thresholds.
- Human-in-the-loop review.
- Batch CSV matching.
- Exportable matching results.
- Separate correction and evaluation workflows.

### Data Integration & Relationship Graph
- Cross-ministry dataset integration.
- State and district grain enforcement.
- Validated multi-table joins.
- Prevention of duplicate expansion.
- NetworkX-based dataset relationship graph.

### EV Infrastructure Intelligence
- Comparative exploration of PCS 2024 and OMC 2025 charging infrastructure.
- State-level electric vehicle registration analytics.
- Highway and expressway corridor statistics.
- Interactive charts and geographical exploration.
- Explicit reporting-date and dataset-definition warnings.

### Data Quality & Statistical Evaluation
- Dataset completeness analysis.
- Missing-value analytics.
- Transformation-level row reconciliation.
- Suspected anomaly reporting.
- Minimum 30-label evaluation guardrail.
- Precision, recall, and accuracy evaluation.
- Wilson 95% confidence intervals.

---

## 03. Technology Stack

| Layer | Technologies |
|---|---|
| Programming | Python |
| Backend | FastAPI |
| Database | DuckDB |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Entity Resolution | RapidFuzz, TF-IDF, Unidecode |
| Graph Analytics | NetworkX |
| Frontend | HTML, CSS, JavaScript |
| UI Framework | Tailwind CSS |
| Visualisation | Plotly, Leaflet |
| Testing | Pytest |
| Data Formats | JSON, CSV |

## 04. System Architecture

SYNARA follows a layered data engineering architecture designed to maintain traceability and data integrity throughout the integration process.

```text
       OFFICIAL GOVERNMENT DATA
              data.gov.in
                   |
                   v
           DATA INGESTION
             fetch_data.py
                   |
                   v
               RAW LAYER
                   |
                   v
             STAGING LAYER
       Type Conversion & Filtering
                   |
                   v
               CLEAN LAYER
      Validation & Normalisation
                   |
          +--------+--------+
          |                 |
          v                 v
   ENTITY RESOLUTION   DATA QUALITY
      resolver.py       VALIDATION
          |                 |
          +--------+--------+
                   |
                   v
          DATA INTEGRATION
              joins.py
                   |
          +--------+--------+
          |                 |
          v                 v
      NETWORKX GRAPH    EV ANALYTICS
                           ev.py
          |                 |
          +--------+--------+
                   |
                   v
               FASTAPI
                api.py
                   |
                   v
          INTERACTIVE DASHBOARD
```

## 05. Official Data Sources

All datasets originate exclusively from the Government of India's Open Government Data platform.

**Source:** [data.gov.in](https://www.data.gov.in/)

| Dataset | Department | Resource ID |
|---|---|---|
| All India Pincode Directory | Department of Posts | `6176ee09-3d56-4a3b-8115-21841576b2f6` |
| MGNREGA Monthly Employment | Ministry of Rural Development | `eeab5eb3-9764-4286-9dc5-dcae8ca47195` |
| MSME Udyam Enterprises | Ministry of MSME | `c06497f2-1b1f-49ff-813c-4ef1e0d45362` |
| Operational Public Charging Stations 2024 | Ministry of Heavy Industries | `1d977457-36e4-4d8b-bb8c-7f5fbca41c1e` |
| OMC Retail Outlet EV Charging Stations 2025 | Ministry of Petroleum & Natural Gas | `3bc8565a-be18-472e-84dd-2436ba45ec77` |
| Registered Electric & Total Vehicles 2023 | MoRTH | `62402127-b649-411a-8280-993d052cb443` |
| Highway & Expressway Corridors 2022 | MoRTH | `93ca4b4c-9f79-43c2-a42e-1311b93ea300` |

Dataset provenance is maintained to support reproducibility and traceability.

## 06. Data Integrity & Analytical Limitations

SYNARA prioritises honest reporting over assumptions.

The following constraints are explicitly handled:

- **Different charging definitions:** PCS 2024 and OMC 2025 represent different administrative measurements and are not combined into a single time series.
- **Reporting date differences:** EV registration and charging infrastructure statistics originate from different reporting periods. Coverage ratios are indicative rather than exact real-time measurements.
- **Missing Telangana data:** Telangana is absent from the supplied 2023 e-Vahan dataset and is reported as unavailable instead of being assigned fabricated values.
- **No station-level GPS coordinates:** The official datasets do not contain individual charging station coordinates. Therefore, SYNARA provides a coverage explorer rather than claiming to offer live station availability or route planning.

## 07. Dashboard Modules

The interactive dashboard provides seven primary screens:

| Module | Functionality |
|---|---|
| Overview | Project summary and key indicators |
| Sources & Cleaning | Dataset provenance and transformation audits |
| Integration & Graph | Validated integration and relationship visualisation |
| Entity Matching | ML-based district matching and manual review |
| EV Coverage Explorer | State-level infrastructure analytics |
| Reports & Release | Data quality reports and release exports |
| Interactive ML Studio | Batch matching, model evaluation, and enhanced analytics |

## 08. Installation & Execution

### Prerequisites
- Python 3.11 or newer.
- Git.
- Internet connection for external dashboard assets and data retrieval.

### Step 1: Clone the repository

```bash
git clone https://github.com/Advaith1101/mlproj5.git
cd mlproj5
```

### Step 2: Create a virtual environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Install dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 4: Configure environment variables

Create a `.env` file from the provided example.

```bash
cp .env.example .env
```

Configure your API key:

```env
OGD_API_KEY=your_api_key_here
```

Never commit API credentials or private environment variables to the repository.

### Step 5: Execute the data pipeline

```bash
python pipeline.py --db data/work/engine.duckdb
```

Execute the integration pipeline:

```bash
python joins.py
```

### Step 6: Run automated tests

```bash
pytest tests/test_core.py -v
```

The documented test suite contains 39 automated unit tests.

### Step 7: Launch the dashboard

```bash
uvicorn api:app --host 127.0.0.1 --port 8000
```

Open the application:

**http://127.0.0.1:8000**

For the enhanced ML Studio workflow, use the additional evaluation step after the required hand-labelled dataset is available:

```bash
python evaluate.py
```

---

## 09. Repository Structure

```text
SYNARA/
│
├── README.md
├── requirements.txt
├── config.py
├── DESIGN.md
│
├── fetch_data.py
├── pipeline.py
├── resolver.py
├── joins.py
├── ev.py
├── reports.py
├── evaluate.py
├── api.py
│
├── frontend/
│   └── index.html
│
├── tests/
│   └── test_core.py
│
├── data/
│   ├── raw/
│   ├── labels/
│   └── work/
│
├── .env.example
└── .gitignore
```

## 10. Testing & Validation

The automated testing framework validates core components of the system.

| Component | Validation |
|---|---|
| Data Processing | Type and plausibility validation |
| Entity Resolution | Matching algorithms and ML features |
| Statistical Evaluation | Minimum sample-size enforcement |
| Confidence Estimation | Wilson score intervals |
| Data Integration | Join-grain validation |
| Data Security | API key sanitisation |
| Data Reconciliation | Summary-to-state arithmetic checks |

**Documented status:** 39 passing unit tests.

## 11. Future Scope

Potential extensions include:

- Expansion to additional Indian states and government datasets.
- Improved district resolution through larger manually labelled datasets.
- Enhanced temporal consistency validation.
- Additional public infrastructure analytics.
- More comprehensive model benchmarking.
- Improved geographical and interactive analytical capabilities.

---

## Project Information

**Project:** SYNARA

**Domain:** Data Engineering | Machine Learning | Open Government Data | EV Analytics

**Academic Programme:** Integrated M.Sc. Theoretical Computer Science

**Geographical Focus:** South India

**Primary Data Source:** Government of India Open Government Data Platform

---

<p align="center">

**SYNARA**

*Connecting fragmented data. Enabling intelligent insights.*

</p>
