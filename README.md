# NLP Final Project - DrugLens: Drug Review Side-Effect & Effectiveness Analyzer

NLP on the UCI Drug Review Dataset (Drugs.com, about 215,000 patient reviews): sentiment classification with
TF-IDF + Logistic Regression, side-effect extraction with spaCy, condition-level complaint themes, and a
multi-page website built from plain HTML and CSS and served by Flask.

## Run the website
    pip install -r requirements.txt
    python app.py            # open http://127.0.0.1:5000

It works straight away using the 400-review sample in data/. For a model trained on the full data, put
drugsComTrain_raw.tsv and drugsComTest_raw.tsv in data/ (see data/README.md) and run:

    python -m drugnlp.cli savemodel --train data/drugsComTrain_raw.tsv

then restart `python app.py`; it loads model.joblib automatically.

## Reproduce the metrics
    python -m drugnlp.cli train  --train data/drugsComTrain_raw.tsv --test data/drugsComTest_raw.tsv
    python -m drugnlp.cli themes --data data/drugsComTrain_raw.tsv --top 8

## Method
- **Cleaning:** rows with scraping artifacts or no condition are dropped, HTML escapes are decoded.
- **Labels:** rating 7 or more is positive, 4 or less is negative, 5-6 is left out.
- **Models:** TF-IDF (1-2 grams) with Logistic Regression, compared with a structured-features model and a
  majority baseline on the dataset's own test split.
- **Side effects:** spaCy PhraseMatcher over a lexicon of common adverse effects, skipping negations ("no nausea").
- **Themes:** weighted log-odds with an informative prior (Monroe, Colaresi & Quinn, 2008).

## Results (test split, 48,438 reviews)
| Model | Accuracy | Macro-F1 | ROC-AUC |
|---|---|---|---|
| Majority baseline | 0.724 | 0.420 | 0.500 |
| Structured features only | 0.725 | 0.453 | 0.707 |
| Text (TF-IDF) | 0.904 | 0.876 | 0.954 |
| Text + structured | 0.906 | 0.877 | 0.957 |

## Limitations
Reviews are self-selected and polarised, the neutral band is dropped, the classifier is a linear bag-of-words
model, distinctive terms are not causal evidence, and the data is from roughly 2008-2017. Not medical advice.

## Structure
    app.py            Flask: serves frontend/ and the /api/analyze endpoint
    frontend/         index, analyze, conditions, results, about (.html) + style.css + analyze.js
    drugnlp/          load, features, model, themes, adr (side effects), cli
    results/          saved metrics and complaint themes (JSON)
    data/             sample reviews and dataset instructions
    tests/            python -m pytest -q

## References
- Kallumadi, S. & Grässer, F. (2018). Drug Review Dataset (Drugs.com). UCI Machine Learning Repository. https://doi.org/10.24432/C5SK5S
- Gräßer, F. et al. (2018). Aspect-Based Sentiment Analysis of Drug Reviews Applying Cross-Domain and Cross-Data Learning. DH '18.
- Monroe, B. L., Colaresi, M. P., Quinn, K. M. (2008). Fightin' Words. Political Analysis.
# Drug-Review-Side-Effect-Effectiveness-Analyzer
