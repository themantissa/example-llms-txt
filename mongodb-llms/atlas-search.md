# MongoDB Atlas Search and Vector Search Reference

> Two distinct but complementary search systems built into MongoDB Atlas. **Atlas Search** provides full-text search (Lucene-based, `$search` stage). **Atlas Vector Search** provides semantic/embedding search (`$vectorSearch` stage). Both run as aggregation pipeline stages alongside standard MQL operators. Both require creating a separate search index before querying.

---

## Atlas Search (Full-Text)

- **Overview**: https://www.mongodb.com/docs/atlas/atlas-search/
- **Quick Start**: https://www.mongodb.com/docs/atlas/atlas-search/tutorial/
- **Query Reference**: https://www.mongodb.com/docs/atlas/atlas-search/query-ref/

### What it is
Atlas Search is an embedded full-text search engine (powered by Apache Lucene) built directly into Atlas. It supports relevance-based ranking, text analyzers, autocomplete, faceting, and rich query operators. It eliminates the need to run a separate search system (e.g., Elasticsearch) alongside your database.

Available on: Atlas M10+ dedicated clusters.

### Create a Search Index

You must create a search index before running `$search` queries. You can use the Atlas UI, Atlas CLI, Atlas Administration API, or a MongoDB driver.

**Dynamic mapping** (indexes all supported field types automatically):
```json
{
  "mappings": {
    "dynamic": true
  }
}
```

**Static mapping** (index only specific fields for more control):
```json
{
  "mappings": {
    "dynamic": false,
    "fields": {
      "title": { "type": "string" },
      "plot": { "type": "string" },
      "year": { "type": "number" }
    }
  }
}
```

Create via Atlas CLI:
```bash
atlas clusters search indexes create --clusterName myCluster \
  --db sample_mflix --collection movies --file index_def.json
```

Create via driver (Node.js):
```js
await db.collection("movies").createSearchIndex({
  name: "default",
  definition: { mappings: { dynamic: true } }
});
```

- Docs: https://www.mongodb.com/docs/atlas/atlas-search/tutorial/create-index/
- Static vs. dynamic mappings: https://www.mongodb.com/docs/atlas/atlas-search/define-field-mappings/

### Query with `$search`

`$search` must be the **first stage** in the aggregation pipeline.

```js
db.movies.aggregate([
  {
    $search: {
      index: "default",       // name of your Atlas Search index
      text: {
        query: "time travel",
        path: "plot"          // field(s) to search
      }
    }
  },
  { $limit: 10 },
  { $project: { title: 1, plot: 1, score: { $meta: "searchScore" } } }
])
```

### Key Search Operators

All operators are used inside the `$search` stage:

| Operator | Description |
|---|---|
| `text` | Full-text search on string fields |
| `phrase` | Exact phrase matching |
| `autocomplete` | Prefix/search-as-you-type on indexed fields |
| `range` | Numeric or date range queries |
| `near` | Documents with values near a point (numeric or date) |
| `compound` | Combine operators with `must`, `mustNot`, `should`, `filter` |
| `queryString` | Lucene-style query syntax (AND, OR, NOT, wildcards) |
| `wildcard` | Wildcard pattern matching |
| `regex` | Regular expression matching |
| `moreLikeThis` | Find documents similar to a given document |
| `geoShape` | GeoJSON shape intersection/containment |
| `geoWithin` | Documents within a geo shape |
| `equals` | Exact equality (boolean, objectId, date, number, string) |
| `exists` | Filter documents where a field exists |
| `in` | Match one of a list of values |

Docs: https://www.mongodb.com/docs/atlas/atlas-search/operators-and-collectors/

### Compound Operator (most important)

Combine multiple operators with boolean logic:
```js
{
  $search: {
    compound: {
      must: [
        { text: { query: "mongodb", path: "title" } }
      ],
      should: [
        { text: { query: "aggregation", path: "plot" } }
      ],
      mustNot: [
        { range: { path: "year", lt: 2000 } }
      ],
      filter: [
        { equals: { path: "status", value: "published" } }
      ]
    }
  }
}
```
- `must`: Document must match (affects score).
- `mustNot`: Document must not match.
- `should`: Boosts score if matched (optional).
- `filter`: Document must match (does NOT affect score).

