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
  <img alt="Docker" src="https://img.shields.io/badge/Docker-container-2496ED?style=for-the-badge&logo=docker&logoColor=white">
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
  <a href="#-see-the-runs">See the runs</a> ·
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
| 🐳 | Container | Docker · `python:3.13-slim` | The champion is exported to `model/` and shipped in one image that runs anywhere | 5 |

---

## 🗺️ How a prediction travels

```mermaid
flowchart LR
    D[(Telco CSV<br/>data/)] --> T[uv run train<br/>6 runs]
    T --> M[(MLflow<br/>mlflow.db + mlruns/)]
    M --> R[uv run register]
    R -- "@champion" --> M
    M --> E[uv run export]
    E --> F["model/ folder"]
    F --> B[docker build<br/>churn-api image]
    B --> K[[container<br/>fastapi run :8000]]
    C([Website · app · script]) -- "POST localhost:8000/predict" --> K
    K -- "200 or 422" --> C
```

---

## 🌿 One branch per section

Each section continues from the one before it. `master` always holds the latest section, and every section has a tag (`v0.1` … `v0.5`).

| | Branch | Tag | Section |
| :---: | --- | :---: | --- |
| 📊 | [`section-1`](../../tree/section-1) | `v0.1` | Churn project: Data preparation & Feature importance |
| 🧮 | [`section-2`](../../tree/section-2) | `v0.2` | One-hot encoding, Logistic Regression & saving the model |
| 🏗️ | [`section-3`](../../tree/section-3) | `v0.3` | Project structure, Logging & Input validation |
| 🚀 | [`section-4`](../../tree/section-4) | `v0.4` | Experiment tracking with MLflow & Serving the model with FastAPI |
| 🐳 | [`section-5`](../../tree/section-5) | `v0.5` | Packaging the API with Docker · **you are here** |

Sections 1 and 2 were Colab notebooks, so their branches hold only the notebooks. Sections 6 (review lab) and 7 (final section exam) add no new code.

```bash
git clone https://github.com/OmarAmir2001/churn_prediction.git
cd churn_prediction
git switch section-5
```

---

## ▶️ Run it

You need Python 3.13, [uv](https://docs.astral.sh/uv/) and Docker (on Windows: Docker Desktop on WSL 2).

```bash
mkdir -p data      # put WA_Fn-UseC_-Telco-Customer-Churn.csv from Kaggle here (data/ is not in Git)
uv sync
uv run train && uv run register && uv run export   # train many, pick the best, pack the best
docker build -t churn-api .
docker run -d --rm --name churn -p 8000:8000 churn-api
```

Then open http://localhost:8000/docs, or:

```bash
curl -X POST http://localhost:8000/predict -H "Content-Type: application/json" \
  -d '{"gender": "female", "seniorcitizen": 0, "partner": "yes", "dependents": "no",
       "phoneservice": "no", "multiplelines": "no_phone_service", "internetservice": "dsl",
       "onlinesecurity": "no", "onlinebackup": "no", "deviceprotection": "no",
       "techsupport": "no", "streamingtv": "no", "streamingmovies": "no",
       "contract": "month-to-month", "paperlessbilling": "yes",
       "paymentmethod": "electronic_check",
       "tenure": 1, "monthlycharges": 24.8, "totalcharges": 24.8}'
# {"churn_probability":0.6785,"churn":true}

docker logs churn      # what the API printed
docker stop churn      # --rm deletes the container when it stops
```

> [!IMPORTANT]
> Data and generated files stay out of Git: `data/`, `models/`, `mlflow.db`, `mlruns/` and `model/`. Run the commands above to recreate them.

---

## 📈 See the runs

The instructor's runs are on a shared MLflow server on DagsHub, open to everyone, no account needed:
**[dagshub.com/omaramir2001/churn_prediction.mlflow](https://dagshub.com/omaramir2001/churn_prediction.mlflow)**.
Open the `churn-prediction` experiment to compare the six runs with yours, and **Models** to see
`churn-model@champion`.

Your own runs go to your local `mlflow.db`, exactly as in the sections. Nothing changes unless you choose to.

### Your own MLflow on DagsHub (optional)

Want your runs online too, to open them from any computer or share them with someone? DagsHub gives every repository
its own free MLflow server. It takes about five minutes:

1. **Have the project on GitHub.** Push your own `churn_prediction` project to a repository on your GitHub account
   (your own repository, not this one: only its owner can write to its MLflow).
2. **Make a DagsHub account** at [dagshub.com](https://dagshub.com), using **Sign up with GitHub**.
3. **Connect the repository.** On DagsHub click **Create → New Repository → Connect a repository**, choose GitHub
   and pick your repository. DagsHub makes a repository with the same name.
4. **Find your MLflow address.** On the DagsHub repository, click **Remote**, then the **Experiments** tab. The
   address looks like `https://dagshub.com/<your-username>/<your-repo>.mlflow`. Open it in the browser: it's an
   empty MLflow page, the same one you know from `uv run mlflow ui`.
5. **Make a token** (your password for programs): your avatar → **Settings → Tokens**, and copy the token.
6. **Write your `.env`.** In the project folder, copy `.env.example` to `.env` and fill in **your** three values:

   ```txt
   MLFLOW_TRACKING_URI=https://dagshub.com/<your-username>/<your-repo>.mlflow
   MLFLOW_TRACKING_USERNAME=<your-username>
   MLFLOW_TRACKING_PASSWORD=<your-token>
   ```

7. **Run with `--env-file`**, so MLflow reads those settings:

   ```bash
   uv run --env-file .env train      # the six runs go to DagsHub
   uv run --env-file .env register   # the champion goes to DagsHub's registry
   uv run --env-file .env export     # copy the champion into model/, for Docker
   ```

   Refresh the MLflow page from step 4: your runs are there. Without `--env-file`, everything goes back to your local
   `mlflow.db`.

How it works: `config.py` reads `MLFLOW_TRACKING_URI` from the environment, and only uses the local `mlflow.db` when
it isn't set. One setting, written once, changed from outside the code.

> [!WARNING]
> `.env` holds your token. Keep it out of Git: check that `.env` is in your `.gitignore` before you commit. If a
> token ever ends up on GitHub, delete it in DagsHub's **Settings → Tokens** and make a new one.

> [!TIP]
> If your repository is public, anyone with the link can see your runs. Make it private on DagsHub if you'd rather
> keep them to yourself.

---

## 🎓 This branch: Section 5, Packaging the API with Docker

It works on every machine. The API, its libraries, its Python and its Linux, in one image.

- `export.py` (`uv run export`) copies only the champion out of MLflow into a plain `model/` folder, with no paths from
  anyone's laptop in it. `predict.py` now loads that folder, so the API no longer needs `mlflow.db`.
- `Dockerfile`: `python:3.13-slim`, uv copied from its official image, libraries installed **before** the code so a
  code change rebuilds in about a second, then `fastapi run` (it listens on `0.0.0.0`; `fastapi dev` would refuse
  visitors from outside the container).
- `.dockerignore` keeps `.venv`, data, notebooks and MLflow's runs out of the image. `model/` goes in.

The whole project is now `uv run train` → `uv run register` → `uv run export` → `docker build` → `docker run`.

📘 The full section, step by step, is on the [course page](https://thunder-crepe-c1e.notion.site/Machine-Learning-2027-Autumn-sections-3f7dd9e47729803f8dfad659c645f0f0).
