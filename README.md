# Breast Cancer Diagnosis

Can measurements of cell nuclei from a biopsy image tell a benign tumor from a malignant one?

**Status:** in progress · Level 2 · cleaning and first ML models · Project 4 of 10 in my [data analysis portfolio](https://github.com/ElpidioG/DataAnalysis)

## Business questions

1. How do benign and malignant tumors differ in size, shape and texture of the cell nuclei?
2. Which features separate the two groups best?
3. How accurately can a simple model classify a tumor?
4. What does a false negative cost here, and how do we reduce it?

## Features

- [ ] Explore the 30 features and the class balance
- [ ] Compare benign vs malignant distributions (box and violin plots)
- [ ] Correlation heatmap and removal of redundant features
- [ ] Train/test split and feature scaling
- [ ] Logistic regression baseline
- [ ] Confusion matrix, precision, recall and ROC curve
- [ ] Plain-language summary focused on recall (missed cancers)

## Dataset

- **Name:** [Breast Cancer Wisconsin (Diagnostic)](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)
- **Source:** UCI Machine Learning Repository
- **What's in it:** 569 biopsies with 30 measurements of cell nuclei each
- The raw data is not committed to this repo. See [`data/README.md`](data/README.md) for how to download it.

## Tech stack

- Python 3
- pandas
- seaborn
- scikit-learn
- Jupyter

**Concepts:** EDA by class, feature scaling, train/test split, logistic regression, confusion matrix, recall vs precision

## Run locally

```bash
git clone https://github.com/ElpidioG/breast-cancer-diagnosis.git
cd breast-cancer-diagnosis
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/analysis.ipynb
```

## Project structure

```
breast-cancer-diagnosis/
├── data/               # raw data (downloaded, not committed)
├── notebooks/
│   └── analysis.ipynb  # the full analysis, step by step
├── images/             # charts used in this README
├── requirements.txt
└── README.md
```

## Key findings

_To be written when the analysis is finished: the 3–5 most important insights, each with a chart._

## What I learned

_To be written when the project is finished._

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
