# RAG (Retrieval Augmented Generation)

## Summary
![diagram](https://python.langchain.com/assets/images/rag_indexing-8160f90a90a33253d0154659cf7d453f.png)

1. Preprocess - cleaning the data.
2. Load Document (can be a CSV, JSON, PDF, etc).
3. Split Text : Break large documents into smaller chunks. **large chunks are harder to search over and won't fit in a model's finite context window**
4. Store (Vector Database): somewhere to store and index our splits (chunks)