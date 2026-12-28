# Bitcoin AML Transaction Risk Scoring & Network Analysis

An end-to-end financial forensics and risk-scoring pipeline built on the **Elliptic Bitcoin Dataset** (203,769 transactions and 234,355 payment flows across 49 time steps). This project combines graph network visualization with a leakage-free weighted composite risk-scoring methodology to identify and prioritize potentially illicit Bitcoin transactions.

**[Explore the Interactive Bitcoin Transaction Network](https://<your-username>.github.io/bitcoin-aml-risk-scoring/)**

## Key Features
- **Transaction Graph Exploration:** Built an interactive directed transaction network using `pyvis` to visualize fund flows between licit, illicit, and unknown entities.
- **Composite Risk Scoring:** Designed a weighted risk-scoring pipeline to flag anomalous transaction behavior and rank high-risk nodes for investigation.
- **Leakage-Free Validation:** Evaluated illicit-transaction detection using strict label separation—ensuring known illicit labels do not leak into evaluation data—and respected temporal splits to reflect real-world monitoring.
- **Interactive & Visual Outputs:** Exported interactive HTML network graphs and distribution charts for non-technical stakeholders.

## Dataset
This project uses the [Elliptic Data Set](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set) on Kaggle:
- **Nodes:** 203,769 transactions (`class 1`: 4,545 illicit / ~2%, `class 2`: 42,019 licit / ~21%, `unknown`: 157,205 / ~77%).
- **Edges:** 234,355 directed Bitcoin payment flows.
- **Features:** 166 anonymized node features (94 local transaction features and 72 aggregated one-hop neighbor features) across 49 time steps.

> *Note: Raw CSV files are excluded from this repository. Download them from Kaggle and place them in `data/` before running the notebooks.*

## Tech Stack
- **Language:** Python
- **Data & Modeling:** `pandas`, `numpy`, `scikit-learn`
- **Visualization:** `pyvis` (interactive network graphs), `plotly`

## Repository Structure
- `notebooks/` — Step-by-step EDA, risk-scoring pipeline, and network graph generation.
- `outputs/` — Exported interactive HTML graph and visual snapshots.
- `requirements.txt` — Python dependencies.

## Methodology Highlights
1. **Data Cleaning & Class Mapping:** Mapped transaction IDs, features, and class labels while filtering unknown nodes appropriately for supervised validation.
2. **Risk Score Construction:** Combined normalized transaction and structural signals into a weighted composite risk score to surface high-priority nodes.
3. **Validation Without Leakage:** Separated train/test and evaluation workflows to prevent known target labels from inflating detection metrics.
4. **Network Visualization:** Rendered color-coded ego/sub-network views with `pyvis` so analysts can inspect upstream and downstream hops around flagged transactions.

## How to Run Locally
```bash
git clone [https://github.com/](https://github.com/)<your-username>/bitcoin-aml-risk-scoring.git
cd bitcoin-aml-risk-scoring
pip install -r requirements.txt
