# One PostgreSQL database serves keyword search, vector search and filters

Passages, their full-text index and, while vector search earns its place, their embeddings live in one PostgreSQL database, so the company, form and period filters and the fusion of keyword and vector ranks run in one SQL query. A dedicated vector database such as Qdrant would be a second store to fill, keep in sync and deploy; the price of avoiding it is that PostgreSQL's full-text ranking isn't true BM25. We revisit this only if the eval shows a retrieval gap PostgreSQL can't close.
