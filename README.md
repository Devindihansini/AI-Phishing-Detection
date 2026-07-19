# AI-Based Phishing Email Detection

## Project Overview

This project detects phishing emails using classical Machine Learning and NLP techniques. Emails are classified as either **phishing** or **legitimate** based on their textual content, following a full pipeline from raw text to a trained, evaluated classifier.

Developed for the **IT41043 – Intelligent Systems** module, Faculty of Information Technology, Horizon Campus (Academic Year 2026), Milestone 2: Methodology and Data Description.

---

## Objectives

- Detect phishing emails automatically from raw email text.
- Compare a baseline model (Logistic Regression) against a proposed model (Random Forest) on identical data and conditions.
- Evaluate both models using a rigorous, imbalance-aware metric suite.
- Validate results using Stratified 5-Fold Cross-Validation and a Wilcoxon Signed-Rank significance test.

---

## Dataset

| | |
|---|---|
| **Name** | Phishing and Legitimate Emails Dataset |
| **Source** | Kaggle (public, de-identified) |
| **Size** | 9,998 emails (after de-duplication) |
| **Classes** | `0` = Legitimate (3,998 / 39.99%) · `1` = Phishing (6,000 / 60.01%) |

The raw file also contains `phishing_type`, `severity`, and `confidence` metadata columns. **These are excluded from the feature set** used for training — they are used only during exploratory analysis to sanity-check that the label column is internally consistent, and are noted as a leakage risk to keep guarding against in later milestones.

> **Note on the results:** both models achieve 1.000 across every metric on this dataset. Investigation showed the corpus is template-generated with a small number of class-specific lexical markers (e.g., the token `keywords` appears in exactly 6,000 emails — precisely the phishing count), which makes the task close to linearly separable. This is documented as a limitation, not presented as evidence the models are production-ready. See the Milestone 2 report for the full discussion.

---

## Data Preprocessing

Applied uniformly to every email before feature extraction:

- Lowercasing
- URL removal
- HTML tag removal
- Email address removal
- Number removal
- Punctuation removal
- Extra-whitespace removal
- Tokenisation
- Stopword removal (NLTK)
- Lemmatisation (NLTK `WordNetLemmatizer`)

Cleaned output is persisted as `clean_phishing_dataset.csv` for full reproducibility.

---

## Exploratory Data Analysis (EDA)

- Label distribution
- Email length distribution (overall and by class)
- Word cloud (overall and phishing-only)
- Most common words / frequency analysis

---

## Feature Engineering

**TF-IDF (Term Frequency–Inverse Document Frequency)**

| Parameter | Value |
|---|---|
| `max_features` | 5000 |
| `ngram_range` | (1, 2) |
| `min_df` | 2 |
| `max_df` | 0.95 |

---

## Machine Learning Models

| Role | Model | Key parameters |
|---|---|---|
| Baseline | Logistic Regression | `max_iter=1000`, `random_state=42` |
| Proposed | Random Forest Classifier | `n_estimators=200`, `random_state=42`, `n_jobs=-1` |

Both models are trained on identical TF-IDF features and an identical stratified 80/20 train-test split (`random_state=42`), so any performance difference is attributable to the model rather than the data.

---

## Evaluation

**Metrics:** Accuracy, Precision, Recall, F1-Score, ROC-AUC, Confusion Matrix

**Validation:** Stratified 5-Fold Cross-Validation

**Statistical test:** Wilcoxon Signed-Rank Test (paired fold accuracies, LR vs. RF)

### Results (held-out test set, n = 2,000)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression (baseline) | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| Random Forest (proposed) | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |

5-Fold CV: both models scored 1.000 on every fold. Wilcoxon test: statistic = 0.0, p = 1.0 (degenerate — no measurable difference, since every paired fold score is identical).

---

## Project Structure

```
AI-Phishing-Detection/
│
├── data/
│   └── phishing_and_legitimate_emails.csv
│
├── notebook/
│   └── AI_Phishing_Detection.ipynb
│
├── requirements.txt
│
├── README.md
│
└── .gitignore
```

---

## Getting Started

```bash
git clone https://github.com/<your-username>/AI-Phishing-Detection.git
cd AI-Phishing-Detection
pip install -r requirements.txt
```

Open `notebook/AI_Phishing_Detection.ipynb` in Jupyter or Google Colab and run all cells in order. NLTK will download its `stopwords`, `punkt`, and `wordnet` corpora on first run.

---

## Technologies Used

- Python
- Google Colab
- Pandas, NumPy
- Scikit-learn
- NLTK
- Matplotlib, Seaborn
- WordCloud
- SciPy

---

## Roadmap

- [x] Data cleaning, EDA, and TF-IDF feature engineering
- [x] Baseline (Logistic Regression) and proposed (Random Forest) models
- [x] Stratified 5-Fold CV and Wilcoxon significance testing
- [ ] Re-validate on a second, less templated phishing-email dataset
- [ ] Save trained models (`models/*.pkl`) ahead of Milestone 4
- [ ] Expand feature set / explore transformer-based embeddings

---

## Authors

Horizon Campus — Faculty of Information Technology
IT41043 – Intelligent Systems, Academic Year 2026

## License

Academic coursework project — not licensed for production or commercial use.