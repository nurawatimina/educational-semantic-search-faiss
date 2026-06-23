# Educational Semantic Search with FAISS

## Overview

This project implements a semantic search system for educational question answering using Sentence-BERT embeddings and FAISS indexing. Unlike traditional keyword-based search methods, the system retrieves relevant answers based on semantic similarity, enabling more accurate information retrieval in educational environments.

## Objectives

* Develop a semantic search engine for educational question answering.
* Compare semantic retrieval with traditional keyword matching approaches.
* Enable efficient retrieval using dense vector representations and FAISS.
* Support educational information access through Natural Language Processing techniques.

## Methodology

### Data Preparation

Question-answer pairs were collected from educational and institutional information sources. Text data were cleaned and standardized before embedding generation.

### Embedding Generation

Sentence embeddings were generated using the all-MiniLM-L6-v2 Sentence-BERT model, producing dense vector representations that capture semantic meaning.

### Indexing

Embeddings were indexed using Facebook AI Similarity Search (FAISS) to enable efficient nearest-neighbor retrieval.

### Retrieval Process

1. User query is converted into a sentence embedding.
2. FAISS searches the vector index for the most similar entries.
3. Top-k results are ranked based on cosine similarity.
4. Relevant answers are returned to the user.

## Technologies

* Python
* Sentence Transformers
* FAISS
* NumPy
* Pandas
* Streamlit

## Project Structure

```text
├── app.py
├── build_index.py
├── retrieve.py
├── requirements.txt
├── data/
├── index/
├── results/
└── README.md
```

## Example Query

**User Question**

```text
What scholarships are available for international students?
```

**Retrieved Answer**

```text
The institution offers merit-based and need-based scholarship programs for eligible international students.
```

## Applications

* Educational Question Answering
* Student Information Systems
* Institutional Knowledge Bases
* Academic Support Services
* Intelligent Educational Assistants

## Future Work

* Integration with Retrieval-Augmented Generation (RAG)
* Hybrid retrieval combining lexical and semantic search
* Multilingual educational retrieval
* Large Language Model-assisted answer generation

## Author

Nurawati Mina

Master of Artificial Intelligence
Universitas Pelita Harapan
