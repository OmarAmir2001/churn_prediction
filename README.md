<p align="center">
  <img src="docs/assets/banner.svg" alt="Churn Prediction: will this phone-company customer leave? One project, from a notebook to a tracked model served from Docker" width="100%">
</p>

<p align="center">
  <img alt="Python 3.13" src="https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-notebooks-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-data-150458?style=for-the-badge&logo=pandas&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-model-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white">
  <img alt="uv" src="https://img.shields.io/badge/uv-package%20manager-DE5FE9?style=for-the-badge&logo=uv&logoColor=white">
  <img alt="Pydantic" src="https://img.shields.io/badge/Pydantic-validation-E92063?style=for-the-badge&logo=pydantic&logoColor=white">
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
| 🐍 | Language and tooling | Python 3.13 · [uv](https://docs.astral.sh/uv/) | One command installs and runs everything; `uv.lock` pins every version | 3 |
| ⚙️ | Settings | `config.py` | Every path, column list and number written once | 3 |
| 📝 | Logging | structlog | Every step is an event with `key=value` fields, not a `print` | 3 |
| 🛡️ | Input validation | Pydantic v2 | A `Customer` schema stops a typo before the model sees it | 3 |

---

## 🌿 One branch per section

Each section continues from the one before it. `master` always holds the latest section, and every section has a tag (`v0.1` … `v0.5`).

| | Branch | Tag | Section |
| :---: | --- | :---: | --- |
| 📊 | [`section-1`](../../tree/section-1) | `v0.1` | Churn project: Data preparation & Feature importance |
| 🧮 | [`section-2`](../../tree/section-2) | `v0.2` | One-hot encoding, Logistic Regression & saving the model |
| 🏗️ | [`section-3`](../../tree/section-3) | `v0.3` | Project structure, Logging & Input validation · **you are here** |
| 🚀 | [`section-4`](../../tree/section-4) | `v0.4` | Experiment tracking with MLflow & Serving the model with FastAPI |
| 🐳 | [`section-5`](../../tree/section-5) | `v0.5` | Packaging the API with Docker |

Sections 1 and 2 were Colab notebooks, so their branches hold only the notebooks. Sections 6 (review lab) and 7 (final section exam) add no new code.

```bash
git clone https://github.com/OmarAmir2001/churn_prediction.git
cd churn_prediction
git switch section-3
```

---

## ▶️ Run it

You need Python 3.13 and [uv](https://docs.astral.sh/uv/).

```bash
mkdir -p data      # put WA_Fn-UseC_-Telco-Customer-Churn.csv from Kaggle here (data/ is not in Git)
uv sync           # the exact versions in uv.lock
uv run train      # clean, split, train C=1.0, save models/churn_predictor.bin
uv run predict    # one checked customer → churn_probability=0.7234
```

> [!IMPORTANT]
> Data and generated files stay out of Git: `data/`, `models/`. Run the commands above to recreate them.

---

## 🎓 This branch: Section 3, Project structure, Logging & Input validation

From notebook to project. The same code, now a package made with `uv init --package`:

```txt
churn_prediction/
├── data/                      the raw Telco CSV (not in Git)
├── notebook/                  Sections 1 and 2
├── src/churn_prediction/
│   ├── config.py              every path and setting, written once
│   ├── logger.py              structlog, set up once
│   ├── data.py                load_data · clean_data
│   ├── train.py               split, train, evaluate, save models/churn_predictor.bin
│   ├── schemas.py             Customer: what a valid customer looks like
│   └── predict.py             load the model, predict for one checked customer
├── pyproject.toml             what we need · uv.lock: exactly what we got
└── uv.lock
```

Four rules run through it: single source of truth, separation of concerns, fail loudly and early, never trust input.
A typo like `contract="monthly"` used to give a silent 60% instead of 72%; now it stops with a `ValidationError` that
names the field, the value and the allowed values.

📘 The full section, step by step, is on the [course page](https://thunder-crepe-c1e.notion.site/Machine-Learning-2027-Autumn-sections-3f7dd9e47729803f8dfad659c645f0f0).
