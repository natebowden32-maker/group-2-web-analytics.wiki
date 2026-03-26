Consumer Sentiment Analysis for Product Discontinuation Decisions
1. Introduction
This project analyzes the factors driving the discontinuation of Sony products by combining consumer sentiment analysis with a structured analytics pipeline. The system integrates data collection, cleaning, sentiment modeling, and visualization into a decision-support framework. This project extends beyond traditional sentiment analysis by operationalizing insights into a repeatable system using Python and a Streamlit dashboard.
2. Data Collection
Data is collected using a scraping pipeline that extracts product reviews and metadata. The raw data is stored in CSV format (sony_raw_data.csv) to support downstream processing and scalability. The modular design allows for future integration of APIs and additional data sources.
3. Data Cleaning
A preprocessing pipeline standardizes text, removes noise, and ensures consistency across records. The cleaned dataset (sony_cleaned_data.csv) improves sentiment accuracy and reliability of analysis.
4. Sentiment Analysis
Sentiment analysis classifies reviews into positive, neutral, and negative categories. Outputs are structured for aggregation at product and feature levels, enabling deeper insights.
5. Feature-Level Insights
Feature-level sentiment mapping identifies drivers of customer satisfaction and dissatisfaction, such as battery life or durability. This supports root-cause analysis.
6. Dashboard Design
The dashboard is implemented using Streamlit and integrates Plotly visualizations. It includes KPI metrics, product comparisons, feature insights, and a decision-support layout. Caching ensures efficient data loading and responsiveness.
7. Decision Framework
The system evaluates sentiment score, feature weaknesses, consumer language intensity, and backlash risk to guide discontinuation decisions. This ensures decisions incorporate both financial and customer perception factors.
8. System Architecture
The architecture consists of four layers: Data Layer (scraping and storage), Processing Layer (cleaning), Analytics Layer (sentiment modeling), and Presentation Layer (dashboard visualization). This modular design supports scalability and maintainability.
9. Limitations
Limitations include reliance on CSV storage, limited scalability of scraping scripts, basic sentiment models, and lack of full automation.
10. Future Improvements
Future enhancements include pipeline automation, API integration, advanced NLP models, database integration, enhanced dashboard interactivity, and predictive analytics.
11. Conclusion
This project demonstrates how an integrated analytics system can support strategic product decisions by transforming consumer feedback into actionable insights.