### Scoring and Relevance
- Every result gets a `searchScore`. Sort by relevance automatically.
- Retrieve score: `{ $project: { score: { $meta: "searchScore" } } }`
- Customize scoring: boost, decay, constant. Docs: https://www.mongodb.com/docs/atlas/atlas-search/score/

### `$searchMeta` Stage
Returns aggregated metadata about results (facet counts, total results) instead of documents:
```js
db.movies.aggregate([
  {
    $searchMeta: {
      facet: {
        operator: { text: { query: "action", path: "genres" } },
        facets: {
          genresFacet: { type: "string", path: "genres" },
          yearFacet: { type: "number", path: "year", boundaries: [1980, 1990, 2000, 2010, 2020] }
        }
      }
    }
  }
])
```

---

## Atlas Vector Search

- **Overview**: https://www.mongodb.com/docs/atlas/atlas-vector-search/vector-search-overview/
- **Create an Index**: https://www.mongodb.com/docs/atlas/atlas-vector-search/create-index/
- **Run Queries**: https://www.mongodb.com/docs/atlas/atlas-vector-search/vector-search-stage/
- **`$vectorSearch` Reference**: https://www.mongodb.com/docs/manual/reference/operator/aggregation/vectorsearch/

### What it is
Atlas Vector Search stores and queries vector embeddings (dense numerical representations of text, images, or other data) using Approximate Nearest Neighbor (ANN) or Exact Nearest Neighbor (ENN) algorithms. Used for semantic search, RAG, and similarity-based retrieval. Embeddings are stored in a field on your documents.

**Requirements:**
- Atlas cluster running MongoDB **6.0.11** or later (for ANN).
- ENN search available on 6.0.16, 7.0.10, 7.3.2, or later.
- Self-managed MongoDB Enterprise/Community 8.2+ also supports `$vectorSearch`.
- Embeddings must be BSON `double` array, max **4096 dimensions**.

### Store Embeddings in Documents
```json
{
  "_id": { "$oid": "..." },
  "text": "MongoDB supports vector search natively.",
  "embedding": [0.012, -0.034, 0.091, ...],
  "category": "database"
}
```

### Create a Vector Search Index

Vector search indexes are created separately from regular indexes — not via `createIndex()`. Use the Atlas UI, Atlas CLI, Administration API, or driver.

**Index definition:**
```json
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    },
    {
      "type": "filter",
      "path": "category"
    }
  ]
}
```

Similarity options: `cosine` (most common for text), `euclidean`, `dotProduct`.

Create via Atlas CLI:
```bash
atlas clusters search indexes create --clusterName myCluster \
  --db mydb --collection mycollection --file vector_index.json
```

Create via Node.js driver:
```js
await db.collection("mycollection").createSearchIndex({
  name: "vector_index",
  type: "vectorSearch",
  definition: {
    fields: [{
      type: "vector",
      path: "embedding",
      numDimensions: 1536,
      similarity: "cosine"
    }]
  }
});
```

### Query with `$vectorSearch`

`$vectorSearch` must be the **first stage** in the pipeline.

```js
db.mycollection.aggregate([
  {
    $vectorSearch: {
      index: "vector_index",       // name of your vector search index
      path: "embedding",           // field containing the embedding
      queryVector: [0.012, -0.034, 0.091, ...],  // your query embedding
      numCandidates: 100,          // ANN candidates to consider (>= limit, <= 10000)
      limit: 10                    // number of results to return
    }
  },
  {
    $project: {
      text: 1,
      score: { $meta: "vectorSearchScore" }
    }
  }
])
```

**ENN (exact search)**:
```js
{
  $vectorSearch: {
    index: "vector_index",
    path: "embedding",
    queryVector: [...],
    exact: true,      // use ENN instead of ANN
    limit: 10
  }
}
```

