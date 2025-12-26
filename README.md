🎬 Movie Recommendation System
Overview

This project implements an end-to-end movie recommendation system using the MovieLens dataset. The objective is to design, evaluate, and compare multiple recommendation approaches, focusing not only on accuracy but also on coverage, novelty, and explainability.

The project progresses from simple baselines to more advanced models, reflecting real-world recommendation system development.

Problem Statement

Users are often overwhelmed by the sheer number of available movies. A well-designed recommendation system should:

Provide relevant and personalised recommendations

Handle sparse user–item interactions

Balance accuracy with discovery and diversity

Offer transparent explanations for recommendations

Dataset

MovieLens (100K / 1M) from GroupLens Research

User ratings, movie metadata, and tags

Freely available for research and personal projects

Optional enrichment:

The Movie Database (TMDb) for plot summaries and posters

Recommendation Approaches
1. Popularity-Based Baseline

Recommends globally popular movies using weighted average ratings

Serves as a benchmark for more advanced models

2. Content-Based Filtering

Uses TF-IDF features derived from genres and tags

Computes movie-to-movie similarity using cosine similarity

Enables explainable recommendations

3. Collaborative Filtering

Matrix factorisation using Singular Value Decomposition (SVD)

Learns latent user and movie representations from ratings

Handles personalisation more effectively than content-based methods

4. Hybrid Recommendation

Combines content similarity and collaborative predictions

Improves robustness in cold-start and sparse-data scenarios

Evaluation Strategy

Offline evaluation is performed using:

Precision@K

Recall@K

Mean Average Precision (MAP@K)

Coverage and novelty metrics

This provides a more realistic assessment than RMSE alone.

Project Structure
data/           raw and processed datasets
src/            core data processing and modelling logic
models/         trained model artifacts
reports/        evaluation metrics and visualisations
app/            Streamlit application

Technologies Used

Python

pandas, numpy, scikit-learn

scipy

surprise (for collaborative filtering)

Streamlit (for interactive app)

How to Run

Clone the repository

Install dependencies

pip install -r requirements.txt


Run data ingestion and preprocessing

Train recommendation models

Launch the Streamlit app (optional)

streamlit run app/streamlit_app.py

Key Learnings

Trade-offs between accuracy, diversity, and explainability

Handling sparsity in user–item matrices

Designing reproducible and modular data science pipelines

Evaluating recommendation systems beyond error metrics

Future Improvements

Implicit feedback modelling

Neural or embedding-based recommenders

Online evaluation and A/B testing simulation

User segmentation and contextual recommendations

Author

Built as a personal data science project to demonstrate end-to-end machine learning system design and evaluation.