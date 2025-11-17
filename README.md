# 📘 Claims Analysis – HHA 507 / Claims Analytics Project

This repository contains the full analytical workflow for the Claims Analysis Assignment, including data loading, cleaning, merging, exploratory analysis, and visualization. All analysis was performed in Python within a Jupyter/Colab-style notebook.

## 🗂 Repository Structure

```
claims-analysis/
│
├── notebooks/
│   └── claims_analysis.ipynb     # Main analysis notebook
│
├── data/
│   ├── STONYBRK_20240531_HEADER.csv
│   ├── STONYBRK_20240531_LINE.csv
│   └── STONYBRK_20240531_CODE.csv
│
└── README.md                     # Project documentation
```

## 📄 Assignment Overview

The objective of this assignment was to analyze a multi-file claims dataset consisting of:

- **HEADER file** – claim-level details
- **LINE file** – service line details
- **CODE file** – ICD-10 diagnosis codes

The project required:

1. Loading all three datasets
2. Exploring variables and data structure
3. Cleaning and converting date fields
4. Merging into a unified claims dataset
5. Performing descriptive analytics, including:
   - Date ranges
   - Average lines per claim
   - Average diagnoses per claim
   - Top billing providers
   - Payer distribution
   - Top diagnoses
   - Top procedure codes
   - High-complexity claims (≥5 service lines)
   - Payer-level financial analysis
   - CPT 99291 diagnosis association analysis
6. Visualizations for key metrics
7. Markdown explanations describing each step of analysis

All requirements were implemented in `claims_analysis.ipynb`.

## 🛠 Technologies Used

- **Python 3.12**
- **Pandas** – data manipulation
- **NumPy** – numerical operations
- **Matplotlib / Seaborn** – charts and visuals
- **Jupyter/VS Code Notebook** – analysis environment

A virtual environment (`.venv/`) was used to ensure dependency isolation.

## 📊 Key Analyses Included

### ✔ Merge of HEADER + LINE + CODE using left joins
Creates a unified table of 1896 rows × 76 columns.

### ✔ Claim complexity
- Average service lines/claim: ~1.34
- Average diagnosis codes/claim: ~3.96

### ✔ Billing provider analysis
- Top NPIs and top provider groups by claim count
- Bar chart visualization

### ✔ Payer distribution
- Value counts & proportions
- Bar chart + Pie chart visualization

### ✔ Top ICD-10 diagnosis codes
- Counts and bar chart

### ✔ Top HCPCS/CPT codes
- Counts and bar chart

### ✔ High-complexity claims (≥5 service lines)
Table showing:
- Number of lines
- Total charges
- Billing provider

### ✔ CPT 99291 diagnostic profile
- Filters all claims billed under 99291
- Analyzes associated ICD-10 codes
- Visualized with a bar chart

### ✔ Payer financial analysis
For each payer:
- Total charges
- Average charges per claim
- Number of claims

Bar chart of total charges is included.

## 🧾 Final Summary of Insights

The dataset reflects a population with high utilization of Medicare, significant representation of chronic and acute illness (respiratory failure, hypertension, hyperlipidemia), and substantial charge variation across payers and procedure types. Critical care services (99291) correlate strongly with severe respiratory, neurological, and metabolic diagnoses.

## 🚀 How to Run

1. **Clone the repo**

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt   # if included
   ```

3. **Open the notebook:**
   ```bash
   code notebooks/claims_analysis.ipynb   # VS Code
   ```
   or Open in Jupyter/Colab.

## 📬 Questions

For any issues running the notebook or replicating the analysis, check that:

- Your `data/` folder contains the required CSVs
- Your Python environment has Pandas, NumPy, Matplotlib, Seaborn installed
- The notebook kernel is set to the `.venv` environment