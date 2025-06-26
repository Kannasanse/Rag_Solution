# Semantic Search Assignment

## Overview

This assignment introduces you to the fundamentals of semantic search using vector embeddings and Pinecone. You will create a simple vector search engine that retrieves text entries similar in meaning to a user query. The goal is to build an understanding of how semantic similarity differs from keyword-based matching and how embeddings and vector databases power modern search systems.

## Instructions

### Step 1: Prepare and Upsert Your Data

1. Create a dataset of **at least 10 text entries** (e.g., product descriptions, article summaries, or helpdesk tickets).
2. Assign a unique ID and one or more metadata fields to each entry (such as category or topic).
3. Use an embedding model (e.g., `sentence-transformers` or OpenAI embeddings) to convert each text into a vector.
4. Format the data for Pinecone upsert: a list of tuples containing `(id, vector, metadata)`.
5. Initialize a Pinecone index (or reuse one) and upsert all entries using the Pinecone Python SDK.

### Step 2: Build and Test a Semantic Search Query

1. Write a function that takes a text query from the user and converts it into an embedding using the same model as above.
2. Perform a `query` against your Pinecone index using the embedded query vector.
3. Retrieve and print the top 3 most relevant matches, including their metadata and similarity score.
4. (Optional) Add metadata filtering to limit results to a specific category or topic.

### Requirements

* A dataset of **at least 10 text entries** with unique IDs and metadata
* Each entry is converted into an embedding and upserted to a Pinecone index
* A search function is implemented that accepts user queries, embeds them, and retrieves relevant matches from Pinecone
* Results are printed clearly, showing both the matched text and similarity scores
* The search retrieves results based on semantic similarity, not keyword overlap