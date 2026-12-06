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



## Result 

I trained the project's three models on its bundled dataset.csv by running model.py unchanged. XGBoost was the best, at about 94.2% test accuracy.

The dataset has 11,430 URLs, perfectly balanced (5,715 phishing, 5,715 legitimate), with 20 features and no missing values. model.py trains on 75% of it and tests on the remaining 25% (2,858 URLs).

Model	CV accuracy	Test accuracy	Precision	Recall	F1
XGBoost (saved as model.pkl)	0.9358	0.9416	0.9456	0.9370	0.9413
Random Forest	0.9344	0.9391	0.9397	0.9384	0.9390
Decision Tree	0.9035	0.9108	0.9168	0.9034	0.9101

XGBoost's confusion matrix on the test set:

	Predicted legitimate	Predicted phishing
Actually legitimate	1353	77
Actually phishing	90	1338

It misses 90 phishing URLs and wrongly flags 77 legitimate ones. Random Forest is almost as good (94.0% vs 94.2%). The single Decision Tree is clearly weaker, at about 91%.

Caveats

Selection bias: the best model is chosen by its test accuracy, so 94.2% is slightly optimistic.
Live features: the app extracts features such as WHOIS domain age and web traffic live for each URL. Accuracy in real use may be lower than on the stored dataset, and WHOIS lookups can fail.
Different environment: I ran this in my own environment, so your numbers may differ in the last decimal.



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
