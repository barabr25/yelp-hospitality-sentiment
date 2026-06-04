# Yelp Hospitality Review Analysis

Sentiment and language analysis of **2.3M Yelp hospitality reviews** across five cities, using VADER sentiment scoring and word-frequency analysis to identify what actually drives negative customer experiences in the hospitality sector.

*Completed as a data challenge for FairwAI.*

## Overview

Star ratings tell you *that* a business is rated poorly, but not *why*. This project digs into the review text itself to surface the language patterns behind low ratings, compares rating behavior across cities, and pinpoints which categories and complaint types do the most reputational damage. The goal: turn millions of unstructured reviews into a short list of actionable insights a hospitality operator could act on.

## Dataset

Source: the [Yelp Open Dataset](https://www.yelp.com/dataset) (business + review JSON files).

Filtered to hospitality businesses (hotels, restaurants, bars, nightlife, spas, food) in **Philadelphia, Nashville, Tampa, Indianapolis, and Edmonton**.

> **Note:** the raw Yelp JSON files are large and are not included in this repo (see `.gitignore`). Download them from the link above and update the data path at the top of the notebook to run it.

## Approach

- Streamed and filtered the multi-GB business and review JSON files to the five target cities, then to hospitality categories.
- Merged review text with business metadata (category, city, star rating, location).
- Scored sentiment with **VADER** on a 100K representative sample (full-corpus scoring is computationally expensive; the sample preserves the city-level signal).
- Built a **sentiment-vs-rating discrepancy** metric to detect where review tone and star ratings diverge.
- Ran **word-frequency analysis** contrasting 1–2 star and 4–5 star reviews to isolate the language most associated with bad experiences, then measured negative-word frequency per city.

## Key Findings

1. **"Rude" is the dominant complaint word everywhere.** Across all five cities, "rude" appears 2–2.8x per 10,000 words in negative reviews — far more than "filthy" or "disgusting." The biggest driver of reputational damage is *staff interaction*, not physical conditions.

2. **Hotels are the lowest-rated category in every city.** Philadelphia hotels average ~2.98 stars (the lowest city-category combination in the dataset), and hotels consistently underperform restaurants, spas, and bars everywhere — pointing to systemic service or value issues in accommodations.

3. **Edmonton rates lower but complains less harshly.** Edmonton's average hospitality rating (3.63) sits ~0.2 stars below the US cities, yet it has the *lowest* frequency of hostile words like "rude" and "refused" — suggesting reviewers there apply stricter rating standards rather than venting in the text.

## Tech Stack

Python · pandas · VADER (vaderSentiment) · matplotlib · seaborn

## Repository Structure

```
yelp-hospitality-sentiment/
├── FairwAI_challenge.ipynb   # full analysis
├── reports/figures/          # generated charts
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

1. Download the [Yelp Open Dataset](https://www.yelp.com/dataset) and place the JSON files in a local data folder.
2. Update `DATA_PATH` at the top of the notebook.
3. Install dependencies: `pip install -r requirements.txt`
4. Run `FairwAI_challenge.ipynb` top to bottom.