**Pre-filtering** (filter on indexed non-vector fields before vector search):
```js
{
  $vectorSearch: {
    index: "vector_index",
    path: "embedding",
    queryVector: [...],
    numCandidates: 100,
    limit: 10,
    filter: { category: { $eq: "database" } }
  }
}
```
Only fields indexed with `"type": "filter"` in the vector index definition can be used in `filter`.

### Retrieve the Score
```js
{ $project: { score: { $meta: "vectorSearchScore" } } }
```

Score range: 0 to 1 for cosine and dotProduct; 0 to infinity for euclidean (lower = more similar).

---

## Hybrid Search (Full-Text + Vector)

Combine Atlas Search and Atlas Vector Search in a single pipeline using `$unionWith` and Reciprocal Rank Fusion (RRF) or a weighted scoring approach.

```js
// Pattern: run both pipelines, union results, score-fuse
db.articles.aggregate([
  // Stage 1: Vector search
  {
    $vectorSearch: {
      index: "vector_index",
      path: "embedding",
      queryVector: queryEmbedding,
      numCandidates: 100,
      limit: 20
    }
  },
  { $addFields: { vs_score: { $meta: "vectorSearchScore" } } },
  { $project: { vs_score: 1, title: 1, content: 1 } },

  // Stage 2: Union with full-text search results
  {
    $unionWith: {
      coll: "articles",
      pipeline: [
        {
          $search: {
            index: "default",
            text: { query: "mongodb vector search", path: ["title", "content"] }
          }
        },
        { $limit: 20 },
        { $addFields: { fts_score: { $meta: "searchScore" } } },
        { $project: { fts_score: 1, title: 1, content: 1 } }
      ]
    }
  },

  // Stage 3: Group and fuse scores (RRF or weighted sum)
  {
    $group: {
      _id: "$_id",
      title: { $first: "$title" },
      vs_score: { $max: { $ifNull: ["$vs_score", 0] } },
      fts_score: { $max: { $ifNull: ["$fts_score", 0] } }
    }
  },
  {
    $addFields: {
      combined_score: {
        $add: [
          { $multiply: ["$vs_score", 0.7] },
          { $multiply: ["$fts_score", 0.3] }
        ]
      }
    }
  },
  { $sort: { combined_score: -1 } },
  { $limit: 10 }
])
```

Atlas Search docs on hybrid search: https://www.mongodb.com/docs/atlas/atlas-vector-search/tutorials/

---

## Automated Embedding (Atlas Vector Search)

Atlas can automatically generate and manage vector embeddings for text fields using Voyage AI embedding models — no embedding code required.

- Enable in the Atlas UI when creating a vector search index.
- Docs: https://www.mongodb.com/docs/atlas/atlas-vector-search/automated-embedding/

---

## Key Differences: `$search` vs. `$vectorSearch`

| | `$search` (Atlas Search) | `$vectorSearch` |
|---|---|---|
| Type | Full-text / lexical | Semantic / embedding-based |
| Index type | Atlas Search index | Vector Search index |
| Query input | String query | Numeric vector (embedding) |
| Best for | Keyword search, autocomplete, faceting | RAG, semantic similarity, "find similar" |
| Minimum cluster | M10+ | M10+ (Atlas); also Enterprise/Community 8.2+ self-managed |
| Pipeline position | Must be first stage | Must be first stage |

---

## Further Reading

- [Atlas Search Quick Start](https://www.mongodb.com/docs/atlas/atlas-search/tutorial/)
- [Vector Search Tutorials](https://www.mongodb.com/docs/atlas/atlas-vector-search/tutorials/)
- [RAG with MongoDB](https://www.mongodb.com/docs/atlas/atlas-vector-search/rag/)
- [Build AI Agents](https://www.mongodb.com/docs/atlas/atlas-vector-search/ai-agents/)
- [AI Integrations Index](https://www.mongodb.com/docs/atlas/ai-integrations/)
