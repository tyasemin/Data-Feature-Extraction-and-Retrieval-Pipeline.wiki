# System Design Document  
**Project:** Data Feature Extraction and Retrieval Pipeline  
**Author:** Yasemin Tangül  
**Advisor:** Suzan Üsküdarlı  
**Date:** October 27, 2025  

---

## 1. High-Level Architecture

The system follows a **three-tier architecture** consisting of a presentation layer, application layer, and data layer


### **Layer Overview**

- **Frontend (Presentation Layer)**  
  - Implements a Django-based or React-based interface for user interactions.  
  - Allows users to upload text or image data and visualize query results.  
  - Provides 2D/3D embedding visualizations using tools such as Plotly or D3.js.  

- **Backend (Application Layer)**  
  - Built with **Django REST Framework (DRF)**.  
  - Manages hybrid queries, routes API requests, triggers feature extraction, and handles caching and error recovery.  
  - Ensures secure communication with Elasticsearch and implements logging and monitoring.  

- **Data Layer (Storage/Search)**  
  - Uses **Elasticsearch** as a hybrid search engine to manage text, image embeddings, and metadata.  
  - Supports both full-text queries and dense vector similarity search.  
  - Manages indexing, caching, and result ranking.

---

## 2. Component-Level Design

### 2.1 Feature Extraction Module
**Responsibilities**
- Extract embeddings from **text, image, and metadata**.  
- Perform preprocessing (cleaning, resizing, normalization).  
- Store embeddings and metadata in Elasticsearch-compatible format.  
- Optionally run asynchronously using Celery or Django-Q.

**Technology Stack**
- Python (PyTorch, TensorFlow for model inference).  
- Django management command or background worker.  
- Elasticsearch REST client for indexing results.

**Flow**
Upload Data → Preprocess → Generate Embedding → Store in Elasticsearch


---

### 2.2 Hybrid Search Module
**Responsibilities**
- Execute **vector-based**, **keyword-based**, and **metadata-based** searches.  
- Combine multiple scoring signals into a unified ranking formula:  
final_score = α * text_score + β * vector_score + γ * metadata_score

- Integrate KNN search for embedding similarity and boolean filters for metadata.  

**Example Query**
```json
{
"knn": {
  "field": "image_embedding",
  "query_vector": [0.12, 0.53, ...],
  "k": 10
},
"query": {
  "bool": {
    "must": [
      { "match": { "description": "sunset" } },
      { "term": { "category": "landscape" } }
    ]
  }
}
}
```

Output:
Ranked hybrid results containing images, text, and metadata.

Elasticsearch Index Schema
```json
{
  "mappings": {
    "properties": {
      "id": { "type": "keyword" },
      "text": { "type": "text" },
      "image_embedding": { "type": "dense_vector", "dims": 512 },
      "text_embedding": { "type": "dense_vector", "dims": 384 },
      "metadata": {
        "properties": {
          "source": { "type": "keyword" },
          "date": { "type": "date" },
          "tags": { "type": "keyword" }
        }
      }
    }
  }
}
```

This schema supports hybrid search combining text, vectors, and structured metadata filters.

Process Flows
1 Data Ingestion Flow
User Upload → Feature Extractor → Embedding Generator → Elasticsearch Index

2 Search Flow
User Query → Query Routing API → Hybrid Search Engine → Ranked Results → Visualization

3 CI/CD Flow
Push to Repository → Lint & Test → Build Docker Image → Deploy to Staging → Auto-Deploy to Produ
