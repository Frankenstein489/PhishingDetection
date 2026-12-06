# Phishing URL Detection

A Flask web app that classifies a URL as phishing or legitimate. It extracts features from the URL, runs a trained machine learning model, and keeps a SQLite blacklist of URLs it has already flagged.

## How it works

```
URL entered in the web form
        │
        ▼
Blacklist lookup (database.py, instance/url_blacklist.db)
        │  not found
        ▼
Feature extraction (featuresExt.py): 22 features from the URL and the domain's WHOIS data
        │
        ▼
Classifier (predictor.py loads model.pkl, the best model from training)
        │
        ▼
Result page: "Phishy" or "Legitimate". Phishy URLs are added to the blacklist.
```

Input is trimmed before use. A bare domain such as `example.org` gets `http://` added, and an empty submission returns to the form.

## Project structure

```
app.py                     Flask app and routes
database.py                Flask-SQLAlchemy blacklist (search and add URLs)
featuresExt.py             URL feature extraction
model.py                   Trains, tunes and compares the models, saves the .pkl files
predictor.py               Loads model.pkl and classifies one URL
visual.py                  Plots for exploring the data and comparing models
dataset.csv                Labeled dataset (url, 22 features, status)
processed_dataset.csv      Processed version of the dataset
model.pkl                  Best model from training (XGBoost)
xgboost_model.pkl, random_forest_model.pkl, decision_tree_model.pkl
instance/url_blacklist.db  SQLite blacklist
templates/                 index.html (home), check.html (URL form), results.html (verdict)
requirements.txt           Python dependencies
```

## Features

The 22 features in `featuresExt.py` are:

**URL structure (19):**
- URL length, and whether it contains an IP address
- Counts of dots, hyphens, `@`, `?`, `&`, `=`, `%`, `/`, `:` and `;`
- Count of `www` in the domain, and count of `.com` in the URL
- Whether there is a `//` later in the URL, after the scheme
- Whether the URL uses https (encoded as 0 for https and 1 otherwise)
- Whether the domain has a hyphen between two parts
- A count of common phishing words in the URL (such as `login`, `paypal`, `secure`)
- Whether it uses a URL shortening service

**Domain (3):**
- Whether the WHOIS record matches the domain (1 means no match or a failed lookup)
- The registration period in days: expiration date minus creation date, or -1 if either is missing
- A web traffic rank

Domain features come from live `python-whois` lookups, which can fail or time out. A failed lookup returns a fallback value instead of stopping the app.

## Model results

Three classifiers were trained on `dataset.csv` by running `model.py` unchanged: XGBoost, Random Forest and Decision Tree. Hyperparameters were tuned with grid search and 5-fold cross-validation, using 75% of the data for training and the remaining 25% (2,858 URLs) for testing.

The dataset has 11,430 URLs, balanced between 5,715 phishing and 5,715 legitimate, with no missing values.

| Model | CV accuracy | Test accuracy | Precision | Recall | F1 |
|---|:---:|:---:|:---:|:---:|:---:|
| **XGBoost** (saved as `model.pkl`) | 0.9358 | 0.9416 | 0.9456 | 0.9370 | 0.9413 |
| Random Forest | 0.9344 | 0.9391 | 0.9397 | 0.9384 | 0.9390 |
| Decision Tree | 0.9035 | 0.9108 | 0.9168 | 0.9034 | 0.9101 |

XGBoost confusion matrix on the test set:

| | Predicted legitimate | Predicted phishing |
|---|:---:|:---:|
| **Actually legitimate** | 1353 | 77 |
| **Actually phishing** | 90 | 1338 |

XGBoost missed 90 phishing URLs and wrongly flagged 77 legitimate ones. Random Forest is almost as accurate (93.9% against 94.2%), and the single Decision Tree is clearly weaker at about 91%.

These numbers come from one run with scikit-learn 1.9.1 and XGBoost 3.4.1. Other library versions can shift them slightly.

## Limitations

- **Optimistic test score.** The best model is chosen by its test accuracy, so 94.2% is slightly optimistic.
- **Live features differ from the dataset.** The dataset stores features that were collected earlier. The app collects WHOIS data live, and WHOIS lookups can fail or be rate-limited. Accuracy on new URLs may be lower than the numbers above.
- **The web traffic feature is probably always 0 in the live app.** `web_traffic()` calls the Alexa ranking service, which has been shut down, so the lookup fails and returns 0. The model was trained on real rank values, so live predictions are missing one input it expects.
- **Mistakes are permanent.** Every "Phishy" verdict is saved to the blacklist and never re-checked. A false positive, for example one caused by a failed WHOIS lookup, stays until the entry is deleted from `instance/url_blacklist.db`. The blacklist matches exact URL strings only.
- **No real-world evaluation.** The model was only tested on this dataset, not on live phishing feeds.

## Run it

```bash
git clone https://github.com/Frankenstein489/PhishingDetection.git
cd PhishingDetection

python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Optional: retrain the models and regenerate the .pkl files (takes a few minutes)
python model.py

# Start the web app
python app.py
```

Then open http://127.0.0.1:5000 and enter a URL.

Notes:
- Debug mode is off by default. Set `FLASK_DEBUG=1` before running `python app.py` to turn it on for development.
- Loading `model.pkl` may print an XGBoost warning if it was saved with an older version. Running `python model.py` regenerates it with your installed version.
- To clear the blacklist, delete `instance/url_blacklist.db`. The app creates a new empty one on the next start.

## Tech stack

Python, Flask, Flask-SQLAlchemy, SQLite, scikit-learn, XGBoost, pandas, NumPy, BeautifulSoup4, Requests, python-whois, Matplotlib and Seaborn.

Tested locally with Python 3.9, Flask 3.1.3, Flask-SQLAlchemy 3.1.1, scikit-learn 1.6.1, XGBoost 2.1.4, pandas 2.3.3, NumPy 2.0.2, Matplotlib 3.9.4, Seaborn 0.13.2, Requests 2.32.5, BeautifulSoup4 4.15.0, lxml 6.2.1 and python-whois 0.9.6.
