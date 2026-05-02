# Text Analysis Report — Phase 2: Milestone 3

## Google Discontinued Products: Sentiment & Text Analysis

---

### Google Stadia — Text Analysis

TF-IDF keyword analysis reveals a clear shift in discussion focus before and after Stadia's discontinuation. Before shutdown, dominant terms centered on **gaming, internet, video, future**, and **google stadia** — reflecting active interest in the product's potential as a cloud gaming platform. After discontinuation, the keyword landscape shifts toward **games, remember, fail, cloud**, and **service**, indicating a retrospective and critical tone.

The keyword co-occurrence network shows that Stadia's discussions cluster tightly around the **games–play–gaming–internet** hub, with the **connection–internet** co-occurrence edge (weight 26) pointing to persistent frustration with streaming latency — a core reason for the product's failure.

Statistical t-test results show **no significant change** in mean polarity before vs. after discontinuation (t=0.789, p=0.430). This may be explained by Google's decision to offer full refunds to all Stadia users, which softened the negative public reaction following the shutdown announcement.

ABSA analysis identifies **Product Quality** as the most negatively discussed aspect, with user comments frequently citing hardware limitations and latency issues. **Timing/Innovation** receives net positive sentiment, with many users acknowledging that Stadia's cloud gaming concept was ahead of its time.

---

### Google Glass — Text Analysis

Google Glass presents the most dramatic sentiment shift of the three products. Before discontinuation, top TF-IDF terms include **google glass, vision, ahead of time, future**, and **apple** — reflecting a technology-forward framing and frequent comparisons to emerging wearable devices. After discontinuation, **remember, privacy, camera**, and **apple vision** become prominent, indicating nostalgia mixed with retrospective criticism of the product's privacy implications.

The co-occurrence network reveals the strongest single edge across all three products: **apple–vision** with a co-occurrence weight of 58. This reflects the volume of discussions comparing Google Glass to the Apple Vision Pro, with users frequently framing Glass as a pioneering product that arrived too early to succeed commercially.

Statistical analysis confirms a **significant drop in sentiment** after discontinuation (t=2.426, p=0.016). Google Glass had the highest pre-discontinuation mean polarity (0.138) of the three products, suggesting it carried a stronger positive legacy — which then declined measurably after shutdown.

ABSA results show **Adoption Ability** as a major negative aspect, with privacy concerns being the dominant theme. **Timing/Innovation** is the only aspect across all products with net positive sentiment.

---

### Google+ — Text Analysis

Google+ shows the most nostalgia-driven post-discontinuation discourse. Before shutdown, top keywords include **youtube, video, facebook, love**, and **friends** — reflecting Google+'s role as a social sharing platform embedded in the YouTube commenting system. After discontinuation, **remember, miss, used**, and **social** rise to the top, with "remember" ranking as the single most distinctive keyword in post-shutdown comments.

The co-occurrence network is entirely centered around **youtube** as the hub node, connected to "comment," "video," "comments," and "facebook." This reflects the historical context in which many users encountered Google+ involuntarily — through the forced YouTube commenting integration — making YouTube the primary lens through which the platform is remembered and discussed.

Statistical analysis shows a **significant decline** in mean polarity after discontinuation (t=2.404, p=0.016), consistent with Google Glass. Users expressed genuine frustration at being forced to migrate away from a platform they had built connections on.

---

### Cross-Product Summary

Across all three products, a consistent post-discontinuation pattern emerges:

- **"Remember"** appears as a top-ranked keyword after shutdown for all three products, pointing to nostalgia as the dominant emotional response to product discontinuation
- **Product Quality** is the most discussed aspect overall (124 mentions) and skews heavily negative (77 negative vs. 36 positive)
- **Timing/Innovation** is the only aspect with net positive sentiment across products — users consistently acknowledge that these products had visionary concepts, even when execution fell short
- Sentiment decline is statistically significant for Google Glass and Google+ but not Stadia, likely due to Stadia's full-refund policy mitigating negative reaction

| Product | Before Mean | After Mean | p-value | Significant? |
|---------|-------------|------------|---------|--------------|
| Google Stadia | 0.099 | 0.086 | 0.430 | No |
| Google Glass | 0.138 | 0.089 | 0.016 | Yes |
| Google+ | 0.119 | 0.072 | 0.016 | Yes |