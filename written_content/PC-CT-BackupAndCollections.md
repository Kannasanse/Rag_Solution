# Backups and Collections in Pinecone

## Overview

As you work with vector data in Pinecone, especially in production environments, it's essential to manage and safeguard your data over time. Two important features that help with this are **Backups** and **Collections**.

* **Backups** let you preserve your index data for future recovery.
* **Collections** allow you to reuse saved data by creating new indexes from it.

This reading covers what these features are, how they work, and when to use them.

---

## What Are Backups in Pinecone?

A **backup** in Pinecone is a snapshot of the current state of an index. This includes:

* All vectors
* Associated metadata
* Index configuration

Backups are useful for:

* **Disaster recovery**: Restore data after accidental deletion or corruption
* **Snapshotting**: Save a version before major updates or experiments
* **Migration**: Move data between indexes or environments

### How to Create a Backup

Backups are created automatically when an index is **deleted**, if **`metadata_config`** is enabled. Instead of being lost, the index data is stored in a **collection** (explained below).

You can also **create backups manually** via the Pinecone API or SDK in some environments.

> Note: As of now, Pinecone doesn’t support explicit backup scheduling like a cron job, but collections act as restorable snapshots.

---

## What Are Collections in Pinecone?

A **collection** is a saved copy of an index that can be used to create new indexes with the same data. It is Pinecone’s main mechanism for restoring data from a backup.

### Key Properties

* Collections are **read-only**: You can’t modify them directly.
* You can use a collection to **initialize a new index**.
* Collections are often automatically created when an index is deleted.

### Creating a Collection Manually

You can create a collection from an existing index like this:

```python
pinecone.create_collection(
    name="my-index-snapshot",
    source="my-index"
)
```

This will copy all data from `my-index` into a new collection called `my-index-snapshot`.

---

## Restoring from a Collection

To restore data from a collection, create a new index using the collection as its source:

```python
pinecone.create_index(
    name="restored-index",
    dimension=768,
    metric="cosine",
    source_collection="my-index-snapshot"
)
```

This will initialize `restored-index` with the data that was saved in the snapshot.

---

## Listing and Managing Collections

You can list available collections using the SDK:

```python
pinecone.list_collections()
```

You can also delete a collection once it's no longer needed:

```python
pinecone.delete_collection("my-index-snapshot")
```

---

## Use Cases

| Use Case                              | Feature to Use          |
| ------------------------------------- | ----------------------- |
| Recovering deleted index              | Collection              |
| Saving a point-in-time version        | Collection              |
| Migrating data to new region/index    | Collection              |
| Storing backups for disaster recovery | Collection (via backup) |

---

## Summary

* **Backups** in Pinecone are captured as **collections**—snapshots of index data.
* **Collections** are immutable and used to create new indexes from saved data.
* You can create collections manually or rely on the automatic ones created on index deletion.
* Collections provide an easy way to recover, version, or migrate vector data.

Understanding how to manage backups and collections is essential for maintaining data reliability and consistency in your Pinecone-powered applications.

