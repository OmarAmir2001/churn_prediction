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
  <img alt="MLflow" src="https://img.shields.io/badge/MLflow-tracking%20%2B%20registry-0194E2?style=for-the-badge&logo=mlflow&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-API-009688?style=for-the-badge&logo=fastapi&logoColor=white">
</p>

<p align="center">
  <b>Practical sections for Machine Learning, 2027 Autumn</b><br>
  One project from start to finish: predicting which customers of a phone company will leave
</p>

<p align="center">
  <a href="#-the-stack">The stack</a> ·
  <a href="#%EF%B8%8F-how-a-prediction-travels">How a prediction travels</a> ·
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
| 🧪 | Experiments | MLflow tracking (SQLite) | Six runs side by side: three logistic regressions, three decision trees | 4 |
| 🏆 | Registry | MLflow model registry | The best run gets the `champion` alias; code loads `models:/churn-model@champion` | 4 |
| 🚪 | API | FastAPI | `/health` and `/predict`; a bad customer gets a `422` back | 4 |

---

## 🗺️ How a prediction travels

```mermaid
flowchart LR
    D[(Telco CSV<br/>data/)] --> T[uv run train<br/>6 runs]
    T --> M[(MLflow<br/>mlflow.db + mlruns/)]
    M --> R[uv run register<br/>best accuracy]
    R -- "@champion" --> M
    M -- "models:/churn-model@champion" --> A[FastAPI<br/>api.py]
    C([Website · app · script]) -- "POST /predict" --> S{{Customer schema}}
    S -- "valid" --> A
    S -- "bad input: 422" --> C
    A -- "200: churn_probability" --> C
```

---

## 🌿 One branch per section

Each section continues from the one before it. `master` always holds the latest section, and every section has a tag (`v0.1` … `v0.5`).

| | Branch | Tag | Section |
| :---: | --- | :---: | --- |
| 📊 | [`section-1`](../../tree/section-1) | `v0.1` | Churn project: Data preparation & Feature importance |
| 🧮 | [`section-2`](../../tree/section-2) | `v0.2` | One-hot encoding, Logistic Regression & saving the model |
| 🏗️ | [`section-3`](../../tree/section-3) | `v0.3` | Project structure, Logging & Input validation |
| 🚀 | [`section-4`](../../tree/section-4) | `v0.4` | Experiment tracking with MLflow & Serving the model with FastAPI · **you are here** |
| 🐳 | [`section-5`](../../tree/section-5) | `v0.5` | Packaging the API with Docker |

Sections 1 and 2 were Colab notebooks, so their branches hold only the notebooks. Sections 6 (review lab) and 7 (final section exam) add no new code.

```bash
git clone https://github.com/OmarAmir2001/churn_prediction.git
cd churn_prediction
git switch section-4
```

---

## ▶️ Run it

You need Python 3.13 and [uv](https://docs.astral.sh/uv/).

```bash
mkdir -p data      # put WA_Fn-UseC_-Telco-Customer-Churn.csv from Kaggle here (data/ is not in Git)
uv sync
uv run train                                   # 6 runs into mlflow.db and mlruns/
uv run register                                # the best run becomes churn-model@champion
uv run predict                                 # churn_probability=0.6785
uv run fastapi dev src/churn_prediction/api.py   # terminal 1: http://127.0.0.1:8000/docs
uv run mlflow ui                               # terminal 2: http://127.0.0.1:5000
```

And from a third terminal:

```bash
curl -X POST http://127.0.0.1:8000/predict -H "Content-Type: application/json" \
  -d '{"gender": "female", "seniorcitizen": 0, "partner": "yes", "dependents": "no",
       "phoneservice": "no", "multiplelines": "no_phone_service", "internetservice": "dsl",
       "onlinesecurity": "no", "onlinebackup": "no", "deviceprotection": "no",
       "techsupport": "no", "streamingtv": "no", "streamingmovies": "no",
       "contract": "month-to-month", "paperlessbilling": "yes",
       "paymentmethod": "electronic_check",
       "tenure": 1, "monthlycharges": 24.8, "totalcharges": 24.8}'
# {"churn_probability":0.6785,"churn":true}
```

> [!IMPORTANT]
> Data and generated files stay out of Git: `data/`, `models/`, `mlflow.db`, `mlruns/`. Run the commands above to recreate them.

---

## 🎓 This branch: Section 4, Experiment tracking with MLflow & Serving the model with FastAPI

Many models, one champion, one API.

- `train.py` runs three logistic regressions (`C` = 1.0, 0.1, 0.01) and three decision trees (`max_depth` = 3, 6, no
  limit) on the same split, and logs each run's parameters, accuracy and model to MLflow. `models/churn_predictor.bin` is gone.
- `register.py` finds the model with the best accuracy and gives it the `champion` alias in the registry.
- `predict.py` loads `models:/churn-model@champion`, so the code never changes when the champion does.
- `api.py` serves it: `GET /health` and `POST /predict`. The line `customer: Customer` is the whole validation: a bad
  customer gets a `422` listing every problem, and the model never sees it.

| model | setting | accuracy |
| --- | --- | :---: |
| 🏆 logistic regression | `C = 0.01` | **0.8190** |
| logistic regression | `C = 0.1` | 0.8176 |
| logistic regression | `C = 1.0` | 0.8169 |
| decision tree | `max_depth = 6` | 0.8034 |
| decision tree | `max_depth = 3` | 0.7956 |
| decision tree | `max_depth = None` | 0.7147 |

The simplest model wins, and the tree with no depth limit memorized the training customers.

📘 The full section, step by step, is on the [course page](https://thunder-crepe-c1e.notion.site/Machine-Learning-2027-Autumn-sections-3f7dd9e47729803f8dfad659c645f0f0).
