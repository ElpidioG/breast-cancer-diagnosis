# Broward County Airbnb Market

What drives Airbnb prices and occupancy around Fort Lauderdale.

**Status:** in progress · Level 2 · cleaning, joins and maps · Project 4 of 10 in my [data analysis portfolio](https://github.com/ElpidioG/DataAnalysis)

## Business questions

1. What is the typical nightly price by neighborhood and room type?
2. How many listings belong to hosts with many properties?
3. Which features (bedrooms, reviews, superhost) go with higher prices?
4. Where are listings concentrated on the map?

## Features

- [ ] Clean prices stored as text (`$1,250.00`) into numbers
- [ ] Handle missing values and remove extreme outliers
- [ ] Merge listings with reviews to count reviews per month
- [ ] Median price by neighborhood and room type
- [ ] Share of listings owned by multi-listing hosts
- [ ] Interactive map of listings colored by price (Plotly)
- [ ] Summary of findings for a would-be host

## Dataset

- **Name:** [Inside Airbnb – Broward County, Florida](https://insideairbnb.com/get-the-data/)
- **Source:** Inside Airbnb
- **What's in it:** Listings, calendar and reviews for Broward County, updated quarterly
- The raw data is not committed to this repo. See [`data/README.md`](data/README.md) for how to download it.

## Tech stack

- Python 3
- pandas
- Plotly
- seaborn
- Jupyter

**Concepts:** Data cleaning, string-to-number conversion, outliers, `merge`, interactive maps

## Run locally

```bash
git clone https://github.com/ElpidioG/broward-airbnb-market-analysis.git
cd broward-airbnb-market-analysis
pip install -r requirements.txt
# download the dataset into data/ (see data/README.md)
jupyter notebook notebooks/analysis.ipynb
```

## Project structure

```
broward-airbnb-market-analysis/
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
