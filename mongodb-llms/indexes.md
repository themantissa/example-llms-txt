# MongoDB Indexes Reference

> Indexes are data structures that improve query performance by allowing MongoDB to find documents without scanning the entire collection. MongoDB uses B-tree indexes by default. Every collection has a unique index on `_id` that cannot be dropped.

## Core Docs

- [Indexes Overview](https://www.mongodb.com/docs/manual/indexes/)
- [Index Types](https://www.mongodb.com/docs/manual/core/indexes/index-types/)
- [Create Indexes to Support Your Queries](https://www.mongodb.com/docs/manual/tutorial/create-indexes-to-support-queries/)
- [Manage Indexes (Atlas UI)](https://www.mongodb.com/docs/atlas/atlas-ui/indexes/)
- [ESR Guideline for Compound Indexes](https://www.mongodb.com/docs/manual/tutorial/equality-sort-range-rule/)

---

## Creating Indexes

```js
// Single field, ascending
db.collection.createIndex({ fieldName: 1 })

// Single field, descending
db.collection.createIndex({ fieldName: -1 })

// Compound index
db.collection.createIndex({ field1: 1, field2: -1 })

// With options
db.collection.createIndex({ email: 1 }, { unique: true })
db.collection.createIndex({ expireAt: 1 }, { expireAfterSeconds: 0 })  // TTL index
db.collection.createIndex({ name: 1 }, { sparse: true })
db.collection.createIndex({ name: 1 }, { name: "my_index_name" })
```

Driver equivalents:
```js
// Node.js
await coll.createIndex({ fieldName: 1 });
await coll.createIndexes([{ key: { a: 1 } }, { key: { b: -1 } }]);

// Python (PyMongo)
coll.create_index([("fieldName", pymongo.ASCENDING)])
```

---

## Index Types

### Single-Field Index
Index on one field. Can be ascending (`1`) or descending (`-1`). Direction matters for sort operations.

### Compound Index
Index on multiple fields. Field order matters significantly.

**ESR Guideline**: Order fields as **Equality → Sort → Range** for optimal performance.
- Equality fields: exact match predicates (`{ status: "active" }`)
- Sort fields: fields used in `.sort()` 
- Range fields: inequality predicates (`{ age: { $gte: 18 } }`)

```js
// Good compound index for: find({status:"active", age:{$gte:18}}).sort({name:1})
db.users.createIndex({ status: 1, name: 1, age: 1 })
```

- A compound index supports queries on any **prefix** of its fields.
- Max 32 fields per compound index.
- Docs: https://www.mongodb.com/docs/manual/core/indexes/index-types/index-compound/

### Multikey Index
Automatically created when indexing a field that contains an array. MongoDB creates index entries for each element in the array. A compound index cannot have more than one multikey field.

### Unique Index
Rejects duplicate values for the indexed field(s).
```js
db.users.createIndex({ email: 1 }, { unique: true })
```

### Sparse Index
Only indexes documents that contain the indexed field (skips nulls and missing fields).
```js
db.users.createIndex({ optionalField: 1 }, { sparse: true })
```

### TTL Index (Time-To-Live)
Automatically deletes documents after a specified time. Only on `Date` fields.
```js
// Delete documents 3600 seconds after the value of the createdAt field
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })

// Delete documents at the exact time specified in expireAt
db.jobs.createIndex({ expireAt: 1 }, { expireAfterSeconds: 0 })
```

### Text Index (self-managed, legacy)
Supports `$text` queries on string fields. Limited to one text index per collection. For Atlas deployments, prefer **MongoDB Search** (`$search`) instead — it offers richer features and better performance.
```js
db.articles.createIndex({ title: "text", body: "text" })
db.articles.find({ $text: { $search: "mongodb aggregation" } })
```

### Wildcard Index
Supports queries on unknown or arbitrary field names. Useful for flexible/polymorphic schemas. Less performant than targeted indexes — use only when field names are truly variable.
```js
// Index all fields in the document
db.products.createIndex({ "$**": 1 })

// Index a specific nested path and all its sub-fields
db.products.createIndex({ "attributes.$**": 1 })

// Compound wildcard: one wildcard term + one or more regular terms
db.products.createIndex({ "customFields.$**": 1, tenantId: 1 })
```
- Docs: https://www.mongodb.com/docs/manual/core/indexes/index-types/index-wildcard/
- Wildcard indexes are sparse (skip documents without the indexed field).
- Cannot be used as a shard key.

### Geospatial Indexes
For queries on coordinate data. Two types:

- **2dsphere** (recommended): For GeoJSON data on a sphere (Earth). Supports `$near`, `$geoWithin`, `$geoIntersects`.
  ```js
  db.places.createIndex({ location: "2dsphere" })
  ```
- **2d**: For legacy coordinate pairs on a flat plane.

Required for `$near`, `$nearSphere`, and `$geoNear` operators.
- Docs: https://www.mongodb.com/docs/manual/core/indexes/index-types/index-geospatial/

### Hashed Index
Supports hashed sharding. Indexes a hash of the field value. Does not support range queries.
```js
db.users.createIndex({ userId: "hashed" })
```

### Partial Index
Indexes only documents that match a filter expression. Smaller and more efficient than full indexes.
```js
// Only index active users
db.users.createIndex({ email: 1 }, { partialFilterExpression: { status: "active" } })
```

### Hidden Index
Prevents the query planner from using an index without dropping it. Useful for evaluating the impact of removing an index.
```js
db.collection.hideIndex("index_name")
db.collection.unhideIndex("index_name")
```

---

## Vector Search Indexes

Vector search indexes are a distinct index type used exclusively with the `$vectorSearch` aggregation stage. They are managed separately from regular indexes (via the Atlas UI, Atlas CLI, or Atlas Administration API — not `createIndex()`).

See `/atlas-search.md` and `/ai.md` for full vector search index documentation.

---

## Index Management

```js
// List all indexes on a collection
db.collection.getIndexes()

// Drop a specific index by name
db.collection.dropIndex("index_name")

// Drop all indexes except _id
db.collection.dropIndexes()

// Check if a query uses an index (look for IXSCAN vs COLLSCAN)
db.collection.find({ field: value }).explain("executionStats")
```

**Covered queries**: A query is "covered" if all fields in the query predicate and projection are included in the index. Covered queries are highly efficient because MongoDB can satisfy them from the index alone without fetching documents.

---

## Index Limits and Constraints

- **Per-collection index limit**: 64 indexes (including `_id`).
- **Compound index field limit**: 32 fields.
- **Index key size**: No longer strictly limited in MongoDB 4.4+ (previous limit was 1024 bytes).
- **Indexes and write performance**: Every index adds write overhead. Only create indexes that your queries actually use.
- **Background index builds**: In MongoDB 4.2+, all index builds use an optimized process that minimizes impact on concurrent operations (no separate "background" flag needed).

---

## Atlas Performance Advisor

Atlas provides automated index recommendations based on query patterns.

- Access via: Atlas UI → Your Cluster → Performance Advisor
- Also available via MCP Server (`listClusterSuggestedIndexes()` tool) — see `/mcp-server.md`.
- Docs: https://www.mongodb.com/docs/atlas/performance-advisor/

---

## Further Reading

- [Explain Results](https://www.mongodb.com/docs/manual/reference/explain-results/): Understand how MongoDB executes a query.
- [Query Optimization](https://www.mongodb.com/docs/manual/core/query-optimization/): Index selection and query planner.
- [Index Intersection](https://www.mongodb.com/docs/manual/core/index-intersection/): MongoDB can use multiple indexes to fulfill a single query in some cases.
- [db.collection.createIndex() reference](https://www.mongodb.com/docs/manual/reference/method/db.collection.createindex/): Full options reference.
