# Consumer Sentiment Analysis for Google Product Discontinuation Decisions

## 1. Introduction

This project analyzes how public sentiment toward three discontinued Google products — **Google Stadia**, **Google Glass**, and **Google+** — shifted over time, specifically before and after each product's discontinuation announcement. The system integrates YouTube data collection, text preprocessing, multi-layered sentiment analysis, and interactive dashboard visualization into a unified analytics pipeline.

The core research question: *Did consumer sentiment shift significantly after Google announced the discontinuation of these products, and what specific aspects drove user satisfaction or dissatisfaction?*

## 2. Data Collection

Data is collected using a YouTube comment scraping pipeline. For each of the three products, comments are gathered from two time windows — before and after the discontinuation date — to enable temporal comparison. Raw data is stored as CSV files (`old_*_raw.csv` and `recent_*_raw.csv`) in the repository.

## 3. Data Cleaning

A preprocessing pipeline standardizes and denoises the raw comment data:
- Removes duplicate comments
- Strips URLs and HTML tags
- Removes emoji characters
- Filters out very short comments (under 5 words)
- Parses and standardizes dates
- Labels each comment as `before_discontinuation` or `after_discontinuation`

Cleaned datasets are exported per product for downstream analysis.

## 4. Sentiment Analysis

Two layers of sentiment analysis are applied:

**General Sentiment (TextBlob):** Each comment is scored on a continuous polarity scale from -1 (very negative) to +1 (very positive). Comments are categorized as Positive (>0.05), Neutral (-0.05 to 0.05), or Negative (<-0.05). Independent samples t-tests are used to compare mean polarity before vs. after discontinuation.

**Aspect-Based Sentiment Analysis (ABSA):** Using `langextract` with the Gemini API, comments are analyzed at the aspect level across five dimensions: Product Quality, Market Demand, Adoption Ability, Timing/Innovation, and Price/Value. Few-shot examples including sarcasm handling are provided to improve accuracy.

## 5. Text and Network Analysis

**TF-IDF:** Scikit-learn TF-IDF with unigrams and bigrams extracts the most distinctive keywords per product per time period, revealing how the dominant discussion topics shift after discontinuation.

**Co-occurrence Network:** A keyword co-occurrence network is built for each product using the top 30 keywords. Nodes represent keywords; edges represent co-occurrence within the same comment (minimum 3 times). The network is exported for Gephi visualization and analyzed using NetworkX for centrality measures (degree and betweenness).

## 6. Dashboard Design

The dashboard is implemented using Streamlit and provides:
- Sentiment breakdowns by product and time period
- Polarity distribution charts
- T-test results and statistical significance indicators
- ABSA aspect-level sentiment charts
- Before/after sentiment comparison visualizations

## 7. System Architecture

The pipeline consists of four layers:
- **Data Layer:** YouTube scraping and CSV storage
- **Processing Layer:** Text cleaning and normalization
- **Analytics Layer:** TextBlob scoring, t-tests, TF-IDF, Gephi network, ABSA with langextract
- **Presentation Layer:** Streamlit dashboard

## 8. Limitations

- Data is limited to YouTube comments, which may not represent all user segments
- TextBlob polarity scoring does not handle sarcasm well without additional prompting
- Gemini API rate limits require retry logic for large-scale ABSA extraction
- Gephi network analysis is based on comment-level co-occurrence, not semantic proximity

## 9. Conclusion

This project demonstrates how an integrated NLP pipeline can surface meaningful shifts in consumer sentiment around product lifecycle events. By combining statistical testing, keyword analysis, network analysis, and LLM-based aspect extraction, the system provides a multi-dimensional view of why users responded the way they did to Google's discontinuation decisions.