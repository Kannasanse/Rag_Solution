# **Pinecone Operations — 60-Minute Lesson Plan**

## **Objectives**

By the end of this lesson, learners will be able to:

* Prepare and format raw data for vector upsert into Pinecone.
* Perform basic CRUD (Create, Read, Update, Delete) operations on vector data.
* Add and utilize metadata for filtering and querying.
* Execute semantic queries and apply filters to results.
* Understand how backups and collections work and how to restore from them.
* Identify key performance considerations for working with Pinecone at scale.

---

## **Section 1: Data Processing for Upsert** — *10 minutes*

**Covers how to prepare and format raw data for insertion into Pinecone.**

* Explain that Pinecone stores vectorized data—learners must convert raw input (e.g., text) into vector embeddings.
* Demonstrate embedding with a model such as `sentence-transformers`.
* Show how to format a list of `(id, vector, metadata)` tuples.
* Emphasize consistent vector dimensions and use of unique IDs.

**Example:**

```python
[
    ("doc1", [0.1, 0.2, 0.3], {"category": "news"}),
    ("doc2", [0.4, 0.5, 0.6], {"category": "blog"})
]
```

---

## **Section 2: Vector CRUD Operations** — *10 minutes*

**Explains how to insert, retrieve, update, and delete vector records.**

* **Create (Upsert)**: Upload new or updated vectors
* **Read (Fetch)**: Retrieve by ID
* **Update**: Re-upsert with same ID
* **Delete**: Remove vectors by ID or metadata filter

**Trainer Notes:**

* Pinecone doesn’t have a distinct "update" method—re-uploading a vector with the same ID will overwrite it.
* Use `.fetch()` and `.delete()` for validation and cleanup.

**Example:**

```python
index.delete(ids=["doc1"])
fetched = index.fetch(ids=["doc2"])
```

---

## **Section 3: Metadata Usage and Filtering** — *10 minutes*

**Shows how metadata is attached to vectors and used in filtered queries.**

* Metadata is a dictionary of key-value pairs stored with each vector.
* Useful for organizing and filtering results by tags like category, author, source, etc.
* Filtering uses a simple expression language:

  * `{"category": {"$eq": "news"}}`
  * `{"score": {"$gte": 0.8}}`

**Example Query with Filter:**

```python
index.query(
    vector=embedded_query,
    top_k=3,
    filter={"category": {"$eq": "news"}}
)
```

---

## **Section 4: Querying Vectors** — *8 minutes*

**Covers similarity search and interpreting the results.**

* Embed the input query using the same model as used during upsert.
* Query returns top-k matches with scores (lower distance = better match, unless using dot product).
* Each result includes the ID, score, and metadata.

**Trainer Tips:**

* Show learners how to interpret result confidence.
* Highlight the importance of using the same embedding model for both storage and query.

---

## **Section 5: Backups and Collections** — *7 minutes*

**Explains how to preserve and restore vector data.**

* Deleting an index creates a **collection** (snapshot) automatically if metadata is enabled.
* You can also create a collection manually.
* Collections are **read-only**, but can be used to initialize new indexes.

**Examples:**

```python
pinecone.create_collection(name="snapshot", source="live-index")

pinecone.create_index(
    name="restored-index",
    dimension=768,
    source_collection="snapshot"
)
```

---

## **Section 6: Performance Optimization** — *10 minutes*

**Covers best practices for scaling and optimizing vector operations.**

* Use batching for upserts and queries (100–1000 vectors per batch).
* Limit metadata size—keep metadata flat and concise.
* Use namespaces to partition logically different data (e.g., by user or tenant).
* For high-scale use cases, prefer **pod-based** deployments for predictable throughput.
* Minimize latency by colocating with your app's region and embedding service.

**Trainer Tips:**

* Share metrics monitoring tools in the Console for latency and usage.
* Discuss index reconfiguration (e.g., pods, replicas) if needed for performance.

---

## **Q\&A + Recap** — *5 minutes*

### Sample Questions

* What format does Pinecone expect for upserted data?
* How does metadata filtering differ from normal querying?
* What’s the difference between deleting a vector and deleting an index?
* When would you use a collection?

### Recap Summary

* Pinecone allows you to store, search, and manage vector data with metadata support.
* Data must be embedded and structured correctly before upserting.
* CRUD operations can be handled through the SDK for full control over vector records.
* Filtering by metadata allows precise querying, and backups via collections provide easy recovery options.
* Performance can be improved through batching, efficient metadata, and strategic infrastructure choices.