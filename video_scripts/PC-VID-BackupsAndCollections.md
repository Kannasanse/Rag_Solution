# **Pinecone Backups & Collections — 5-Minute Video Script**

---

## **0:00 – 0:30 Introduction**

**Talking Points**

* Welcome viewers to a quick dive into Pinecone’s data safety features.
* Explain the two core tools for preserving data: **Backups** and **Collections**.
* Mention you’ll show why they matter, and how to use them.

**Markdown on screen**

```markdown
# Pinecone Backups & Collections
Protecting your Vector Data
```

---

## **0:30 – 1:30 What Are Backups and Collections?**

**Talking Points**

* Pinecone automatically creates a snapshot of your data called a **collection** when you delete an index (if metadata is enabled).
* You can also create a collection manually, to preserve the state of an index at a point in time.
* Think of collections as **read-only backups** that you can later restore into a new index.
* This helps with disaster recovery, experiments, or migrations.

**Markdown on screen**

```markdown
## Key Ideas
- Collections = read-only backups
- Created automatically or manually
- Used to restore data
```

---

## **1:30 – 2:30 Creating a Collection**

**Talking Points**

* Show learners how to manually create a collection with the Pinecone SDK.
* This takes a **source index** and saves it under a **collection name**.
* Once saved, it can be used to build a new index later.

**Source code to type on screen**

```python
pinecone.create_collection(
    name="my-snapshot",
    source="my-live-index"
)
```

---

## **2:30 – 3:30 Restoring from a Collection**

**Talking Points**

* When you want to restore data from a collection, you simply create a new index from it.
* You still have to define the dimension and metric, but point to the collection as the source.
* This recreates your index with the vectors and metadata saved in the snapshot.

**Source code to type on screen**

```python
pinecone.create_index(
    name="restored-index",
    dimension=768,
    metric="cosine",
    source_collection="my-snapshot"
)
```

**Markdown on screen**

```markdown
## Restoring
- Create a new index
- Use the collection as the source
```

---

## **3:30 – 4:30 Best Practices and Tips**

**Talking Points**

* Collections are **immutable**; you cannot edit them, only restore from them.
* Delete collections you no longer need to avoid storage costs.
* Always confirm that your data is in the correct dimension and metric before restoring.
* Remember: collections are stored at the project level, so you can recreate indexes even across regions or environments.

**Markdown on screen**

```markdown
## Best Practices
- Collections are read-only
- Clean up old collections
- Validate dimension & metric before restore
```

---

## **4:30 – 5:00 Wrap-Up**

**Talking Points**

* Recap: Pinecone’s collections give you reliable, simple backups for your indexes.
* Encourage viewers to try creating a collection in their own projects.
* Point them to Pinecone’s documentation for deeper details on collections and recovery.
* Thank viewers and sign off.

**Markdown on screen**

```markdown
# Thanks for watching!
Learn more at:
docs.pinecone.io
```

---

# **Total Video Timing: \~5 minutes**
