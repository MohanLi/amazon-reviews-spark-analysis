# Amazon Reviews — Large-Scale Analysis with PySpark

A distributed analysis of **63.4 million Amazon product reviews** across **4.1 million
products**, built with PySpark on Google Cloud Dataproc. The pipeline curates the raw
data once, then runs a series of analyses — review-volume trends and seasonality,
ratings-vs-price relationships, sentiment vocabulary, reviewer activity, and
near-duplicate detection with **MinHash LSH**. Built for the *Big Data Platforms*
final project.

---

## Scale

| | |
|---|---|
| Raw reviews | 64,679,785 |
| Curated reviews (post-cleaning) | **63,374,598** |
| Product metadata rows | 4,071,089 |
| Exact-duplicate rate after curation | ~0.015% |
| Time span | ~1998 – 2023 |

Everything is computed with Spark DataFrames and Spark MLlib — no data is pulled to a
single machine until the final small aggregate tables and plots.

## Pipeline

The notebook is organized as numbered steps:

- **Step 00 — Config & I/O helpers.** GCS path builders, Spark tuning (adaptive query
  execution, 200 shuffle partitions, 128 MB partition sizing, parquet filter pushdown),
  reusable parquet/CSV writers.
- **Step 01 — Curate once, reuse everywhere.** Clean and filter raw reviews + metadata,
  write curated parquet tables (64.7M → 63.4M rows).
- **Step 02 — Timeline & review-volume analysis.** Monthly volume, z-score spike
  detection, missing-month checks.
- **Step 03 — Top products.** Top-10 most-reviewed products and their trends over time.
- **Step 04 — Category volume & seasonality.** Review volume by `main_category` with
  seasonal patterns.
- **Step 05 — Ratings vs. volume vs. price.** Relationship between price buckets,
  average rating, and review counts.
- **Step 06 — Sentiment vocabulary.** Most common words/phrases in 5-star vs. 1-star
  reviews (40.7M 5-star vs. 7.8M 1-star).
- **Step 07 — Most active reviewers.** Top reviewers by volume and category breadth.
- **Step 08 — Near-duplicate detection (MinHash LSH).** Locality-sensitive hashing over
  normalized review titles and bodies to find near-duplicate content.
- **Step 09 — Temporal comparison of similarity.** How near-duplicate rates differ
  between older and newer products.

## Selected findings

- **Volume spiked during COVID:** the busiest month was Jan 2020 (~1.04M reviews,
  z ≈ 2.9), with late-2019 through 2021 dominating the top of the distribution.
- **Biggest categories by review count:** All Beauty (18.2M), Cell Phones & Accessories
  (17.1M), and Automotive (16.6M).
- **Price vs. engagement:** cheaper products (< $20) attract far more reviews on average
  (~31 per product) but slightly lower ratings (~4.00), while $100+ products get fewer
  reviews (~10) and marginally higher ratings (~4.13).
- **Near-duplicate titles are common:** in the Video Games category, ~34% of older
  products' titles had a near-duplicate match via LSH, versus only ~6% for review *text* —
  and both rates fell for newer products, suggesting more templated older listings.

## Repository structure

```
.
├── notebooks/
│   └── amazon_reviews_analysis.ipynb   # full PySpark pipeline, Steps 00–09
├── docs/
│   └── slides.pptx                     # final presentation
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Running it

> This project was developed on a **Google Cloud Dataproc** Spark cluster and reads its
> input from Google Cloud Storage:
> - Inputs: `gs://msca-bdp-data-open/final_project_reviews/` (course-provided)
> - Working output: `gs://msca-bdp-students-bucket/.../final_project_reviews/`
>
> Because the data lives in those GCS buckets (tens of GB, course-restricted access), the
> notebook **won't run end-to-end outside that environment**. It's published here as a
> read-through of the methodology and results. To adapt it elsewhere, point the
> `REVIEWS_PATH` / `META_PATH` constants in Step 00 at your own Spark-readable copy of the
> data and update `bucket_write` / `base_out` to a location you control.

Client-side dependencies (the cluster provides Spark itself):

```bash
pip install -r requirements.txt
```

## Notes

- No credentials are stored in this repository — GCS access is handled by the Dataproc
  cluster's service account, not by anything in the notebook.

## License

Released under the [MIT License](LICENSE).
