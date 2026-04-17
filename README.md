# Trustpilot NLP Analysis: Sentiment & Topic Modeling

## Project Overview

This project performs an end-to-end **Natural Language Processing (NLP) analysis** on a large dataset of Trustpilot reviews (123K reviews across 1,680 companies and 22 industries).

The main goal is to extract **actionable insights for Customer Experience (CX)** by analyzing:
- Customer sentiment (positive / negative / neutral)
- Main discussion topics in reviews
- Sentiment distribution across topics
- Comparison between a selected company and its competitors

The final objective is to transform unstructured text data into **business insights that support decision-making**.

---

## Objectives

The analysis aims to answer the following business questions:

1. Are most reviews positive or negative? How does this compare with competitors?
2. What are the main topics customers talk about?
3. How does sentiment vary across different topics?
4. In which areas does the company outperform or underperform competitors?
5. What actionable improvements can be identified?

---

## Dataset

The dataset contains:
- 123,181 Trustpilot reviews
- 1,680 companies
- 22 industry categories

Selected columns:
- category: Industry sector  
- company: Company name  
- description: Company description  
- title: Review title  
- review: Full review text  
- stars: Rating (1–5)

---

## Methodology

The project follows a structured NLP pipeline:

### 1. Data Cleaning
- Lowercasing text
- Removing URLs, numbers, punctuation
- Removing stopwords
- Text normalization

### 2. Exploratory Data Analysis (EDA)
- Review length distribution
- Word frequency analysis
- WordCloud visualization

### 3. Sentiment Analysis
- VADER SentimentIntensityAnalyzer
- Compound score computation
- Labeling: positive / negative / neutral

### 4. Topic Modeling
- TF-IDF vectorization
- Non-negative Matrix Factorization (NMF)
- Topic interpretation via top keywords

### 5. Topic-Sentiment Analysis
- Sentiment distribution per topic
- Company vs competitor comparison

### 6. Visualization
- Histograms
- WordClouds
- Bar charts
- Radar charts for topic comparison

---

## Technologies Used

- Python
- Pandas / NumPy
- Matplotlib / Seaborn
- NLTK (VADER)
- Scikit-learn (TF-IDF, NMF)
- WordCloud
- UMAP / HDBSCAN (optional exploration)
- Transformers (for potential extensions)

---

## Key Insights

- Customer sentiment can be effectively quantified using NLP techniques.
- Topic modeling reveals clear patterns in customer complaints and praise.
- Delivery, support, and billing are often the most discussed areas.
- Comparing sentiment by topic highlights specific strengths and weaknesses versus competitors.
- Visual tools (WordClouds, radar charts) help translate NLP results into business insights.


## Future Improvements

- Use transformer-based topic modeling (BERTopic)
- Deploy interactive dashboard (Power BI / Streamlit)
- Automate competitor benchmarking
- Add multilingual sentiment detection

---

## Author

Project developed as part of a Data Science / NLP learning project focused on real-world customer experience analytics.
