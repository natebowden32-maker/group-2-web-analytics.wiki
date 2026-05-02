# Group 2 – Web Analytics Project

## Google Discontinued Products: Consumer Sentiment Analysis

This project analyzes how public sentiment toward three discontinued Google products shifted over time, using YouTube comment data collected before and after each product's shutdown.

**Products analyzed:** Google Stadia · Google Glass · Google+

**Core research question:** Did consumer sentiment change significantly after Google announced the discontinuation of these products — and what specific aspects drove user satisfaction or dissatisfaction?

---

## What We Built

A full end-to-end analytics pipeline:

- **Web scraping** — YouTube comments collected for all three products across two time windows (before and after discontinuation)
- **Data cleaning** — deduplication, text normalization, date parsing, era labeling
- **Sentiment analysis** — TextBlob polarity scoring with independent samples t-tests
- **TF-IDF keyword analysis** — most distinctive terms per product per time period (Lecture 4)
- **Co-occurrence network** — keyword network analysis exported for Gephi, with centrality measures via NetworkX (Lectures 8 & 9)
- **Aspect-Based Sentiment Analysis (ABSA)** — langextract + Gemini API, extracting sentiment across 5 product aspects (Lecture 11)
- **Interactive dashboard** — Streamlit app visualizing all findings

---

## Key Findings

- Sentiment dropped significantly after discontinuation for Google Glass (p=0.016) and Google+ (p=0.016), but not Stadia — likely because Google offered full refunds to Stadia users
- **"Remember"** is the #1 post-discontinuation keyword across all three products, reflecting nostalgia as the dominant emotional response
- **Product Quality** is the most criticized aspect (77 negative vs. 36 positive mentions)
- **Timing/Innovation** is the only aspect with net positive sentiment — users consistently acknowledged these products were ahead of their time

---

## Project Milestones

| Milestone | Description | Wiki Page |
|-----------|-------------|-----------|
| Milestone 0 | Group Formation | [View](Milestone-0:-Group-Formation) |
| Milestone 1 | Project Initial Setup | [View](Milestone-1:-Project-Initial-Setup) |
| Milestone 2 | Data Source & Collection | [View](Milestone-2:-Data-Source-and-Collection) |
| Milestone 2 | System Design Document | [View](Milestone-2:-System-Design-Document) |
| Milestone 3 | Analysis Report (Text Analysis) | [View](Milestone-3:-Analysis-Report-(Text-Analysis)) |
| Milestone 4 | Final Report & Presentation | *(coming May 5)* |

---

## Repository

All code, data, and outputs: [github.com/natebowden32-maker/group-2-web-analytics](https://github.com/natebowden32-maker/group-2-web-analytics)
