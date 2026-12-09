# INVESTHIC: Where Financial Return Meets Social Responsibility

**AI4ALL Ignite AI/ML Fellowship capstone (Oct 2025 to Mar 2026)**

INVESTHIC uses Natural Language Processing (NLP) to turn unstructured financial news into ESG (Environmental, Social, Governance) signals, so investors can check whether a company's public story lines up with ethical and sustainable practices.

The full pipeline is in [`INVESTHIC.ipynb`](INVESTHIC.ipynb).

## Problem Statement

Investors increasingly care about the social and environmental impact of what they own, but those qualities are hard to measure. ESG ratings are often opaque, and news coverage skews toward large companies. INVESTHIC explores how public text data can be turned into a transparent, explainable ESG signal.

## How the Pipeline Works

```mermaid
flowchart LR
    A[Kaggle datasets] --> B[Cleaning + EDA]
    B --> C[NLP features<br/>ESG keywords, TF-IDF + SVD]
    C --> D[Map headlines<br/>to companies]
    D --> E[Aggregate by<br/>company/date]
    E --> F[Merge ESG +<br/>financial data]
    F --> G{Price target<br/>available?}
    G -- yes --> H[LightGBM with<br/>time-series CV]
    G -- no --> I[Save feature table]
    F --> J[Gradio demo]
```

1. **Cleaning and EDA:** dedupes, renames and type-fixes three datasets (S&P 500 headlines 2008 to 2024, labeled financial news sentiment, and company ESG/financial performance), then cleans headline text with NLTK (lowercasing, stopwords, lemmatization) and charts distributions with seaborn.
2. **NLP feature engineering:** counts ESG keywords per headline across three pillars (environment: carbon, climate, emission...; social: diversity, labor, community...; governance: ethics, compliance, audit...), adds headline length, and builds TF-IDF vectors compressed to 50 components with Truncated SVD.
3. **Company mapping:** matches headlines to company names, first with literal matching and then fuzzy matching (rapidfuzz, score cutoff 78).
4. **Aggregation and merge:** rolls features up by company and date, then joins the ESG dataset.
5. **Modeling (optional):** if a price file is provided, it builds a 21-day forward return target and trains LightGBM with `TimeSeriesSplit` so the model never trains on future data.
6. **Demo:** a Gradio app where you type a company name and get its ESG score with a short rating note.

## What I Learned (honest status)

* **Company mapping was the bottleneck.** The S&P 500 headline dataset rarely names companies directly, so only about 0.76% of 18,153 headlines mapped to a company. The pipeline falls back to date-level features when coverage is under 10%, which means the company-level ESG merge was skipped in the final run.
* **No price target was connected yet**, so the LightGBM step is built and gated but did not train in the final run. The notebook saves a model-ready feature table instead.
* **The Gradio demo is a prototype.** It runs on the cleaned ESG company dataset with a placeholder score while the trained scoring model is still in progress.

## Next Steps

* Use a headline source with ticker tags (or named entity recognition) to raise company mapping coverage
* Add daily price data to create the forward-return target and train the model
* Replace the demo's placeholder score with model output and add a bias check across company size and sector

## Data Sources

* **Sentiment Analysis for Financial News:** [Kaggle Dataset](https://www.kaggle.com/datasets/ankurzing/sentiment-analysis-for-financial-news)
* **S&P 500 with Financial News Headlines (2008 to 2024):** [Kaggle Dataset](https://www.kaggle.com/datasets/dyutidasmahaptra/s-and-p-500-with-financial-news-headlines-20082024)
* **ESG and Financial Performance Dataset:** [Kaggle Dataset](https://www.kaggle.com/datasets/shriyashjagtap/esg-and-financial-performance-dataset)
* **Financial News Headlines** (explored early on): [Kaggle Dataset](https://www.kaggle.com/datasets/notlucasp/financial-news-headlines)

## Technologies Used

Python, pandas, NumPy, NLTK, scikit-learn (TF-IDF, Truncated SVD, TimeSeriesSplit), rapidfuzz, LightGBM, matplotlib, seaborn, Gradio, Google Colab

## Run It

1. Download the Kaggle CSVs above into a Google Drive folder.
2. Open `INVESTHIC.ipynb` in Google Colab and update the `os.chdir(...)` path in the first code cell.
3. Run all cells. The last cell launches the Gradio demo with a public share link.

## My Role

* **Data sourcing:** pulled together the Kaggle datasets for news, sentiment, and ESG performance
* **EDA:** explored coverage and sentiment patterns, including how heavily coverage leans toward large companies
* **Feature engineering:** built the ESG keyword, TF-IDF and company mapping steps that turn headlines into model-ready features
* **Modeling setup:** set up the LightGBM step with time-series cross validation
* **Demo:** built the Gradio prototype

## Author

**Glory Ndubuisi Oluavu** ([LinkedIn](https://www.linkedin.com/in/gloryuno)), built with a teammate during the AI4ALL Ignite Accelerator.
