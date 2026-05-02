# Milestone 1: Project Initial Setup

**Course:** INSY-4431 / ISGB-7978 Web Analytics — Spring 2026
**University:** Fordham University
**Submitted:** Week 8 (~March 17, 2026)

---

## 1. Problem Statement

Large technology companies regularly discontinue products, and these decisions carry real consequences for brand reputation and user trust. When a product is shut down, some user communities react with frustration, while others accept the change with minimal backlash. Understanding what drives these different reactions can help companies make better-informed discontinuation decisions.

This project asks: **which of Google's discontinued products could have been sunset with the least reputational damage — and what does public sentiment data reveal about why each product failed?**

---

## 2. Research Questions

1. Did consumer sentiment on YouTube change significantly after each product's discontinuation announcement?
2. Which product aspects (quality, demand, pricing, adoption, innovation) were most criticized?
3. What keywords and topics dominated discussion before versus after discontinuation?
4. How are the key concepts in each product's discussions structurally connected (network analysis)?

---

## 3. Products Under Analysis

| Product | Discontinuation | Reason for Selection |
|---------|----------------|----------------------|
| **Google Stadia** | January 2023 | Recent shutdown; large YouTube community; full-refund policy makes it an interesting control case |
| **Google Glass** | 2015 (consumer) | Long post-shutdown history; strong privacy narrative; frequently compared to Apple Vision Pro |
| **Google+** | April 2019 | Forced YouTube integration created unique sentiment dynamics; strong nostalgia signal |

---

## 4. Data Collection Plan

- **Source:** YouTube public comment sections via YouTube Data API
- **Time windows:** Comments from videos published *before* and *after* each discontinuation date
- **Volume target:** 500–700 comments per product per time period
- **Storage:** Raw CSV files per product per period (`old_*_raw.csv`, `recent_*_raw.csv`)

---

## 5. Analysis Pipeline (Planned)

| Step | Method | Output |
|------|--------|--------|
| Data Cleaning | Python (pandas, regex) | Cleaned CSVs with word count |
| Sentiment Scoring | TextBlob polarity | Per-comment polarity scores |
| Statistical Testing | Independent samples t-test (scipy) | Significance of sentiment shift |
| Keyword Analysis | TF-IDF (scikit-learn) | Top keywords per product per period |
| Network Analysis | NetworkX + Gephi | Co-occurrence network (nodes, edges) |
| Aspect Sentiment | langextract + Gemini API | Aspect-level sentiment triples |
| Dashboard | Streamlit | Interactive visualization app |

---

## 6. Repository Structure

The project is hosted at:
[github.com/natebowden32-maker/group-2-web-analytics](https://github.com/natebowden32-maker/group-2-web-analytics)

Key files initialized at this milestone:
- `/src/` — dashboard scaffold
- `requirements.txt` — project dependencies
- `.env.example` — API key configuration template
- Raw data CSV files for all three products

---

## 7. Team Responsibilities

| Member | Assigned Tasks |
|--------|---------------|
| Honglin Zhao | Statistical analysis, TF-IDF, Gephi network, ABSA pipeline, report writing |
| Nate Bowden | Problem statement, research question definition, general sentiment analysis |
| *(Member 3)* | YouTube API scraping for all three products |
| *(Member 4)* | Streamlit dashboard development, data cleaning |

---

## 8. Risks and Mitigations

| Risk | Mitigation |
|------|-----------|
| YouTube API rate limits | Implement retry logic; cache raw results immediately |
| Insufficient comment volume for older products (Google+) | Broaden search terms; include reaction videos |
| Gemini API cost for ABSA at scale | Sample 150 comments (25 per product per period) |
| Sarcasm in comments reducing sentiment accuracy | Provide few-shot sarcasm examples in ABSA prompts |
