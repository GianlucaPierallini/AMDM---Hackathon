# AMDM Hackathon 2026 — Original Document Retrieval

Algorithmic Methods for Data Mining  
MSc in Data Science (LM-DATA)  
Sapienza University of Rome

## Objective

Develop an efficient document retrieval system capable of identifying relevant documents from a collection of 23,306 noisy Wikipedia-derived HTML documents.

For each query, the system must return the 10 most relevant document IDs, ranked by predicted relevance.

## Dataset

- 23,306 anonymized HTML documents
- 4,000 labeled training queries
- 1,000 unlabeled test queries

The competition dataset is stored locally and is not included in this repository.

## Methodology

The following approaches will be investigated:

- HTML parsing and text preprocessing
- Word-based TF-IDF and cosine similarity
- Character n-gram representations
- BM25
- Numerical feature matching
- Hybrid retrieval and ranking

## Evaluation

Performance is evaluated using NDCG@10.

Local validation will be used to compare retrieval strategies, tune parameters and assess computational efficiency before generating competition submissions.

## Repository structure

| Directory or file | Description |
|---|---|
| notebooks/ | Exploratory analysis and experiments |
| src/ | Reusable Python functions, if needed |
| outputs/ | Locally generated results and submissions |
| requirements.txt | Python dependencies |

## Local setup

Clone the repository inside the AMDM directory containing the competition dataset. Install the dependencies listed in requirements.txt and launch JupyterLab.

## Competition compliance

All retrieval predictions are derived exclusively from the supplied competition dataset using permitted classical algorithms. Pretrained language models, external retrieval services and external document collections are not used.


