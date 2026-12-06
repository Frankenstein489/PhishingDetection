# Phishing URL Detection

A Flask web app that classifies a URL as phishing or legitimate. It extracts features from the URL, runs a trained machine learning model, and keeps a SQLite blacklist of URLs it has already flagged.

## How it works
```text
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

## Project structure
```text
app.py                    Flask app and routes
database.py               Flask-SQLAlchemy blacklist (search and add URLs)
featuresExt.py            URL feature extraction
model.py                  Trains, tunes and compares the models, saves the .pkl files
predictor.py              Loads model.pkl and classifies one URL
visual.py                 Plots for exploring the data and comparing models
dataset.csv               Labeled dataset (url, 22 features, status)
processed_dataset.csv     Processed version of the dataset
model.pkl                 Best model from training (XGBoost)
xgboost_model.pkl, random_forest_model.pkl, decision_tree_model.pkl
instance/url_blacklist.db SQLite blacklist
templates/                index.html (home), check.html (URL form), results.html (verdict)
requirements.txt          Python dependencies
```

## Features
The 22 features in `featuresExt.py` are:
- **URL structure (19):** URL length, whether it contains an IP address, and counts of dots, hyphens, `@`, `?`, `&`, `=`, `%`, `/`, `:`, `;` and `//`. It also records whether the URL contains `www` or `.com`, uses https, has hyphens in the domain, contains common phishing words (such as `login`, `paypal`, `secure`) or uses a URL shortening service. The phishing-word feature counts how many of the listed words appear.
- **Domain (3):** whether the domain is registered, the domain age, and a web traffic rank.

Domain features come from live `python-whois` lookups, which can fail or time out. A failed lookup returns a fallback value (-1 for WHOIS checks) instead of stopping the app.

## Model results
Three classifiers were trained on `dataset.csv` by running `model.py` unchanged: XGBoost, Random Forest and Decision Tree. Hyperparameters were tuned with grid search and 5-fold cross-validation, using 75% of the data for training and the remaining 25% (2,858 URLs) for testing.

The dataset has 11,430 URLs, balanced between 5,715 phishing and 5,715 legitimate, with no missing values.

| Model | CV accuracy | Test accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|
| XGBoost (saved as `model.pkl`) | 0.9358 | 0.9416 | 0.9456 | 0.9370 | 0.9413 |
| Random Forest | 0.9344 | 0.9391 | 0.9397 | 0.9384 | 0.9390 |
| Decision Tree | 0.9035 | 0.9108 | 0.9168 | 0.9034 | 0.9101 |

XGBoost confusion matrix on the test set:

| | Predicted legitimate | Predicted phishing |
|---|---|---|
| Actually legitimate | 1353 | 77 |
| Actually phishing | 90 | 1338 |

XGBoost missed 90 phishing URLs and wrongly flagged 77 legitimate ones. Random Forest is almost as accurate (93.9% against 94.2%), and the single Decision Tree is clearly weaker at about 91%.

## Limitations
- **Optimistic test score.** The best model is chosen by its test accuracy, so 94.2% is slightly optimistic.
- **Live features differ from the dataset.** The dataset stores features that were collected earlier. The app collects WHOIS data live, and WHOIS lookups can fail. Accuracy on new URLs may be lower than the numbers above.
- **The web traffic feature is probably always 0 in the live app.** `web_traffic()` calls the Alexa ranking service, which has been shut down, so the lookup fails and returns 0. The model was trained on real rank values, so live predictions are missing one input it expects.
- **No real-world evaluation.** The model was only tested on this dataset, not on live phishing feeds.
- **Results can vary.** Numbers were produced in one environment and may differ slightly on another machine.

## Run it
```bash
git clone https://github.com/Frankenstein489/PhishingDetectionProject.git
cd PhishingDetectionProject

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Optional: retrain the models and regenerate the .pkl files
python model.py

# Start the web app
python app.py
```
Then open http://127.0.0.1:5000 and enter a URL.

## Tech stack
Python, Flask 3.1, Flask-SQLAlchemy, SQLite, scikit-learn 1.5.2, XGBoost 2.1.2, pandas 2.2.3, NumPy 2.0.2, BeautifulSoup4, Requests, python-whois 0.9.5, Matplotlib and Seaborn.
