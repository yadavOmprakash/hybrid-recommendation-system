````md
# Cloud-Native Hybrid Recommendation & Ranking Platform

## Overview

This project is a production-style hybrid recommendation and ranking platform built using Databricks, PySpark, Delta Lake, and Spark MLlib.

The system is inspired by large-scale recommendation architectures used in platforms such as Netflix, YouTube, and Amazon.

Instead of building a basic collaborative filtering notebook, this project focuses on scalable data engineering, retrieval-ranking architecture, temporal feature engineering, and distributed machine learning pipelines.

---

# Architecture

The platform follows a multi-stage recommendation architecture:

```text
RetailRocket Dataset
        ↓
Bronze Layer (Raw Ingestion)
        ↓
Silver Layer (Cleaning & Standardization)
        ↓
Temporal Train/Test Split
        ↓
Feature Engineering
        ↓
ALS Candidate Retrieval
        ↓
Candidate Ranking Dataset
        ↓
GBT Ranking Model
        ↓
Top-N Recommendations
        ↓
Offline Evaluation Metrics
````

---

# Tech Stack

* Databricks
* PySpark
* Spark MLlib
* Delta Lake
* Unity Catalog
* ALS (Alternating Least Squares)
* Gradient Boosted Trees (GBTClassifier)

---

# Dataset

Dataset used:

* RetailRocket E-commerce Dataset (Kaggle)

Files used:

* `events.csv`
* `category_tree.csv`
* `item_properties_part1.csv`
* `item_properties_part2.csv`

Main event types:

* view
* addtocart
* transaction

---

# Medallion Architecture

## Bronze Layer

Raw ingestion layer storing original source data in Delta tables.

Tables:

* bronze.events
* bronze.item_properties
* bronze.category_tree

---

## Silver Layer

Data cleaning and normalization layer.

Transformations:

* null handling
* duplicate removal
* event normalization
* interaction scoring

Interaction scores:

| Event       | Score |
| ----------- | ----- |
| view        | 1     |
| addtocart   | 5     |
| transaction | 10    |

---

## Gold Layer

Feature engineering and ML-ready datasets.

Generated datasets:

* gold.user_features
* gold.item_features
* gold.user_category_affinity
* gold.ranking_dataset
* gold.ranking_candidates
* gold.ranking_predictions
* gold.top_n_recommendations

---

# Temporal Data Splitting

The system uses time-based splitting instead of random splitting to avoid data leakage.

Pipeline logic:

* Train data contains past interactions
* Test data contains future interactions
* Features are generated only from historical training data
* Evaluation is performed on future user behavior

---

# Feature Engineering

## User Features

* total interactions
* total views
* total add-to-carts
* total transactions
* user conversion rate
* total interaction score

## Item Features

* item popularity
* unique users
* item transactions
* item conversion rate
* category information

## Interaction Features

* interaction count
* average interaction score
* interaction strength
* recency features

## Category Affinity Features

User-category preference aggregation using weighted interactions.

---

# Retrieval-Ranking Architecture

The system follows a two-stage recommendation architecture.

## Stage 1 — Candidate Retrieval

ALS collaborative filtering retrieves candidate items for users using implicit feedback interactions.

Input signals:

* views
* addtocart events
* transactions

Output:

* candidate item list
* ALS retrieval scores

---

## Stage 2 — Candidate Ranking

A Gradient Boosted Tree model reranks ALS candidates using behavioral and interaction features.

Ranking features include:

* ALS retrieval score
* user engagement
* item popularity
* conversion behavior
* interaction recency
* interaction strength

Final output:

* Top-N ranked recommendations per user

---

# Machine Learning Pipeline

## Retrieval Model

Model:

* ALS (Alternating Least Squares)

Configuration:

* implicit feedback
* non-negative matrix factorization
* collaborative filtering retrieval

---

## Ranking Model

Model:

* GBTClassifier

Purpose:

* rerank ALS candidates
* predict future purchase likelihood

---

# Recommendation Output

Final recommendations are generated using ranking probabilities from the ranking model.

Output table:

* gold.top_n_recommendations

Each user receives:

* ranked recommendation list
* ranking scores
* top-N recommended items

---

# Evaluation Metrics

Offline evaluation metrics:

* Precision@10
* Recall@10
* HitRate@10
* Catalog Coverage

Evaluation uses future interactions from the temporal test window.

---

# Project Challenges

* highly sparse interaction data
* long-tail item distribution
* limited purchase interactions
* implicit feedback learning
* free-tier Databricks compute limitations

---

# Limitations

* Candidate generation currently uses sampled users because of free Databricks limitations
* No real-time streaming inference pipeline
* No online feature store
* Ranking model training is compute-constrained
* Offline metrics can be improved with better negative sampling
* Retrieval evaluation can be expanded using Recall@K and NDCG

---

# Future Improvements

* MLflow experiment tracking
* FastAPI serving layer
* Docker deployment
* real-time recommendation serving
* approximate nearest neighbor retrieval
* XGBoost or LambdaMART ranking
* feature store integration
* real-time event streaming
* online inference pipeline

---

# Repository Structure

```text
/Workspace/recommender-system
├── 01_bronze_ingestion
├── 02_silver_transformation
├── 03_behavior_analysis
├── 04_feature_engineering
├── 05_candidate_generation
├── 06_ranking_dataset
├── 07_ranking_model_training
├── 08_top_n_recommendations
├── 09_recommendation_metrics
├── README.md
└── architecture.png
```

---

# Key Engineering Concepts Demonstrated

* distributed data processing
* scalable ETL pipelines
* Delta Lake architecture
* temporal feature engineering
* implicit recommendation systems
* retrieval-ranking systems
* feature engineering pipelines
* model persistence
* cloud-native ML architecture

---

# Author

Omprakash Yadav

```
```
