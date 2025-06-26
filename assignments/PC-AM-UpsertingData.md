# Upserting Vectors into Pinecone Assignment

## Overview

This assignment gives you hands-on experience with preparing and upserting vector data into a Pinecone index using Python. You'll practice loading raw data, generating embeddings, formatting it for upsert, and confirming the results via query. This is a foundational skill for building AI applications that rely on vector similarity search.

## Instructions

### Step 1: Prepare Your Data

1. Create a small dataset of at least **5 text entries**. Each entry should have:

   * A unique string ID
   * A short sentence (e.g., product description, blog summary, etc.)
   * A metadata field, such as a category or tag

Example:

```python
[
    {"id": "item1", "text": "Pinecone enables fast vector search.", "type": "tech"},
    {"id": "item2", "text": "Vector databases are optimized for similarity queries.", "type": "data"}
]
```

2. Use a sentence embedding model (e.g., `all-MiniLM-L6-v2` from `sentence-transformers`) to convert the text into vector format.

### Step 2: Upsert to Pinecone

1. Initialize a Pinecone index with the appropriate vector dimension (based on your embedding model).
2. Format your data into the required upsert structure:

   ```python
   [(id, vector, metadata)]
   ```
3. Use the Pinecone SDK to upsert all 5+ entries into your index.
4. Optionally, run a test query to confirm the vectors were successfully inserted.

### Requirements

* A dataset with **at least 5 entries**, each with a unique ID, text, and metadata
* Text is converted to vector format using an embedding model
* Data is upserted into a Pinecone index using the SDK
* Upserted items are properly formatted with ID, vector, and metadata
* The index is created and accessed using Pinecone's Python client