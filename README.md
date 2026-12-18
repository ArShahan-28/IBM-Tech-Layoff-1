# Global Technology Layoffs Analytics (2020–2025)

An end-to-end academic Data Analytics project analyzing global technology sector layoffs across **2020–2025**. It combines validated data preparation, Exploratory Data Analysis (EDA), inferential statistical testing, company-clustered regression modeling, and an interactive 6-tab **Streamlit** dashboard built with **Plotly**, **SciPy**, and **Statsmodels**.

> **Data Transparency Note**: The `813` records in `data/layoffs_clean.csv` (`2020–2025`) are synthetically modeled for academic analysis after excluding `87` records with `Age_Group = "Not Disclosed"` or `Company_Financial_Status = "Unknown"` from the initial `900`-row dataset. All patterns, tests, and regression estimates represent modeled associations rather than causal real-world claims.

---

## Project Overview & Key Findings

- **Scope**: `813` layoff events across `486` unique companies (`2020–2025`), totaling `1,372,880` employees laid off (`0` missing values, `0` duplicates).
- **Layoff Severity**: Median `15.32%` (IQR `9.61%–25.81%`), Mean `19.44%`, Mode `8.32%`, with `Employees_Laid_Off` heavily right-skewed (`8` to `31,376`; top 10% of events account for `59.56%` of total layoffs).
- **Peak & Shifting Drivers**: `2023` is the peak year (`240` records, `449,520` laid off). `Cost Cutting` is the top overall reason (`20.8%`), while `Automation / AI Adoption` climbs to `39.4%` of layoffs in `2025`.
- **Scale vs. Severity**: `Startups` take steeper median proportional cuts (`30.65%`) than `Mid-size` (`15.61%`) and `Large Enterprise` (`8.69%`) firms (Kruskal-Wallis $H = 421.27$, $p = 3.33 \times 10^{-92}$, $\epsilon^2 = 0.5176$), while large enterprises drive total headcount volume.
- **Financial Health Impact**: `Financially Unstable` (`19.92%`) and `Loss-making` (`18.96%`) companies cut significantly higher median percentages than `Profitable` (`10.78%`) firms ($H = 104.25$, $p = 1.22 \times 10^{-21}$).

---

## Features

### Interactive Streamlit Dashboard (`dashboard/app.py`)
- **Global Sidebar Filters**: Dynamically slice the entire dashboard by `Year`, `Country`, `Industry`, `Company Size`, and `Financial Status`.
- **Live KPI Summary Row**: Displays `Total Laid Off` (with YoY delta), `Records` (with average per event), `Unique Companies`, `Median Layoff %`, and `Weighted Layoff %`.
- **6 Interactive Analysis Tabs**:
  1. **Overview**: Yearly layoff volume vs. median layoff % combo chart, geographic choropleth map by country, and industry headcount ranking.
  2. **Why (Drivers)**: Primary layoff reasons ranked by impact, interactive annual reason share (`%`) breakdown, and `Reason × Financial Status` heatmap.
  3. **Who (Depts & Roles)**: Tagged department impact, top 15 affected job roles, age group distribution (`18–25` to `Above 55`), and `Department × Age Group` heatmap.
  4. **Companies**: Top 15 affected companies, median layoff % by company size tier, log-scale workforce vs. layoff % bubble chart, and a searchable/filterable record table.
  5. **Insights & Prevention**: Mitigation strategy impact/frequency chart, `Reason × Potential Mitigation` heatmap, and 6 live data-backed finding cards (`Peak Annual Layoffs`, `Country Share`, `Industry Total`, `Top Driver`, `Top 10% Event Share`, `Most Recommended Mitigation`).
  6. **Statistical Analysis**: Live `Mean`, `Median`, `Mode`, `Std Dev`, `IQR`, and `Skewness` metrics, full numeric/quantile table, categorical modes, Spearman rank correlation heatmap, Kruskal-Wallis + Holm-adjusted Mann-Whitney tests, Chi-Square + Cramér's V, and company-clustered logit regression (`R² = 0.561`).

### Supporting Analysis, Reports & Static Web Export
- **EDA Notebook (`notebooks/eda.ipynb`)** & **Charts (`reports/charts/`)**: 16 static PNG visualizations plus an interactive Sankey diagram (`17_sankey_industry_reason_mitigation.html`).
- **Static Web Dashboard (`public/index.html`)**: Standalone Plotly.js version reading pre-built JSON chunks and regression results from `public/data/`.
- **Automated Scripts (`scripts/`)**: Reproducible scripts for dataset validation (`phase1_prepare.py`), notebook generation (`generate_eda_notebook.py`), statistical reporting (`phase5_stats.py` → `reports/analysis.md`), and JSON export (`build_web_data.py`).

---

## Project Structure

```text
├── dashboard/
│   └── app.py                       # 6-tab interactive Streamlit dashboard
├── data/
│   └── layoffs_clean.csv            # Validated dataset (813 rows × 18 columns)
├── notebooks/
│   └── eda.ipynb                    # Exploratory Data Analysis notebook
├── public/
│   ├── index.html                   # Static 6-tab Plotly.js web dashboard
│   └── data/                        # Chunked JSON files (part_0..4.json) & regression.json
├── reports/
│   ├── data_quality_note.md         # Validation checks & data caveats
│   ├── analysis.md                  # Full statistical & regression report
│   └── charts/                      # 16 PNG charts + 17_sankey_industry_reason_mitigation.html
├── scripts/
│   ├── phase1_prepare.py            # Dataset validation & data quality note generator
│   ├── generate_eda_notebook.py     # Reproducible generator for notebooks/eda.ipynb
│   ├── phase5_stats.py              # Statistical tests & regression report generator
│   └── build_web_data.py            # Exports JSON payloads to public/data/
├── .gitignore
├── plan.md                          # Project execution plan
├── README.md
└── requirements.txt                 # Python dependencies
```

---

## How to Run with Streamlit

### Prerequisites
- **Python 3.11+**

### 1. Install Dependencies
**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Launch the Dashboard
**Windows (PowerShell):**
```powershell
.venv\Scripts\python.exe -m streamlit run dashboard/app.py
```

**macOS / Linux:**
```bash
python -m streamlit run dashboard/app.py
```

Open **http://localhost:8501** in your browser to explore the dashboard.

### 3. (Optional) Re-run Analysis Scripts
```bash
python scripts/phase1_prepare.py
python scripts/phase5_stats.py
python scripts/build_web_data.py
```
