# TruthLens — ML-Based News Veracity & Misinformation Detection System

An end-to-end, interpretable Machine Learning and NLP system that classifies news headlines and articles as **Likely Real**, **Likely Fake**, or **Uncertain**, complete with confidence scores and plain-language linguistic explanations.

---

## Project Overview

| Project | Definition | ML & NLP Techniques |
| :--- | :--- | :--- |
| **TruthLens** | Classify news articles as genuine or fake using textual content, subword patterns, stylometry, and claim indicators with human-readable explanations. | **TF-IDF (Word & Char), Stylometry, Linear SVM (Calibrated), Random Forest, XGBoost** |

---

## System Architecture

```
                       ┌────────────────────────┐
                       │ Raw Headline & Article │
                       └───────────┬────────────┘
                                   │
           ┌───────────────────────┴───────────────────────┐
           ▼                                               ▼
┌──────────────────────┐                      ┌───────────────────────────┐
│   Text Preprocessing │                      │   Linguistic Feature      │
│  (Clean & Normalize) │                      │       Extractor (12)      │
└──────────┬───────────┘                      │  - Exclamation Density    │
           ▼                                  │  - ALL CAPS Word Ratio    │
┌──────────────────────┐                      │  - Lexical Diversity(TTR) │
│ TF-IDF Vectorization │                      │  - Sensationalist Cues    │
│ - Word (1, 2)-grams  │                      │  - Extraordinary Claims   │
│ - Char (3, 4)-grams  │                      │  - Unverified Attribution │
└──────────┬───────────┘                      └─────────────┬─────────────┘
           │                                                │
           └───────────────────────┬────────────────────────┘
                                   ▼
                      ┌───────────────────────┐
                      │ Combined FeatureUnion │
                      └───────────┬───────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          ▼                       ▼                       ▼
    ┌───────────┐          ┌──────────────┐         ┌─────────────┐
    │    SVM    │          │Random Forest │         │   XGBoost   │
    │ (Linear + │          │  (Bagging    │         │ (Gradient   │
    │Calibrated)│          │   Ensemble)  │         │  Boosting)  │
    └─────┬─────┘          └──────┬───────┘         └──────┬──────┘
          └───────────────────────┼───────────────────────┘
                                  ▼
                 ┌─────────────────────────────────┐
                 │  Veracity Verdict + Confidence  │
                 │  & "Why This Result?" Reasons   │
                 └─────────────────────────────────┘
```

---

## Key Features

- **Multi-View Feature Engineering (`FeatureUnion`)**: Combines Word TF-IDF `(1, 2)`, Character TF-IDF `(3, 4)`, and 12 scaled stylometric & claim features (`MaxAbsScaler`).
- **3 Benchmarked ML Models**: Compares **Linear SVM (with Platt-scaling calibration)**, **Random Forest**, and **XGBoost**, selecting the champion by Macro F1 score.
- **Explainable Predictions**: Displays `Likely Fake`, `Likely Real`, or `Uncertain` (`< 60%` confidence) alongside calibrated confidence bars and 3–5 plain-English feature indicators.
- **Interactive Streamlit Dashboard**: Includes Single Article Scanner (with 3 quick-fill examples), Batch CSV/TSV Auditor, and Algorithm Benchmarks.
- **FastAPI REST API & CLI**: Includes `api.py` and `predict.py` for automated inference.

---

## Project Location & Structure

The TruthLens application lives in [`apps/fake-news-detector/`](apps/fake-news-detector/):

```text
apps/fake-news-detector/
├── app.py                     # Streamlit web dashboard
├── api.py                     # FastAPI REST service
├── train.py                   # Model training & benchmark CLI
├── predict.py                 # Single-article CLI inference
├── requirements.txt           # Python dependencies
├── dataset/
│   ├── sample_articles.csv    # Curated news dataset
│   └── loader.py              # CSV/TSV dataset loader
├── src/
│   ├── preprocessor.py        # Text cleaning & normalization
│   ├── features.py            # TF-IDF + 12 stylometric/claim features
│   ├── models.py              # Calibrated Linear SVM, Random Forest, XGBoost
│   ├── evaluator.py           # Classification metrics & benchmark formatting
│   └── pipeline.py            # End-to-end training, persistence & explainability
├── artifacts/                 # Serialized .joblib models & benchmark metadata.json
└── tests/                     # Unit and integration tests
```

---

## Quickstart

```bash
cd apps/fake-news-detector
pip install -r requirements.txt
streamlit run app.py
```

- **Train / Benchmark Models:** `python train.py`
- **FastAPI Server:** `uvicorn api:app --reload --port 8000`
- **Deploy on Streamlit Community Cloud:** Set **Main file path** to `apps/fake-news-detector/app.py`.
