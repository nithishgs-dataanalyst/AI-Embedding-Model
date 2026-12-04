---
title: AI Embedding Model
emoji: 🧠
colorFrom: purple
colorTo: pink
sdk: static
app_file: index.html
pinned: false
---

# AI Embedding Model – Semantic Search

A responsive web interface prototype for exploring text search and similarity concepts.

## Live Demo

[Try the Hugging Face Space](https://huggingface.co/spaces/nithish-gs/embedding_model)

## Project Overview

This project is a starting point for an AI-powered semantic search application. The interface lets a user enter a sentence and view related sample text records.

## Current Implementation

- Responsive dark-themed user interface
- Search input and sample queries
- Example text dataset
- Keyword-overlap match scoring
- Result relevance bars

## Important Technical Note

The current GitHub static prototype uses **keyword-overlap scoring** in browser JavaScript. It does **not** currently load the `all-MiniLM-L6-v2` Sentence Transformers model and does not calculate actual embeddings or cosine similarity.

The planned model configuration is:

- Model: `sentence-transformers/all-MiniLM-L6-v2`
- Embedding dimension: 384
- Python ecosystem: Sentence Transformers and scikit-learn

Connecting the Python model/API to the interface is a future implementation step. The 384-dimensional value describes the planned model, not a live calculation performed by this static demo.

## Run Locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Enter a query or choose one of the sample searches.

No installation is required for the current static prototype.

## Technologies

- HTML
- CSS
- JavaScript
- Planned: Python, Sentence Transformers, scikit-learn

## Author

GitHub: [nithishgs-dataanalyst](https://github.com/nithishgs-dataanalyst)
