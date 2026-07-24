# LexiClause AI – Semantic Legal Search Engine

## Overview

LexiClause AI is a semantic legal clause retrieval system that helps users search legal clauses based on their meaning rather than exact keyword matches.

The project uses transformer-based sentence embeddings with a vector database (FAISS) to retrieve semantically similar legal clauses from a collection of contract documents. A FastAPI backend exposes the retrieval functionality, while a React frontend provides an interactive search interface.

---

## Problem Statement

Searching legal documents using traditional keyword search often misses relevant clauses when different wording is used.

This project demonstrates how semantic search can improve legal document retrieval by comparing the meaning of text instead of relying only on keyword matching.

---

## Features

- Semantic search using sentence embeddings
- Fast vector similarity search with FAISS
- REST API using FastAPI
- React-based user interface
- Modular backend architecture
- Retrieval of relevant legal clauses across multiple contract categories

---

## System Architecture

```
User Query
      │
      ▼
React Frontend
      │
      ▼
FastAPI Backend
      │
      ▼
Sentence Transformer
      │
      ▼
Generate Query Embedding
      │
      ▼
FAISS Vector Index
      │
      ▼
Top Matching Legal Clauses
      │
      ▼
Return Results to User
```

---

## Tech Stack

### Backend

- Python
- FastAPI

### AI & NLP

- Sentence Transformers
- FAISS

### Frontend

- React
- Vite

---

## Project Workflow

### 1. Data Preparation

- Collected legal clauses from different contract categories.
- Organized the clauses into a structured dataset.

---

### 2. Text Embedding

- Generated dense vector embeddings using a pre-trained Sentence Transformer model.
- Stored embeddings for semantic similarity search.

---

### 3. Vector Indexing

- Indexed all document embeddings using FAISS.
- Enabled efficient nearest-neighbor search for user queries.

---

### 4. Semantic Retrieval

When a user enters a query:

1. The query is converted into an embedding.
2. FAISS searches for the most similar vectors.
3. The corresponding legal clauses are returned.

---

### 5. API Development

Developed REST APIs using FastAPI for:

- Loading legal documents
- Creating embeddings
- Building the FAISS index
- Searching relevant clauses

---

### 6. Frontend

A React interface allows users to:

- Enter legal search queries
- View retrieved clauses
- Interact with the semantic search system

---

## Repository Structure

```text
LexiClause-AI/
│
├── app.py                 
├── index.html             
├── clauses.csv            
├── master_clauses.csv     
├── requirements.txt       
└── README.md              
```
---

## Technologies Used

- Python
- FastAPI
- React
- Vite
- Sentence Transformers
- FAISS
- NumPy

---

## Learning Outcomes

Through this project, I learned:

- How semantic search differs from keyword search.
- How sentence embeddings represent text meaning.
- Building vector indexes using FAISS.
- Developing REST APIs using FastAPI.
- Connecting a React frontend with an AI backend.
- Building an end-to-end retrieval application.

---

## Future Improvements

Possible enhancements include:

- Support for larger legal document collections.
- Hybrid search combining keyword and semantic retrieval.
- Metadata filtering by contract type.
- Document upload functionality.
- Response highlighting.
- Reranking retrieved results using cross-encoder models.

---

## Author

**Boddu Murali Krishna**

- GitHub: https://github.com/Muralikrishna019
- LinkedIn: https://www.linkedin.com/in/murali-krishna-boddu-a1026a291
