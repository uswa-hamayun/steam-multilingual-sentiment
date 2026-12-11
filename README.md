# Made in France, Judged by the World

**Multilingual sentiment analysis of Steam reviews, with an offline desktop dashboard**

Semester project for *Business Data and Text Mining*, BS Business Analytics, FAST-NUCES Chiniot-Faisalabad Campus (December 2026).
By **Uswa Hamayun** and **Maida Azhar**.

## What this project does

We collected 8,521 Steam reviews of six games made by French studios, in English, French and German, using Steam's official Web API. After cleaning, 5,953 reviews were left. We asked two questions:

1. Do English, French and German players judge the same games differently?
2. Can a model read the sentiment of a review in each of these languages?

Each language was cleaned with its own stopword list, keeping negation words (*not*, *pas*, *nicht*) because they flip the meaning. We used TF-IDF and cosine similarity, then trained four models per language (12 in total) and built an offline dashboard that shows the results and predicts the sentiment of any review you type.

## Main results

| Model | Avg. macro F1 (EN, FR, DE) |
|---|---|
| **Logistic Regression** | **0.824** |
| Linear SVM | 0.823 |
| Random Forest | 0.789 |
| Naive Bayes | 0.781 |

- Logistic Regression classified 83.7% of 1,193 test reviews correctly.
- On the real Steam store, French players were the most positive (89.8% on average) and English players the least (86.8%).
- Negative reviews were 2.5 to 3 times longer than positive ones, and their writers had played about half as long.
- The English-only dictionary tool VADER reached a macro F1 of 0.695, against 0.840 for our English Logistic Regression.

## Games

Clair Obscur: Expedition 33 · Dead Cells · A Plague Tale: Requiem · Ghost Recon Breakpoint · Northgard · Wartales

## Repository contents

| File / folder | What it is |
|---|---|
| `steam_review_scraper.py` | Downloads reviews from the Steam Web API |
| `01_data_collection.ipynb` | Runs the scraper and checks the raw data |
| `02_cleaning.ipynb` | Cleaning, language filtering, per-language text cleaning |
| `03_eda.ipynb` | Exploratory analysis and charts |
| `04_tfidf_similarity.ipynb` | TF-IDF top terms and cosine similarity |
| `05_models.ipynb` | Naive Bayes, Logistic Regression, Linear SVM, Random Forest, evaluation, VADER |
| `steam_raw.csv`, `steam_clean.csv` | Raw (8,521) and clean (5,953) datasets |
| `*.csv` | Results: cleaning log, model scores, top terms, similarity, wrong predictions |
| `charts/` | Charts produced by the notebooks |
| `models/` | The 12 trained models (joblib) |
| `dashboard_v6/` | The offline desktop dashboard (PyQt5) |

## How to run

```bash
pip install -r requirements.txt
```

Run the notebooks in order (01 to 05). Then start the dashboard from the project folder:

```bash
python dashboard_v6/app.py
```

The dashboard runs without internet. Its three zones are Arena (data and real opinion), Lab (text mining and models) and Play (live prediction in English, French or German).

## Tools

Python, Jupyter, pandas, NumPy, scikit-learn, NLTK, langdetect, emoji, Matplotlib, joblib, PyQt5 with Qt WebEngine, Plotly.js.

## Data note

Reviews were collected on 2 December 2026 through the public Steam Web API, following its Terms of Use. No usernames or Steam IDs were collected. The data is shared for educational use only.

## Acknowledgement

We used an AI assistant (Claude) for help with code structure, debugging and dashboard design. We collected the data, ran every notebook and checked every result ourselves.
