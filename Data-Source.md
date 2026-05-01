## Data Source

Primary data is collected from **YouTube** using a custom scraping pipeline targeting public comment sections of videos related to three discontinued Google products.

### Products Analyzed

| Product | Discontinuation Date | YouTube Search Terms |
|---------|---------------------|----------------------|
| Google Stadia | January 18, 2023 | "Google Stadia review", "Stadia shutdown" |
| Google Glass | March 2023 (Enterprise Edition) | "Google Glass review", "Google Glass failed" |
| Google+ | April 2, 2019 | "Google Plus shutdown", "Google+ discontinued" |

### Temporal Split

For each product, comments are split into two time windows:
- **Before discontinuation** (`old_` files): comments from videos published before the shutdown announcement
- **After discontinuation** (`recent_` files): comments from videos published after the shutdown

### Data Fields

Each scraped comment record contains:

* Comment text
* Author / username
* Published date
* Like count
* Reply count

### Dataset Size

After cleaning (removing duplicates, stripping URLs, filtering comments under 5 words), the final dataset contains approximately **3,248 usable comments** across all three products:

| Product | Before | After |
|---------|--------|-------|
| Google Stadia | 594 | 609 |
| Google Glass | 684 | 285 |
| Google+ | 669 | 407 |

### Storage Format

Raw data is stored as CSV files in the repository root (`old_*_raw.csv` and `recent_*_raw.csv`). Cleaned data is exported to separate CSV files per product.