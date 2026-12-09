# INVESTHIC: Where Financial Return Meets Social Responsibility

**AI4ALL Ignite AI/ML Fellowship capstone (Oct 2025 to Mar 2026)**

During the AI4ALL Ignite Accelerator, we developed "INVESTHIC," a project leveraging Natural Language Processing (NLP) to promote ethical trading. This system analyzes unstructured public data to create a transparent ESG scoring framework, utilizing supervised machine learning to empower data-driven financial decisions.

## Problem Statement

In today's financial landscape, investors and consumers are increasingly conscious of their impact on society and the planet, yet quantifying these qualitative factors is difficult due to lack of transparency and potential bias. This project addresses the need to mitigate negative technology impacts by creating a tool that allows investors to quantitatively assess the ethical and sustainable impact of their portfolios, ensuring their capital supports responsible business practices.

## Key Results

1. **Developed a Dynamic ESG Framework:** Created a model to systematically analyze high-volume, unstructured public data (news and reports) to generate transparent ESG scores.
2. **Mitigated Data Bias:** Identified and addressed sources of bias such as media overrepresentation of large corporations and regional sentiment differences to ensure fairness in scoring.
3. **Quantified Ethical Impact:** Transformed qualitative unstructured data into a clear ethical report index, enabling investors to verify if their investments align with sustainable practices.

## Methodologies

To accomplish this, we employed **Supervised Learning** algorithms and **Natural Language Processing (NLP)** techniques to process vast amounts of publicly available information, including news articles and social media. The system was designed to filter this unstructured data and apply a scoring framework while actively correcting for potential biases in media coverage and sentiment.

## Data Sources

* **Financial News Headlines:** [Kaggle Dataset](https://www.kaggle.com/datasets/notlucasp/financial-news-headlines)
* **Sentiment Analysis for Financial News:** [Kaggle Dataset](https://www.kaggle.com/datasets/ankurzing/sentiment-analysis-for-financial-news)
* **S&P 500 with Financial News Headlines:** [Kaggle Dataset](https://www.kaggle.com/datasets/dyutidasmahaptra/s-and-p-500-with-financial-news-headlines-20082024)
* **ESG and Financial Performance Dataset:** [Kaggle Dataset](https://www.kaggle.com/datasets/shriyashjagtap/esg-and-financial-performance-dataset)

## Technologies Used

* Python
* Natural Language Processing (NLP)
* Supervised Machine Learning
* Pandas
* Gradio (interactive demo)

## My Role

I worked across the full model pipeline:

* **Data sourcing:** pulled together the four Kaggle datasets above (financial news, sentiment, S&P 500 headlines, and ESG performance data)
* **EDA:** explored coverage and sentiment patterns to find bias sources like the media overrepresentation of large corporations
* **Feature engineering:** turned unstructured headlines and reports into model-ready features
* **Model tuning:** trained and tuned the supervised model with fairness in mind
* **Demo:** shipped the model as an interactive Gradio demo

## Author

**Glory Ndubuisi Oluavu** ([LinkedIn](https://www.linkedin.com/in/gloryuno)), built with a teammate during the AI4ALL Ignite Accelerator.
