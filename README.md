# Cancer Drug Response (Real Data Model) 
Here is a **clean, polished, GitHub-ready README.md** for your AFATINIB drug-response project — structured, professional, and impressive for recruiters, labs, and collaborators.
You can directly paste this into your repo as **README.md**.

---

# 🧬 AFATINIB Drug Response Prediction

### *Machine Learning Pipeline Using CCLE + GDSC Real-World Cancer Cell Line Data*

---

## 📌 Overview

This project builds a **machine learning pipeline** to predict **Afatinib (EGFR/ERBB inhibitor)** drug response (IC50) using **real multi-omics data** from cancer cell lines.

Unlike synthetic experiments, this pipeline operates on **real CCLE expression**, **GDSC drug sensitivity**, **DepMap hotspot mutations**, and **Hallmark ssGSEA pathways** — creating a compact, biologically informed feature matrix for predictive modeling.

This project demonstrates how **multi-omics + ML** can support precision oncology by estimating how sensitive a tumour model may be to Afatinib.

---

## 🎯 Objective

Predict **IC50 response to Afatinib** based on:

* Gene expression (RNA-seq; filtered + log-normalized)
* Hallmark pathway activity (ssGSEA)
* Hotspot mutation profile
* AFATINIB-relevant pathway genes (EGFR/ERBB–MAPK–PI3K signaling)

---

## 📁 Dataset Sources

| Data Type                | Source                   | Files Used                               |
| ------------------------ | ------------------------ | ---------------------------------------- |
| Gene Expression          | CCLE                     | `ccle_expression.csv`                    |
| Drug Response            | GDSC                     | `sanger_dose_response.csv`               |
| Metadata (model mapping) | DepMap                   | `model_metadata.csv`                     |
| Hotspot Mutations        | DepMap                   | `OmicsSomaticMutationsMatrixHotspot.csv` |
| ssGSEA Gene Sets         | GSEApy (MSigDB Hallmark) | pulled automatically                     |

---

## 🔬 ML Pipeline (Step-by-Step)

### **1. Expression Processing**

* Keep **protein-coding-like genes** only
* Remove low-expression genes
* Log₂ transform (stabilizes variance)
* 30k → 500 selected genes (Spearman correlation–based)

### **2. Pathway Features (Hallmark ssGSEA)**

* Keep only genes present in Hallmark sets
* Runs **single-sample GSEA (ssGSEA)**
* Produces **50 pathway scores per sample**

### **3. Mutation Data (DepMap Hotspot)**

* Collapse duplicate sequencing runs
* Produce **537 binary mutation indicators**

### **4. Merge Features**

Final matrix:

```
682 samples × 1087 features
```

### **5. Models Used**

* **XGBoost Regressor**
* **LightGBM Regressor**
* **Ensemble prediction** (mean of both)

---

## 📊 Results

### **Final Model Performance (AFATINIB)**

| Metric                   | Score     |
| ------------------------ | --------- |
| **R²**                   | **0.243** |
| **RMSE**                 | **1.277** |
| **Spearman Correlation** | **0.472** |

---

## 📈 Key Visualizations

### ✔️ **Predicted vs Actual IC50**

Shows moderate predictive power and correct directional trend.

👉 `results/actual_vs_predicted.png`

---

### ✔️ **Top 20 XGBoost Feature Importances**

Highlights genes, mutations, and pathways most predictive of Afatinib response.

👉 `results/feature_importance_top20.png`

---

### ✔️ **Residuals Plot**

Evaluates error spread and model calibration.

👉 `results/residuals_plot.png`

---

## 🧠 Biological Insights

### **Most influential predictors included:**

* EGFR/ERBB pathway activation
* Mutations in PI3K, MTOR, KRAS
* Hallmark pathways like Myc Targets, E2F Targets, PI3K/AKT/MTOR signaling
* High-variance expression markers associated with proliferation

These align with **Afatinib’s mechanism**, supporting biological plausibility.

---

## 🔍 Interpretation & Discussion

### **Strengths**

* Uses **real multi-omics data**
* Integrates **RNA-seq + mutations + pathways**
* Keeps model **interpretable** via feature importances
* Efficient on limited dataset (682 cell lines)

### **Limitations**

* No copy-number variation (CNV) used (large 400 MB file)
* IC50 values vary across laboratories
* No hyperparameter optimization (can be improved)
* Afatinib response is complex → not fully captured by linear genomic features

### **Potential Upgrades**

* Add **CNA** & **CRISPR gene dependency**
* Apply **ElasticNet**, **TabNet**, or **AutoGluon**
* Perform **SHAP analysis** to get gene-level explanations
* Multi-drug prediction (train model across all drugs)

---

## 🚀 How to Run This Project

```bash
# clone repo
git clone https://github.com/TaranKhan/AFATINIB-DRUG-RESPONSE.git
cd AFATINIB-DRUG-RESPONSE

# create environment
conda create -n drugresp python=3.10
conda activate drugresp

# install dependencies
pip install -r requirements.txt

# run notebook
jupyter notebook notebooks/02_real_data_drug_response.ipynb
```

---

## 📚 Technologies Used

* Python
* Pandas / NumPy
* XGBoost / LightGBM
* GSEApy
* Scikit-learn
* Seaborn / Matplotlib

---

## 🤝 Contributions

Feel free to open issues or submit pull requests if you'd like to extend the pipeline or apply it to other drugs.


Please **star the repo** — it helps more people discover open-source ML bioinformatics tools.

