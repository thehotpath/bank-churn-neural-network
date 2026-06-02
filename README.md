# Bank Customer Churn Prediction — Neural Networks 🏦

A deep learning project that predicts which bank customers are likely to **churn (exit)**
using feed-forward neural networks, with a focus on **recall** so the bank can catch
at-risk customers before they leave. Built on the classic 10,000-customer bank churn dataset.

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

## 📖 Problem & Objective

Customer attrition is expensive — retaining an existing customer costs far less than
acquiring a new one. The goal is to build a neural network that flags customers with a high
probability of leaving, so the bank can target them with retention efforts.

Because only ~20% of customers churn, **recall on the churn class is the priority metric**:
missing a customer who is about to leave (a false negative) is more costly than a false alarm.

## 🗂️ Dataset

`data/bank-1.csv` — **10,000 customers, 14 columns**. Target: `Exited` (1 = churned).

| Feature | Description |
|---------|-------------|
| CreditScore, Age, Tenure, Balance, EstimatedSalary | Numeric customer attributes |
| Geography, Gender | Categorical attributes |
| NumOfProducts, HasCrCard, IsActiveMember | Product & engagement flags |
| RowNumber, CustomerId, Surname | Identifiers (dropped before modeling) |
| **Exited** | **Target** — 1 if the customer left the bank |

The dataset is included in this repo under `data/` for reproducibility.

## 🔬 Approach

1. **EDA** — univariate and bivariate analysis of customer attributes vs. churn.
2. **Preprocessing** — drop identifiers, one-hot encode categoricals, train/validation/test
   split, and feature normalization.
3. **Modeling** — six feed-forward neural networks compared:
   - NN with **SGD** optimizer
   - NN with **Adam** optimizer
   - NN with **Adam + Dropout**
   - NN with **SMOTE-balanced** data + SGD
   - NN with **SMOTE-balanced** data + Adam
   - NN with **SMOTE-balanced** data + Adam + Dropout
4. **Selection** — models compared on recall for the churn class; the SMOTE-balanced
   network was chosen because it substantially improves the bank's ability to *catch*
   churners.

Full code, outputs, and all charts are in
[`notebook/Bustos_INN_Learner_Notebook_Full_code.html`](notebook/Bustos_INN_Learner_Notebook_Full_code.html)
(open in a browser, or view via [nbviewer](https://nbviewer.org/)).

## 📊 Key Findings

### Churn is imbalanced (~20%)

<img src="assets/charts/chart_16.png" width="300" alt="Target distribution">

79.6% of customers stayed and only 20.4% churned — which is exactly why **SMOTE** was used
to balance the training data and why **recall**, not raw accuracy, is the headline metric.

### Numeric features are nearly uncorrelated

![Correlation heatmap](assets/charts/chart_23.png)

CreditScore, Age, Tenure, Balance, and EstimatedSalary show near-zero linear correlation
with each other — no redundancy to remove, and no single numeric feature dominates.

### Final model — catches ~74% of churners

<img src="assets/charts/chart_45.png" width="460" alt="Final confusion matrix">

On the 2,000-customer test set, the final SMOTE-balanced network correctly identifies
**301 of 407 actual churners (~74% recall)**, missing only 106. The trade-off is more false
positives (476) — acceptable here, since flagging a loyal customer for a retention offer is
far cheaper than losing one who was about to leave.

> A full gallery of all 45 charts (EDA, training curves, and every model's confusion matrix)
> is in [`assets/charts/`](assets/charts/).

## 💡 Business Recommendations

- **Target retention** at customers the model flags as high-risk with personalized offers
  and loyalty programs.
- **Age & tenure:** offer financial-planning products to older customers and strengthen
  onboarding for newer ones.
- **Zero-balance / inactive accounts:** incentivize usage to re-engage likely-inactive
  customers.
- **Boost active membership:** promote additional products (cards, loans, savings) to
  deepen engagement.
- **Geographic strategy:** investigate regions with higher churn for localized issues.

## 📁 Repository Structure

```
bank-churn-neural-network/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   └── bank-1.csv                              # 10,000-customer dataset
├── notebook/
│   └── Bustos_INN_Learner_Notebook_Full_code.html   # full notebook + outputs
└── assets/
    └── charts/                                 # all 45 charts (chart_01..45.png)
```

## 🚀 Reproduce

```bash
pip install -r requirements.txt
# Open the notebook HTML in a browser to read the full analysis,
# or re-run from your own .ipynb against data/bank-1.csv
```

## 📄 License

Released under the MIT License — see [`LICENSE`](LICENSE).

## 🙏 Acknowledgements

Introduction to Neural Networks project. Dataset: the widely used bank customer churn
modeling dataset (`Churn_Modelling`), included here as `bank-1.csv`.
