# SOC Threat Detection Platform (ML-Powered)

A real-time network intrusion / anomaly detection system that combines
machine learning with a SOC-style monitoring dashboard. Built to bridge
security operations concepts with practical ML deployment.

## Architecture

```
[CSV / Log Stream] --> [Preprocessing] --> [ML Model (XGBoost / Isolation Forest)]
                                                    |
                                                    v
                                          [FastAPI Inference Service]
                                                    |
                                    +---------------+----------------+
                                    v                                v
                          [SQLite/Postgres DB]              [Streamlit Dashboard]
                                    |
                                    v
                          [Telegram Alert Bot] (optional)
```

## Project Structure

```
soc-threat-detection/
├── data/
│   ├── raw/                 # original dataset (CICIDS2017 / UNSW-NB15)
│   └── processed/           # cleaned & feature-engineered data
├── notebooks/                # EDA and experimentation
├── src/
│   ├── preprocessing/        # cleaning, feature engineering, scaler
│   ├── models/                # training scripts, model classes
│   └── api/                   # FastAPI app
├── dashboard/                 # Streamlit app
├── docker/                    # Dockerfiles + docker-compose
├── tests/                     # unit tests
├── models_saved/              # trained model artifacts (.joblib)
├── requirements.txt
└── README.md
```

## Roadmap

- [ ] Phase 1: Data acquisition + EDA
- [ ] Phase 2: Preprocessing pipeline
- [ ] Phase 3: Model training (XGBoost + Isolation Forest)
- [ ] Phase 4: FastAPI inference service
- [ ] Phase 5: Streamlit SOC dashboard
- [ ] Phase 6: Dockerize + deploy (Render/Railway)
- [ ] Phase 7: Documentation + demo

## Tech Stack

Python, Pandas, Scikit-learn, XGBoost, FastAPI, Streamlit, Docker, SQLite/PostgreSQL

## Model Performance

_To be filled after training._

## Live Demo

_To be added after deployment._
