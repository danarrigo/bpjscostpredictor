# 🏥 BPJS Health - High-Cost Hospitalization Prediction using Machine Learning

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange.svg)](https://scikit-learn.org/)
[![pandas](https://img.shields.io/badge/pandas-2.0%2B-150458.svg)](https://pandas.pydata.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📌 Business Overview & Problem Statement

High-cost patients account for a disproportionately large share of national healthcare expenditures. In universal healthcare systems such as **BPJS Kesehatan (Indonesia)**, early identification of high-risk patients can enable targeted primary care interventions, reduce emergency hospital admissions, and optimize healthcare budget allocation.

This project builds an end-to-end Machine Learning pipeline using BPJS Health national sample data to predict whether a participant will become a **high-cost patient** ($\ge 90^{\text{th}}$ percentile of hospital & non-capitation spending) based on baseline demographic attributes.

---

## 📊 Dataset Architecture

The project utilizes BPJS Health sample datasets:

- **`2015202401_kepesertaan.dta`**: Participant demographic records (Age, Sex, Marital Status, Segment).
- **`202402_fktpkapitasi.dta`**: Primary care facility visits (FKTP).
- **`202403_fkrtl.dta`**: Secondary/Tertiary hospital care visits & costs (FKRTL).
- **`202404_nonkapitasi.dta`**: Non-capitation healthcare service costs.
- **`202405_diagnosissekunder.dta`**: Secondary comorbidity diagnoses.

---

## 💡 Key Findings & Insights

1. **Cost Skewness**: Healthcare spending is heavily right-skewed; top 10% high-cost patients account for a major fraction of total hospital expenditures.
2. **Key Demographic Predictors**: Participant **Age** and **Marital Status (`PSTV06`)** emerge as primary indicators predicting high-cost healthcare utilization.

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Jupyter Notebook / VS Code

### Installation & Setup

1. **Clone the Repository**:

   ```bash
   git clone https://github.com/your-username/bpjs-high-cost-patient-prediction.git
   cd bpjs-high-cost-patient-prediction
   ```

2. **Create and Activate Virtual Environment**:

   ```bash
   python -m venv .venv
   # On Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # On Linux/macOS:
   source .venv/bin/activate
   ```

3. **Install Dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

4. **Run Analysis Notebook**:
   Launch Jupyter Notebook and open [`analysis.ipynb`](analysis.ipynb).

---

## 📁 Repository Structure

```text
├── analysis.ipynb             # Main Data Science & Machine Learning Notebook
├── requirements.txt           # Python dependencies
├── .gitignore                 # Excludes large .dta/.csv datasets and .venv
└── README.md                  # Project documentation & summary
```

---

## 👤 Author

- **Daniel Arrigo Manurung**
- Data Science Project for Healthcare Analytics
