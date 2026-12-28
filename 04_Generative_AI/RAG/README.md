# Retrieval-Augmented Generation — RAG (15 notebooks)

Module 2 of the Generative AI track. From raw documents to a grounded, evaluated,
deployable question-answering pipeline — built once from scratch (numpy/stdlib) and once
with LangChain, so the framework hides nothing.

## What you will learn

- Why LLMs hallucinate and how retrieval fixes it (01)
- The two pipelines of every RAG system: ingestion and query (02)
- Loading PDFs/text/markdown with metadata and citations (03)
- Cleaning: what to normalise, what to keep, when cleaning damages retrieval (04)
- Chunking strategies, overlap, boundary rescue, token budgets (05)
- Embeddings: from one-hot to dense vectors, the LSA encoder, anisotropy (06)
- Vector databases and indexes: flat, IVF, HNSW; recall vs latency (07)
- Similarity and distance metrics — and when each one misleads (08)
- Retriever architectures: routing, filters, multi-query (09)
- A complete pipeline from scratch, evaluated end-to-end (10)
- The same pipeline in LangChain with per-stage call counting (11)
- Advanced retrieval: query expansion, fusion, parent-child (12)
- Hybrid BM25 + vector search with reranking (13)
- Context construction: ordering, trimming, citations, faithfulness (14)
- Evaluation (precision@k, recall, MRR, nDCG), failure attribution, deployment (15)

## Prerequisites

The Prompt Engineering module (recommended order), Python, basic linear algebra.

## Run

```bash
pip install "numpy>=2.0" "pandas>=2.2" "matplotlib>=3.9" "scikit-learn>=1.5" nltk pypdf rank-bm25
# notebook 07 additionally:
pip install "faiss-cpu>=1.16"
# notebook 11 additionally:
pip install "langchain>=1.7"
jupyter notebook
```

Tested with faiss-cpu 1.16.1, langchain 1.7.1 / langchain-core 1.9.7 on Python 3.12
(CPU-only). Every notebook was executed top-to-bottom; all stored outputs are real.

## Notebook index

1. 01_Introduction_to_RAG
2. 02_RAG_Architecture_and_Internal_Working
3. 03_Document_Loading_and_Data_Ingestion
4. 04_Text_Cleaning_and_Preprocessing
5. 05_Text_Chunking_Strategies
6. 06_Embedding_Models_and_Vector_Representations
7. 07_Vector_Databases_and_Indexing
8. 08_Similarity_Search_and_Distance_Metrics
9. 09_Retriever_Architectures
10. 10_Building_a_Basic_RAG_Pipeline_from_Scratch
11. 11_Implementing_RAG_with_LangChain
12. 12_Advanced_Retrieval_Techniques
13. 13_Hybrid_Search_and_Reranking
14. 14_Context_Construction_and_Generation
15. 15_RAG_Evaluation_Optimization_and_Deployment

Follow the order: notebook 10 reuses the encoder built in 06; 11-15 build on 10.
