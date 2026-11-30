<p align="center">
  <img src="docs/assets/banner.svg" alt="Churn Prediction: will this phone-company customer leave? One project, from a notebook to a tracked model served from Docker" width="100%">
</p>

<p align="center">
  <img alt="Python 3.13" src="https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-data-150458?style=for-the-badge&logo=pandas&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-model-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white">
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
| 🧮 | Model | scikit-learn: `DictVectorizer` + `LogisticRegression` in one pipeline | One-hot encoding and the model travel together as one object | 2 |

---

## 🌿 One branch per section

Each section continues from the one before it. `master` always holds the latest section, and every section has a tag (`v0.1` … `v0.5`).

| | Branch | Tag | Section |
| :---: | --- | :---: | --- |
| 📊 | [`section-1`](../../tree/section-1) | `v0.1` | Churn project: Data preparation & Feature importance |
| 🧮 | [`section-2`](../../tree/section-2) | `v0.2` | One-hot encoding, Logistic Regression & saving the model · **you are here** |
| 🏗️ | [`section-3`](../../tree/section-3) | `v0.3` | Project structure, Logging & Input validation |
| 🚀 | [`section-4`](../../tree/section-4) | `v0.4` | Experiment tracking with MLflow & Serving the model with FastAPI |
| 🐳 | [`section-5`](../../tree/section-5) | `v0.5` | Packaging the API with Docker |

Sections 1 and 2 were Colab notebooks, so their branches hold only the notebooks. Sections 6 (review lab) and 7 (final section exam) add no new code.

```bash
git clone https://github.com/OmarAmir2001/churn_prediction.git
cd churn_prediction
git switch section-2
```

---

## ▶️ Run it

Sections 1 and 2 run in Google Colab. Open `notebook/Section_2_Logistic_Regression.ipynb` in
[Colab](https://colab.research.google.com/) and upload the clean CSV that the Section 1 notebook saved
(`Section 1 autumn 2027telco_churn_clean.csv`) next to it. The notebook saves the model to `model/churn_predictor`.

---

## 🎓 This branch: Section 2, One-hot encoding, Logistic Regression & saving the model

The first model. `notebook/Section_2_Logistic_Regression.ipynb` one-hot encodes the customers with
`DictVectorizer`, trains a `LogisticRegression`, looks at its weights, hard and soft predictions, accuracy (0.8169 on
the validation customers) and the confusion matrix. The vectorizer and the model are bundled in one scikit-learn
`Pipeline` and saved with pickle, then loaded back to score one customer: 72%.

📘 The full section, step by step, is on the [course page](https://thunder-crepe-c1e.notion.site/Machine-Learning-2027-Autumn-sections-3f7dd9e47729803f8dfad659c645f0f0).
