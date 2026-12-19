# ShopSense Architecture

This document describes the end-to-end data and serving architecture for **ShopSense**, from raw dataset ingestion to personalized recommendations in the React UI.

## End-to-End Data Flow

```mermaid
flowchart LR
    A["Raw Dataset<br/>(data/raw/)"] --> B["Data Pipeline<br/>(ml/)"]
    B --> C[("PostgreSQL<br/>(shopsense-db)")]
    B --> D["Processed Splits<br/>(data/processed/)"]
    D --> E["ML Training & Eval<br/>(ml/)"]
    E --> F["Saved Models<br/>(ml/saved_models/)"]
    C --> G["FastAPI Backend<br/>(backend/)"]
    F --> G
    G <--> H["React Frontend<br/>(frontend/)"]
```

### 1. Raw Dataset (`data/raw/`)
- **Source:** Amazon Reviews 2023 (McAuley Lab, UCSD), **Video Games** category.
- **Files:**
  - `Video_Games_5core.csv.gz` — 5-core user-item rating interactions (`user_id`, `parent_asin`, `rating`, `timestamp`).
  - `meta_Video_Games.jsonl.gz` — product metadata (`parent_asin`, `title`, `description`, `categories`, `price`, `images`, etc.).
- Raw files are excluded from Git via `.gitignore`.

### 2. Data Pipeline (`ml/`)
- Cleans and joins the 5-core interactions with product metadata (`parent_asin`).
- Encodes user/item IDs, handles missing metadata fields (e.g., missing prices or descriptions), and creates reproducible train/validation/test splits in `data/processed/`.
- Loads normalized `users`, `products`, and `interactions` tables into PostgreSQL (`shopsense-db`) so the backend can serve product details, user histories, and demo user lists quickly.

### 3. PostgreSQL (`shopsense-db`)
- Runs in Docker (`postgres:16-alpine`) with a named persistent volume (`shopsense_pgdata`) so data survives container restarts.
- Stores:
  - `users`: user identifiers and summary stats.
  - `products`: `parent_asin`, title, description, categories, price, image URL.
  - `interactions`: historical user-product ratings and timestamps.

### 4. ML Training & Evaluation (`ml/`)
- Trains multiple recommendation models on CPU using the processed splits (e.g., popularity/baseline, content-based TF-IDF, collaborative filtering / matrix factorization with Scikit-learn/SciPy, and a neural recommender with TensorFlow).
- Evaluates models offline using ranking and error metrics (e.g., Precision@K, Recall@K, NDCG@K, RMSE) so models can be compared side-by-side.
- Exports trained model artifacts, ID mappings, and evaluation metrics to `ml/saved_models/` (git-ignored).

### 5. FastAPI Backend (`backend/`)
- Loads saved model artifacts and evaluation summaries on startup.
- Connects to `shopsense-db` via SQLAlchemy/Psycopg to fetch user history and product metadata (title, price, image URL).
- Exposes REST endpoints (e.g., `/health`, `/users`, `/recommendations/{user_id}?model=...`, `/models/compare`) with automatic OpenAPI docs at `/docs`.

### 6. React Frontend (`frontend/`)
- Single-page application (Vite + React) that communicates with the FastAPI backend over HTTP/JSON.
- Lets the user pick a sample user, view their personalized product recommendations (title, image, predicted score), and compare outputs and metrics across ML models.
