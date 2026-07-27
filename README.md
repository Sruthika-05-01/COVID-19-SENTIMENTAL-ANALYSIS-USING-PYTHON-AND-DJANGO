# COVID Vaccine Sentiment Analysis

A Django web application that classifies text as **positive**, **negative**, or **neutral** sentiment toward COVID-19 vaccines, using a machine learning model trained on real vaccination-related tweets.

## Overview

This project combines a Scikit-learn text classification pipeline with a lightweight Django front end. Users submit a sentence describing their opinion on vaccines, and the app returns a predicted sentiment label.

**Example inputs:**
| Input | Predicted Sentiment |
|---|---|
| "The vaccine works great" | Positive |
| "The vaccine made me sick" | Negative |
| "I got my vaccine today" | Neutral |

## Tech Stack

- **Backend:** Django 6.0
- **ML:** Scikit-learn, NLTK, TextBlob
- **Data:** Pandas, NumPy
- **Dataset:** `vaccination_tweets.csv` — labeled COVID vaccine tweets used for training

## Project Structure

```
covid_django_project/
├── vaccine_sentiment_project/
│   ├── manage.py
│   ├── requirements.txt
│   ├── train_model.py              # Trains and exports model.pkl / vectorizer.pkl
│   ├── vaccination_tweets.csv       # Training dataset
│   ├── model.pkl                    # Pre-trained classifier
│   ├── vectorizer.pkl               # Fitted TF-IDF/vectorizer
│   ├── sentiment/                   # Main Django app
│   │   ├── views.py                 # Prediction logic + text cleaning
│   │   ├── urls.py
│   │   ├── models.py
│   │   └── templates/index.html
│   └── vaccine_sentiment_project/   # Django project settings
│       ├── settings.py
│       ├── urls.py
│       └── wsgi.py
└── README.md
```

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>/vaccine_sentiment_project
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   python -m textblob.download_corpora
   ```

4. **Run database migrations**
   ```bash
   python manage.py migrate
   ```

5. **Start the development server**
   ```bash
   python manage.py runserver
   ```

6. Visit `http://127.0.0.1:8000/` in your browser.

## Retraining the Model

To retrain the sentiment classifier on the dataset from scratch:

```bash
python train_model.py
```

This regenerates `model.pkl` and `vectorizer.pkl` from `vaccination_tweets.csv`.

## Notes

- `db.sqlite3` is excluded from version control and will be generated automatically after running migrations.
- NLTK stopwords are downloaded automatically on first run via `nltk.download('stopwords')` in `views.py`.

## License

This project is provided as-is for educational/demonstration purposes.
