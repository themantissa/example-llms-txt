# MongoDB Data Modeling Reference

> MongoDB uses a flexible document model. Documents are JSON-like BSON objects stored in collections. Unlike relational databases, there is no required schema by default — documents in the same collection can have different fields and data types. This is a feature, not a bug: model your data for how your application reads and writes it, not for normalization.

## Core Docs

- [Data Modeling Overview](https://www.mongodb.com/docs/manual/data-modeling/)
- [Embedded Data vs. References](https://www.mongodb.com/docs/manual/data-modeling/concepts/embedding-vs-references/)
- [Data Modeling Best Practices](https://www.mongodb.com/docs/manual/data-modeling/best-practices/)
- [Schema Design Patterns](https://www.mongodb.com/docs/manual/data-modeling/design-patterns/)
- [Schema Validation](https://www.mongodb.com/docs/manual/core/schema-validation/)

---

## Key Concepts

### Document
A BSON document is the basic unit of data in MongoDB. It maps to a JSON object:
```json
{
  "_id": { "$oid": "64a7f3b2..." },
  "name": "Alice",
  "age": 30,
  "address": {
    "city": "New York",
    "zip": "10001"
  },
  "tags": ["developer", "mongodb"]
}
```

- `_id` is a required unique identifier (auto-generated as `ObjectId` if omitted).
- Maximum document size: **16 MB**. For large binary data, use [GridFS](https://www.mongodb.com/docs/manual/core/gridfs/).
- Use dot notation to query embedded fields: `"address.city": "New York"`.
- BSON supports types beyond JSON: `ObjectId`, `Date`, `Decimal128`, `Binary`, `Timestamp`, `Regex`.

### Collection
A grouping of documents, analogous to a table. Collections do not enforce a schema by default. You can add optional schema validation.

### Database
A container for collections. One MongoDB deployment can host many databases.

---

## Embedding vs. Referencing

The most important decision in MongoDB schema design. Model your data for your application's access patterns.

### Embed when:
- The related data is always accessed with the parent document.
- The relationship is "contains" (one-to-one or one-to-few).
- The embedded data does not change frequently.
- You want a single query to return everything the application needs.

**Example**: Embed an address inside a user document.
```json
{
  "_id": { "$oid": "..." },
  "name": "Alice",
  "address": { "street": "123 Main St", "city": "New York" }
}
```

### Use references when:
- The embedded data would be duplicated across many documents and changes frequently.
- The related entity is frequently queried on its own.
- The relationship is many-to-many or one-to-many with a large "many" side.
- Embedding would push the document past 16 MB.

**Example**: Reference orders from a user document, keep orders in a separate collection.
```json
// users collection
{ "_id": { "$oid": "u1" }, "name": "Alice" }

// orders collection
{ "_id": { "$oid": "o1" }, "userId": { "$oid": "u1" }, "total": 99.99 }
```

Use `$lookup` in an aggregation pipeline to join referenced documents:
```js
db.orders.aggregate([
  { $lookup: {
      from: "users",
      localField: "userId",
      foreignField: "_id",
      as: "user"
  }}
])
```

**Note**: `$lookup` is less performant than embedding for frequently-joined data. Prefer embedding for hot read paths.

---

## Relationships

- **One-to-One**: Embed the related document (e.g., user profile inside user).
- **One-to-Few**: Embed as an array of sub-documents (e.g., addresses on a user).
- **One-to-Many**: Use references if the "many" side is large or queried independently.
- **Many-to-Many**: Use references with an array of IDs on one or both sides; use a join collection if metadata is needed on the relationship.

### Document Relationships reference:
https://www.mongodb.com/docs/manual/applications/data-models-relationships/

---

## Schema Design Patterns

MongoDB documentation defines several named patterns for common situations:
https://www.mongodb.com/docs/manual/data-modeling/design-patterns/

| Pattern | Use case |
|---|---|
| **Computed** | Pre-compute values at write time to speed up reads (e.g., running totals). |
| **Bucket** | Group time-series or IoT data into buckets to improve range query performance. |
| **Attribute** | Handle variable fields across documents by storing key-value pairs in an array. |
| **Schema Versioning** | Add a `schemaVersion` field to manage iterative schema changes without downtime. |
| **Archival** | Move infrequently-accessed data to a separate collection or tier. |
| **Polymorphic** | Store documents of different types in the same collection using a discriminator field. |
| **Outlier** | Handle documents that exceed typical bounds (e.g., a user with millions of followers). |
| **Extended Reference** | Embed a subset of frequently-needed fields from a referenced document to avoid frequent `$lookup`. |

---

## Schema Validation

MongoDB supports optional schema validation using JSON Schema (draft 4) or query operators. Validation runs on insert and update operations.

- [Schema Validation Overview](https://www.mongodb.com/docs/manual/core/schema-validation/)
- [Specify JSON Schema Validation](https://www.mongodb.com/docs/manual/core/schema-validation/specify-json-schema/)
- [Handle Invalid Documents](https://www.mongodb.com/docs/manual/core/schema-validation/handle-invalid-documents/)
- [Polymorphic Collection Validation](https://www.mongodb.com/docs/manual/core/schema-validation/specify-validation-polymorphic-collections/)

**Create a collection with validation:**
```js
db.createCollection("users", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["name", "email"],
      properties: {
        name: { bsonType: "string", description: "must be a string" },
        email: {
          bsonType: "string",
          pattern: "^.+@.+$",
          description: "must be a valid email"
        },
        age: { bsonType: "int", minimum: 0 }
      }
    }
  },
  validationAction: "error"   // "error" (default) rejects invalid docs; "warn" logs and allows
})
```

**Modify existing validation:**
```js
db.runCommand({
  collMod: "users",
  validator: { $jsonSchema: { ... } },
  validationLevel: "strict"   // "strict" (default) | "moderate" (only checks new/updated docs)
})
```

**Key JSON Schema keywords supported by MongoDB:**
- `bsonType` (use instead of `type` for BSON-specific types like `objectId`, `date`, `int`, `long`, `decimal`, `binData`)
- `required`, `properties`, `additionalProperties`
- `minimum`, `maximum`, `minLength`, `maxLength`, `pattern`
- `enum`, `oneOf`, `anyOf`, `allOf`, `not`

**Note**: MongoDB supports JSON Schema draft 4. It does not support the `integer` type — use `bsonType: "int"` or `"long"` instead.

---

## BSON Types Reference

| BSON Type | Alias | Notes |
|---|---|---|
| Double | `double` | 64-bit IEEE 754 float |
| String | `string` | UTF-8 |
| Object | `object` | Embedded document |
| Array | `array` | |
| Binary | `binData` | Use for blobs, UUIDs |
| ObjectId | `objectId` | 12-byte unique ID, auto-generated as `_id` |
| Boolean | `bool` | |
| Date | `date` | UTC datetime, millisecond precision |
| Null | `null` | |
| Int32 | `int` | |
| Int64 | `long` | |
| Decimal128 | `decimal` | High-precision decimal (use for currency) |
| Timestamp | `timestamp` | Internal MongoDB type; use `date` for application timestamps |

Full BSON types reference: https://www.mongodb.com/docs/manual/reference/bson-types/

---

## Data Modeling for AI / Vector Search

When building AI applications, store vector embeddings alongside your operational data in the same document:

```json
{
  "_id": { "$oid": "..." },
  "title": "How to use MongoDB with LangChain",
  "content": "...",
  "embedding": [0.012, -0.034, 0.091, ...],  // up to 4096 dimensions
  "metadata": { "source": "blog", "date": "2025-01-15" }
}
```

- The `embedding` field must be an array of BSON `double` values for use with `$vectorSearch`.
- Max supported dimensions: **4096**.
- Create a vector search index on the `embedding` field before running `$vectorSearch` queries.
- See `/ai.md` for full vector search and RAG data modeling guidance.

---

## Schema Design Process

MongoDB recommends a structured process:
1. **Identify access patterns** — what queries will your application run most often?
2. **Map relationships** — one-to-one, one-to-many, many-to-many?
3. **Decide: embed or reference** — optimize for your most critical read paths.
4. **Apply design patterns** — use named patterns where applicable.
5. **Add validation** — enforce constraints once the schema is stable.

Full schema design process: https://www.mongodb.com/docs/manual/data-modeling/schema-design-process/

---

## Common Mistakes (Coming from Relational Databases)

- **Over-normalizing**: MongoDB is not a relational database. Duplication in service of read performance is expected and often correct.
- **Using `$lookup` everywhere**: If you're doing many joins, reconsider your schema. Embed data that is always accessed together.
- **One collection per entity type regardless of size**: A user with 10 million followers should not embed all followers; use a reference and a separate collection.
- **Ignoring the 16 MB limit**: Arrays that grow unboundedly (e.g., appending to an activity log in a single document) will eventually hit this limit. Use the Bucket pattern or a separate collection.
- **Creating an index on every field**: Indexes have a write overhead. Index the fields your queries actually filter and sort on.
