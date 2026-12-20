# TechWise AI – RAG-Based-Product Recommendation System
TechWise AI is a Retrieval-Augmented Generation (RAG) based product recommendation system that helps users discover suitable laptops and smartphones through intelligent product retrieval and conversational recommendations.
The project integrates Big Data processing, hybrid information retrieval, vector databases, Approximate Nearest Neighbor (ANN) indexing, and Large Language Models (LLMs).

## Key Features

- **Product Data Processing:** Process and clean product datasets using Apache Spark.
- **Data Deduplication:** Apply MinHash and Locality-Sensitive Hashing (LSH) to identify near-duplicate products.
- **Hybrid Search:** Combine dense vector embeddings and sparse BM25 retrieval.
- **Vector Database:** Store and retrieve product information using Milvus.
- **ANN Benchmarking:** Explore and evaluate FLAT, IVF, PQ, IVF+PQ, and HNSW indexing approaches.
- **RAG-Based Recommendations:** Generate context-aware product recommendations using retrieved product information.
- **Interactive Interface:** Provide a conversational user experience through Gradio.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Big Data Processing | Apache Spark, PySpark |
| Data Processing | Pandas, NumPy |
| Embeddings | BAAI/bge-small-en-v1.5 |
| Sparse Retrieval | BM25 |
| Vector Database | Milvus / Zilliz Cloud |
| Similarity Search | FAISS / ANN indexing techniques |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| Interface | Gradio |
| Development | Google Colab, Jupyter Notebook |

## Project Structure

```text
TechWise-AI/
│
├── README.md
│
├── notebooks/
│   ├── 01_product_pipeline_and_hybrid_vector_db.ipynb
│   ├── 02_ann_index_benchmarking.ipynb
│   └── 03_rag_recommendation_chatbot.ipynb
│
│
│
└── .gitignore
```

## Project Workflow

1. Collect and preprocess laptop and smartphone product data.
2. Remove near-duplicate product records using MinHash and LSH.
3. Generate dense embeddings and sparse BM25 representations.
4. Store product vectors in Milvus.
5. Retrieve relevant products through hybrid search.
6. Evaluate ANN indexing approaches.
7. Use retrieved information as context for RAG-based recommendations.
8. Present recommendations through an interactive Gradio interface.

## Evaluation

The project explores retrieval quality and system performance through:

- Recall@K
- Precision@K
- ANN search performance
- Retrieval latency
- Memory usage
- Hallucination evaluation

## Getting Started

The notebooks are designed for execution in Google Colab.

1. Clone or download this repository.
2. Open the required notebook in Google Colab.
3. Install the required dependencies.
4. Configure your Zilliz Cloud credentials using Colab Secrets.
5. Run the notebook cells in sequence.




**TechWise AI – Making Product Discovery Smarter.**
