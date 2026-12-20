
# 🧬 Pancreatic Cancer Survival Prediction Tool

![Shiny app screenshot](./assets/app_screenshot.png)

This Shiny application provides **personalized survival predictions** for pancreatic cancer patients based on tumor gene expression data. The tool integrates random survival forest–based feature selection with a **CoxBoost survival model**, offering interpretability and clinical relevance for precision oncology.

Built using high-throughput GEO datasets, the app enables users to explore survival-associated expression trends, inspect model diagnostics, and predict patient-specific survival curves interactively.

---

## 🚀 Features

- 📊 **Exploratory Data Analysis (EDA)**
  - PCA plots, gene heatmaps, and volcano plots for survival-associated expression
  - Dynamic visualisation of group-level gene trends

- 🧠 **Model Training & Evaluation**
  - Feature selection via **Random Survival Forests (RSF)**
  - Hyperparameter-tuned **CoxBoost** survival model
  - Performance metrics: C-index, Integrated Brier Score (IBS), ROC curves

- 🔮 **Patient-Specific Risk Prediction**
  Upload a `.csv` file of expression values to generate:
  - Risk Score (linear predictor)
  - Predicted Survival Curve
  - Risk Group (High/Low)
  - Estimated Median Survival
  - Top Contributing Genes
  - Risk Percentile Visualization
  - Gene Expression Radar Chart

---

## 📈 Results

On the held-out test set, the final CoxBoost model achieved:

- **C-index: 0.722** — the probability that, for a randomly chosen pair of patients, the model ranks the patient who experiences the event first as higher risk; 0.5 is chance and 1.0 is perfect discrimination.
- **Brier score: 0.144** — the integrated Brier score measures the squared difference between predicted survival probabilities and observed outcomes over time; lower values indicate better calibration and accuracy.
- **AUC: 0.859** (95% CI: 0.657–1) — the area under the ROC curve for 12-month mortality prediction, measuring how well the model separates patients who died within 12 months from those who did not; 0.5 is chance and 1.0 is perfect discrimination.

![Kaplan-Meier survival curves by predicted risk group](./assets/km_survival_plot.png)

*Kaplan-Meier survival curves for the predicted high-risk and low-risk groups (log-rank p = 0.047).*

---

## 📁 Project Structure

```
.
├── app.R                       # Main Shiny app launcher and model loader
├── environment_image.RData    # Generated on first run; cached environment and CoxBoost model
├── assets/                    # Screenshots and image assets
├── GEO_data/                  # Auto-downloaded and cached GEO datasets
├── patient_data/              # Demo CSV files for patient input
└── src/
    ├── eda.R                  # Exploratory data analysis
    ├── global.R               # Load libraries and define global variables
    ├── load_data.R            # GEO data loading & preprocessing
    ├── model.R                # Model building using CoxBoost
    ├── server/                # Shiny server logic and helpers
    └── ui/                    # Modular Shiny UI components
```

---

## 📥 Input Format

To generate a prediction, upload a `.csv` file with two columns:

```csv
gene_id,expression
7896736,3.3944
1234567,2.9102
...
```

- `gene_id`: Unique gene identifier (must match those used in the model)
- `expression`: Normalized expression value  
- **Note**: Any extra columns beyond the first two will be ignored.

---

## ⚙️ Installation & Usage

1. Clone the repository:

```bash
git clone https://github.com/BobDylanSamsung/pancreatic-cancer-survival.git
cd pancreatic-cancer-survival
```

2. Install required R packages:

```r
install.packages(c(
  "caret", "CoxBoost", "dplyr", "DT", "future", "fmsb", "GEOquery", "ggplot2",
  "ggfortify", "glmnet", "ggrepel", "Hmisc", "knitr", "limma", "pheatmap",
  "promises", "randomForestSRC", "pec", "pROC", "prodlim", "RColorBrewer",
  "riskRegression", "rms", "reshape2", "shiny", "shinycssloaders",
  "shinydashboard", "survival", "survminer", "tidyverse", "timeROC", "fresh"
))
```

3. Run the app locally:

```r
shiny::runApp()
```

- On first run, the app:
  - Downloads GEO data (`GSE28735`, `GSE62452`)
  - Runs EDA, feature selection, and model training
  - Generates `environment_image.RData` on first run and caches the trained model there for faster future launches

---

## 🧪 Model Details

- **Model**: CoxBoost (Boosted Cox Proportional Hazards)
- **Feature Selection**: Random Survival Forests (Minimal Depth)
- **Hyperparameter Tuning**: Performed offline and fixed in pipeline
- **Validation**: Train/validation/test split with external holdout
- **Metrics**: C-index, Integrated Brier Score (IBS), ROC/AUC

---

## 📊 Datasets Used

- [GSE28735](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE28735) – Paired tumor and non-tumor samples
- [GSE62452](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE62452) – Pancreatic ductal adenocarcinoma samples

> These datasets are downloaded and cached on first run using the `GEOquery` package.

---

## 🖥️ App Structure

The app consists of 4 main tabs:

1. **Home** – Overview of the project and team
2. **EDA** – Visual exploration of expression patterns and survival-linked features
3. **Model** – Summary of model performance metrics, feature importance, and evaluation plots
4. **Predict** – Upload new patient data to obtain personalized survival predictions

---

## 👥 Contributors

This application was developed by the **BIOMED 8** team:

- **Dylan**: Mathematics and Computer Science — Led technical development: modelling pipeline, feature selection and Shiny app architecture
- **Howard**: Data Science
- **Shuhan**: Data Science
- **Cherry**: Finance and Data Science
- **Ashley**: Data Science
- **Zhantao**: Data Science and Financial Mathematics

---

## 🧪 Notes

- The app is currently designed for **local use only**.
- For external deployment (e.g., [shinyapps.io](https://shinyapps.io), Docker), additional configuration is required.
- Predictions are illustrative only and not intended for clinical use without validation.

---
