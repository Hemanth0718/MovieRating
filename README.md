# NLP-Based App Rating Prediction

## Problem Overview
This project focuses on predicting user star ratings (1–5) for a Google Play Store application using user review data.  
The task is framed as a **multi-class text classification** problem, where Natural Language Processing (NLP) techniques are applied to extract meaningful features from review text.

The evaluation metric used is **Weighted F1-score**, which is suitable due to class imbalance in ratings.

---

## Dataset
- **Training Data:** Contains review text, review title, and corresponding star ratings
- **Test Data:** Contains review text and review title (no ratings)
- **Output:** `predictions.csv` with columns: id, star_rating

---

## Approach

### 1. Text Preprocessing
- Combined review title and review text
- Converted text to lowercase
- Removed URLs, numbers, and special characters
- Removed stopwords
- Applied lemmatization
- Performed light cleaning to preserve semantic meaning

---

### 2. Feature Extraction
Two TF-IDF based representations were used:

- **Word-level TF-IDF**
- Unigrams and bigrams
- Captures semantic meaning and phrase-level sentiment

- **Character-level TF-IDF**
- Character n-grams (3–5)
- Robust to spelling errors, informal language, and noisy reviews

---

### 3. Modeling
- Model used: **Linear Support Vector Machine (Linear SVM)**
- Applied `class_weight='balanced'` to handle rating imbalance
- Trained two separate models:
- Word TF-IDF + Linear SVM
- Character TF-IDF + Linear SVM

---

### 4. Ensemble Strategy
- Predictions from word-level and character-level models were averaged
- Final star rating was obtained by rounding the averaged predictions
- This ensemble approach improves generalization and robustness

---

### 5. Evaluation
- Internal validation performed using stratified splits
- Primary metric: **Weighted F1-score**
- Linear SVM consistently outperformed Logistic Regression during validation

---

## How to Run the Project

1. Install dependencies: pip install -r requirements.txt

2. Place train.csv and test.csv in the project root

3. Run the notebook: src/train.ipynb

4. Output file generated: predictions.csv

Author

Hemanth R