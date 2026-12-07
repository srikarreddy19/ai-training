# Day 2 – Bonus Reflection Questions

## Q1. What is the difference between IndexFlatL2 and IndexFlatIP in FAISS? When would you use each?

- `IndexFlatL2` compares vectors using squared Euclidean (L2) distance. A smaller distance means the vectors are closer.
- `IndexFlatIP` compares vectors using inner product. A larger inner product means a stronger match.

Use `IndexFlatL2` when distance-based comparison is suitable. Use `IndexFlatIP` when you want inner-product similarity. If vectors are normalized to unit length, inner product is equivalent to cosine similarity, so `IndexFlatIP` is commonly used for cosine-similarity search.

Both `IndexFlatL2` and `IndexFlatIP` perform exact search; they do not use approximate nearest-neighbour search.

## Q2. Why do we normalise embeddings before adding to FAISS when we want cosine similarity?

Cosine similarity measures the angle between two vectors and does not depend on their lengths. Normalizing a vector makes its length equal to 1.

For unit-length vectors:
- Inner product is equal to cosine similarity.
- Squared L2 distance and cosine similarity have an equivalent ranking: smaller L2 distance means higher cosine similarity.

Normalization therefore makes vector comparisons reflect direction rather than differences in vector magnitude. The query vector must be normalized in the same way as the stored vectors.

## Q3. FAISS uses ANN (Approximate Nearest Neighbour) search. What does "approximate" mean here and why is it acceptable?

Approximate nearest-neighbour (ANN) search aims to find vectors that are very close to the query without always checking every stored vector. It may return a very good match rather than the mathematically exact nearest match.

ANN methods can be much faster and use less computation for very large datasets. This trade-off is often acceptable in production search and RAG systems because a highly relevant result returned quickly is usually more useful than a slower exact search.

**Important clarification:** FAISS supports both exact and approximate search. `IndexFlatL2` and `IndexFlatIP` are exact, exhaustive indexes. They compare the query against all indexed vectors. Other FAISS index types, such as IVF and HNSW-based indexes, can provide approximate search.
