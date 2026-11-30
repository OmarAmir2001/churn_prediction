<p align="center">
  <img src="docs/assets/banner.svg" alt="Churn Prediction: will this phone-company customer leave? One project, from a notebook to a tracked model served from Docker" width="100%">
</p>

<p align="center">
  <img alt="Python 3.13" src="https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-data-150458?style=for-the-badge&logo=pandas&logoColor=white">
</p>

<p align="center">
  <b>Practical sections for Machine Learning, 2027 Autumn</b><br>
  One project from start to finish: predicting which customers of a phone company will leave
</p>

<p align="center">
  <a href="#-the-stack">The stack</a> ·
  <a href="#-one-branch-per-section">Sections</a> ·
  <a href="#%EF%B8%8F-run-it">Run it</a> ·
  <a href="https://thunder-crepe-c1e.notion.site/Machine-Learning-2027-Autumn-sections-3f7dd9e47729803f8dfad659c645f0f0">Course page</a>
</p>

> [!NOTE]
> The data is the public [IBM Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) dataset: 7,043 customers of a fictional phone company. This is course work, not a production system.

---

## 🧰 The stack

| | Layer | What we use | What it does here | Since |
| :---: | --- | --- | --- | :---: |
| 📓 | Notebooks | Jupyter · pandas · NumPy · seaborn | Cleaning the data, churn rates by group, feature importance | 1 |

---

## 🌿 One branch per section

Each section continues from the one before it. `master` always holds the latest section, and every section has a tag (`v0.1` … `v0.5`).

| | Branch | Tag | Section |
| :---: | --- | :---: | --- |
| 📊 | [`section-1`](../../tree/section-1) | `v0.1` | Churn project: Data preparation & Feature importance · **you are here** |
| 🧮 | [`section-2`](../../tree/section-2) | `v0.2` | One-hot encoding, Logistic Regression & saving the model |
| 🏗️ | [`section-3`](../../tree/section-3) | `v0.3` | Project structure, Logging & Input validation |
| 🚀 | [`section-4`](../../tree/section-4) | `v0.4` | Experiment tracking with MLflow & Serving the model with FastAPI |
| 🐳 | [`section-5`](../../tree/section-5) | `v0.5` | Packaging the API with Docker |

Sections 1 and 2 were Colab notebooks, so their branches hold only the notebooks. Sections 6 (review lab) and 7 (final section exam) add no new code.

```bash
git clone https://github.com/OmarAmir2001/churn_prediction.git
cd churn_prediction
git switch section-1
```

---

## ▶️ Run it

Sections 1 and 2 run in Google Colab. Open `notebook/ML_1_Autumn_2027.ipynb` in
[Colab](https://colab.research.google.com/), upload the
[Telco CSV](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (`WA_Fn-UseC_-Telco-Customer-Churn.csv`)
next to it, and run all cells.

---

## 🎓 This branch: Section 1, Churn project: Data preparation & Feature importance

The data, cleaned and understood. `notebook/ML_1_Autumn_2027.ipynb` reads the IBM Telco CSV (7,043 customers,
21 columns), makes column names and values uniform (lowercase, `_` instead of spaces), fixes `totalcharges` (text with
11 blanks), turns `churn` into 0/1, and sets up an 80/20 split (5,634 training and 1,409 validation customers). Then it
asks which columns matter: churn rate per group, mutual information for the categorical columns and correlation for the
numerical ones. The contract type comes out on top.

The clean table is saved as `Section 1 autumn 2027telco_churn_clean.csv` for Section 2.

📘 The full section, step by step, is on the [course page](https://thunder-crepe-c1e.notion.site/Machine-Learning-2027-Autumn-sections-3f7dd9e47729803f8dfad659c645f0f0).
