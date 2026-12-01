# Phishing URL Detection & Blacklist Intelligence Web Application

An end-to-end machine learning and full-stack web application built with **Flask**, **SQLAlchemy**, and **Scikit-learn / XGBoost** to extract lexical, WHOIS, and HTML features from URLs, classify phishing threats in real time, and maintain a persistent SQLite threat blacklist.

## System Architecture
```text
[User URL Input (templates/index.html & check.html)]
                       │
                       ▼
        [SQLite Blacklist Lookup (database.py)] ──► instance/url_blacklist.db
                       │ (If not cached)
                       ▼
    [Feature Extraction Engine (featuresExt.py)]
      ├── Lexical URL structure (urllib)
      ├── Domain registration & age (python-whois)
      └── DOM & HTML parsing (BeautifulSoup4)
                       │
                       ▼
     [ML Inference Engine (predictor.py)]
      ├── XGBoost Classifier (xgboost_model.pkl)
      ├── Random Forest (random_forest_model.pkl)
      └── Decision Tree (decision_tree_model.pkl)
                       │
                       ▼
      [Classification Verdict & Analytics (templates/results.html)]
```

## Repository Structure
```text
├── app.py                      # Main Flask web server and routing controller
├── database.py                 # Flask-SQLAlchemy ORM models & blacklist database logic
├── featuresExt.py              # URL lexical, WHOIS, and BeautifulSoup HTML feature extractor
├── model.py                    # Model training, evaluation, and .pkl serialization pipeline
├── predictor.py                # Real-time inference wrapper loading serialized .pkl models
├── visual.py                   # Exploratory data analysis & model performance visualizations
├── dataset.csv                 # Raw labeled phishing & legitimate URL dataset
├── processed_dataset.csv       # Cleaned and feature-engineered dataset used for training
├── xgboost_model.pkl           # Serialized XGBoost classifier
├── random_forest_model.pkl     # Serialized Random Forest classifier
├── decision_tree_model.pkl     # Serialized Decision Tree classifier
├── model.pkl                   # Primary default serialized model artifact
├── instance/
│   └── url_blacklist.db        # SQLite database storing flagged phishing URLs
├── templates/
│   ├── index.html              # Landing page & URL submission interface
│   ├── check.html              # Batch / detailed URL inspection view
│   └── results.html            # Prediction confidence & feature breakdown view
└── requirements.txt            # Pinned Python dependencies
```

## Key Features
* **Multi-Layer Feature Extraction (`featuresExt.py`):** Extracts lexical URL indicators, domain registration metadata via `python-whois`, and page-level HTML signals via `BeautifulSoup4` and `requests`.
* **Multi-Model Benchmarking (`model.py` & `visual.py`):** Trains and compares **Decision Tree**, **Random Forest**, and **XGBoost** classifiers on `processed_dataset.csv`, generating diagnostic plots with `matplotlib` and `seaborn`.
* **Persistent Blacklist Caching (`database.py`):** Uses `Flask-SQLAlchemy` backed by `instance/url_blacklist.db` to store known malicious URLs and accelerate repeat lookups.
* **Interactive Web Interface (`app.py`):** Provides a responsive `Flask` UI (`index.html`, `check.html`, `results.html`) for real-time URL verification.

## Installation & Quick Start
```bash
git clone https://github.com
cd PhishingDetection

# Create virtual environment and install pinned dependencies
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# (Optional) Re-train models and regenerate .pkl artifacts
python model.py

# Start the Flask web application
python app.py
```
Once running, open `http://127.0.0.1:5000` in your browser to test URLs.

## Tech Stack
* **Backend & Database:** Python 3.11, Flask 3.1.0, Flask-SQLAlchemy 3.x, SQLite
* **Machine Learning & Data:** Scikit-learn 1.5.2, XGBoost 2.1.2, Pandas 2.2.3, NumPy 2.0.2
* **Web Scraping & Domain Intel:** BeautifulSoup4 4.12, Requests 2.32.3, python-whois 0.9.5
* **Visualization:** Matplotlib 3.9.4, Seaborn 0.13.2
