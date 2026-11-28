# Hikaru Izumitani

## Featured project

### [SBA Loan Default API](https://github.com/hikaru-izumitani/final-project-MLOps/tree/9-3-final-project) · MLOps final project

[![CI](https://github.com/hikaru-izumitani/final-project-MLOps/actions/workflows/ci.yml/badge.svg?branch=9-3-final-project)](https://github.com/hikaru-izumitani/final-project-MLOps/actions/workflows/ci.yml?query=branch%3A9-3-final-project)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=hikaru-izumitani_final-project-MLOps&metric=coverage&branch=9-3-final-project)](https://sonarcloud.io/summary/overall?id=hikaru-izumitani_final-project-MLOps&branch=9-3-final-project)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=hikaru-izumitani_final-project-MLOps&metric=alert_status&branch=9-3-final-project)](https://sonarcloud.io/summary/overall?id=hikaru-izumitani_final-project-MLOps&branch=9-3-final-project)
[![Python](https://img.shields.io/python/required-version-toml?tomlFilePath=https://raw.githubusercontent.com/hikaru-izumitani/final-project-MLOps/9-3-final-project/pyproject.toml)](https://github.com/hikaru-izumitani/final-project-MLOps/blob/9-3-final-project/pyproject.toml)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)

A production-style inference API that predicts the probability that a U.S. small-business
(SBA 7(a)) loan is charged off, explains every prediction, and monitors the model for drift.

- **Hexagonal architecture** (ports and adapters): a framework-free domain; MLflow, SQLite,
  Redis, Arize and the LLM are swappable adapters, so all of them are faked in tests.
- **Explainability**: SHAP values and a UMAP embedding for every prediction, computed in a
  **Celery + Redis** worker so the API returns the label in milliseconds.
- **LLM explanations with guardrails**: a Groq LLM writes a plain-English summary and
  compares the loan with its nearest stored predictions. Code computes every number; the
  LLM's text is verified against the data, and anything unverifiable is regenerated or
  replaced. The model, not the LLM, decides the label.
- **Monitoring**: predictions and ground truth are sent to **Arize**, with a local fallback
  queue so no record is lost when Arize is unreachable.
- **Honest modelling**: a time-based split (train ≤ FY2002, test FY2005–06), and a leaky
  feature found and removed (validation ROC-AUC 0.96 → 0.66 once `Term` was dropped).
- **Quality**: 250+ tests, about 98% coverage, Ruff and SonarQube Cloud in GitHub Actions.

**Stack:** Python · FastAPI · scikit-learn · MLflow · SHAP · UMAP · SQLAlchemy · Celery · Redis · Groq (OpenAI SDK) · Arize · pytest · GitHub Actions · SonarQube

## Other projects

| Project | What it is | Stack |
|---|---|---|
| [California Housing Model Serving](ml-serving/) | Flask API that serves an MLflow regression model with SHAP values and a 3-D UMAP embedding, stored in SQLite. The predecessor of the SBA Loan Default API. | Flask, MLflow, SHAP, UMAP, SQLite |
| [Task Manager](task-manager/) | Full-stack task app: an Expo web app (task list and summary page sharing one Redux store) backed by a Django REST API. | TypeScript, Expo, Redux, Django REST Framework, SQLite |
| [User REST API](rest-api/) | CRUD API for users with a layered routes / controllers / services structure. | Flask, SQLite |
| [SQL E-commerce Analysis](sql-portfolio/) | E-commerce data analysis from fundamental to intermediate SQL, tested on macOS and on Ubuntu on AWS EC2. | SQL, SQLite, AWS EC2 |

## Skills

- **ML and MLOps:** scikit-learn, MLflow (tracking and model registry), SHAP, UMAP, Arize
- **Backend:** FastAPI, Flask, Django REST Framework, SQLAlchemy, Celery, Redis
- **LLM integration:** OpenAI-compatible APIs (Groq), grounded generation with output verification
- **Engineering practice:** pytest, Ruff, mypy, GitHub Actions, SonarQube, Docker, AWS
- **Background:** physics; numerical analysis with NumPy; C
