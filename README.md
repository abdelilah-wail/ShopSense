# ShopSense – AI Recommendation Engine

An end-to-end Machine Learning recommendation system for e-commerce products that analyzes user preferences and interaction behavior to generate personalized product recommendations and compare multiple recommendation models.

## Goal

Build a working, CPU-friendly personalized product recommendation engine with a web demo where you can select a user, inspect their personalized recommendations (product title, image, and score), and compare predictions across different ML models.

## Tech Stack

- **ML / Data:** Python 3.11, NumPy, Pandas, Scikit-learn, SciPy, TensorFlow (containerized if native Intel macOS wheels are unavailable)
- **Backend:** FastAPI, Uvicorn, SQLAlchemy / Psycopg
- **Database:** PostgreSQL 16 (Docker)
- **Frontend:** React (Vite)
- **Infrastructure:** Docker & Docker Compose

## Planned Architecture

```
Amazon Reviews 2023 (5-core + Metadata)
        │
        ▼
  Data Pipeline (ml/)
        │
        ├──► PostgreSQL (shopsense-db): users, products, interactions
        │
        ▼
  Model Training & Evaluation (ml/)
        │
        ▼
  Saved Models (ml/saved_models/)
        │
        ▼
  FastAPI Backend (backend/) ◄──► React Frontend (frontend/)
```

See [docs/architecture.md](docs/architecture.md) for details.

## Repository Structure

```
ShopSense/
├── backend/          # FastAPI application
├── ml/               # Data pipeline, training, evaluation, saved models
├── frontend/         # React web application (placeholder)
├── data/             # Raw & processed datasets (git-ignored)
├── notebooks/        # Exploratory data analysis (EDA)
├── docs/             # Architecture & design notes
├── docker-compose.yml
├── .env.example
└── README.md
```
