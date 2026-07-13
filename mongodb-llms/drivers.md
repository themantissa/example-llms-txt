# MongoDB Drivers Reference

> Official client libraries for connecting applications to MongoDB. All drivers share a consistent CRUD and aggregation API modeled after the MongoDB shell. Install the driver for your language, obtain a connection string, and instantiate a `MongoClient`.

## Connection String Format

Atlas (SRV format, recommended):
```
mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>?retryWrites=true&w=majority
```

Self-managed (standard format):
```
mongodb://<username>:<password>@<host>:<port>/<dbname>?authSource=admin
```

Default port: `27017`. Always URI-encode username and password if they contain special characters.

---

## Official Drivers

### Node.js / TypeScript
- **Docs**: https://www.mongodb.com/docs/drivers/node/current/
- **Get Started**: https://www.mongodb.com/docs/drivers/node/current/get-started/
- **Install**: `npm install mongodb`
- **Supports**: JavaScript and TypeScript (type definitions included)
- **Async API**: Promise-based and async/await natively supported
- **Quick Reference**: https://www.mongodb.com/docs/drivers/node/current/quick-reference/

```js
import { MongoClient } from 'mongodb';
const client = new MongoClient(process.env.MONGODB_URI);
await client.connect();
const db = client.db('mydb');
const coll = db.collection('mycollection');

// Insert
await coll.insertOne({ name: 'Alice', age: 30 });

// Find
const doc = await coll.findOne({ name: 'Alice' });

// Update
await coll.updateOne({ name: 'Alice' }, { $set: { age: 31 } });

// Delete
await coll.deleteOne({ name: 'Alice' });

// Aggregation
const results = await coll.aggregate([
  { $match: { age: { $gte: 18 } } },
  { $group: { _id: '$city', count: { $sum: 1 } } }
]).toArray();

await client.close();
```

---

### Python (PyMongo)
- **Docs**: https://www.mongodb.com/docs/drivers/pymongo/
- **Language overview**: https://www.mongodb.com/docs/drivers/python-drivers/
- **Get Started**: https://www.mongodb.com/docs/get-started/?language=python
- **Install**: `pip install pymongo`
- **Async API**: PyMongo 4.9+ includes a native async API (`AsyncMongoClient`). Motor is deprecated as of May 14, 2025 — migrate to PyMongo Async.
- **Motor deprecation**: Motor reaches end of life May 14, 2026 (critical bugs only until May 14, 2027).

```python
from pymongo import MongoClient
import os

client = MongoClient(os.environ["MONGODB_URI"])
db = client["mydb"]
coll = db["mycollection"]

# Insert
coll.insert_one({"name": "Alice", "age": 30})

# Find
doc = coll.find_one({"name": "Alice"})

# Update
coll.update_one({"name": "Alice"}, {"$set": {"age": 31}})

# Delete
coll.delete_one({"name": "Alice"})

# Aggregation
pipeline = [
    {"$match": {"age": {"$gte": 18}}},
    {"$group": {"_id": "$city", "count": {"$sum": 1}}}
]
results = list(coll.aggregate(pipeline))

client.close()
```

**Async (PyMongo 4.9+)**:
```python
from pymongo import AsyncMongoClient

async def main():
    client = AsyncMongoClient(os.environ["MONGODB_URI"])
    db = client["mydb"]
    coll = db["mycollection"]
    await coll.insert_one({"name": "Alice"})
    await client.close()
```

---

### Go
- **Docs**: https://www.mongodb.com/docs/drivers/go/current/
- **Get Started**: https://www.mongodb.com/docs/drivers/go/current/get-started/
- **Install**: `go get go.mongodb.org/mongo-driver/v2/mongo`
- **CRUD**: https://www.mongodb.com/docs/drivers/go/current/fundamentals/crud/

```go
import (
    "context"
    "go.mongodb.org/mongo-driver/v2/mongo"
    "go.mongodb.org/mongo-driver/v2/mongo/options"
    "go.mongodb.org/mongo-driver/v2/bson"
)

client, _ := mongo.Connect(options.Client().ApplyURI(os.Getenv("MONGODB_URI")))
defer client.Disconnect(context.TODO())

coll := client.Database("mydb").Collection("mycollection")

// Insert
coll.InsertOne(context.TODO(), bson.D{{"name", "Alice"}, {"age", 30}})

// Find
var result bson.M
coll.FindOne(context.TODO(), bson.D{{"name", "Alice"}}).Decode(&result)

// Update
coll.UpdateOne(context.TODO(),
    bson.D{{"name", "Alice"}},
    bson.D{{"$set", bson.D{{"age", 31}}}},
)

// Aggregation
pipeline := mongo.Pipeline{
    {{"$match", bson.D{{"age", bson.D{{"$gte", 18}}}}}},
    {{"$group", bson.D{{"_id", "$city"}, {"count", bson.D{{"$sum", 1}}}}}},
}
cursor, _ := coll.Aggregate(context.TODO(), pipeline)
```

---

### Java (Sync)
- **Docs**: https://www.mongodb.com/docs/drivers/java/sync/current/
- **Get Started**: https://www.mongodb.com/docs/drivers/java/sync/current/get-started/
- **Language overview**: https://www.mongodb.com/docs/languages/java/
- **Install (Maven)**:
  ```xml
  <dependency>
    <groupId>org.mongodb</groupId>
    <artifactId>mongodb-driver-sync</artifactId>
  </dependency>
  ```
  Use the BOM (`mongodb-driver-bom`) to manage versions. See the Get Started guide for full Gradle/Maven setup.
- **Java Reactive Streams** (async): https://www.mongodb.com/docs/languages/java/reactive-streams-driver/current/

```java
MongoClient client = MongoClients.create(System.getenv("MONGODB_URI"));
MongoDatabase db = client.getDatabase("mydb");
MongoCollection<Document> coll = db.getCollection("mycollection");

// Insert
coll.insertOne(new Document("name", "Alice").append("age", 30));

// Find
Document doc = coll.find(eq("name", "Alice")).first();

// Update
coll.updateOne(eq("name", "Alice"), set("age", 31));

// Aggregation
List<Document> results = coll.aggregate(Arrays.asList(
    match(gte("age", 18)),
    group("$city", sum("count", 1))
)).into(new ArrayList<>());
```

---

### C# / .NET
- **Docs**: https://www.mongodb.com/docs/drivers/csharp/current/
- **Get Started**: https://www.mongodb.com/docs/drivers/csharp/current/get-started/
- **Install**: `dotnet add package MongoDB.Driver`

---

### PHP
- **Docs**: https://www.mongodb.com/docs/drivers/php-drivers/
- **Install**: `composer require mongodb/mongodb`

---

### Ruby
- **Docs**: https://www.mongodb.com/docs/ruby-driver/current/
- **Install**: `gem install mongo`

---

### Rust
- **Docs**: https://www.mongodb.com/docs/drivers/rust/current/
- **Install**: `cargo add mongodb`

---

### Kotlin
- **Docs**: https://www.mongodb.com/docs/drivers/kotlin/coroutine/current/
- Coroutine-based async driver for Kotlin applications.

---

### Scala
- **Docs**: https://www.mongodb.com/docs/drivers/scala/
- Built on top of the Reactive Streams driver.

---

## ODMs and ORMs

Higher-level abstractions over the raw drivers:

- **Mongoose** (Node.js): https://www.mongodb.com/docs/drivers/odm/ — The most popular Node.js ODM. Schema-defined models, middleware, validation. Not maintained by MongoDB. `npm install mongoose`
- **Django MongoDB Backend** (Python): https://www.mongodb.com/docs/languages/python/django-mongodb/current/ — Official MongoDB integration for Django. Translates Django ORM queries to MQL.
- **MongoEngine** (Python): Third-party synchronous ORM. Built on PyMongo. See https://www.mongodb.com/docs/drivers/odm/
- **Hibernate ORM Extension** (Java): https://www.mongodb.com/docs/drivers/odm/ — Official extension that adds MongoDB support to Hibernate ORM.

---

## Common Patterns

### MongoClient pooling
`MongoClient` is expensive to construct and manages a connection pool internally. Create **one instance per application** and reuse it across requests. Do not create a new `MongoClient` per request.

### Transactions (multi-document)
MongoDB supports ACID transactions across multiple documents and collections on replica sets (Atlas included) and sharded clusters. Use sparingly — single-document operations are atomic by default, and good schema design usually eliminates the need for transactions.

```js
// Node.js example
const session = client.startSession();
session.startTransaction();
try {
  await coll1.insertOne({ ... }, { session });
  await coll2.updateOne({ ... }, { $set: { ... } }, { session });
  await session.commitTransaction();
} catch (e) {
  await session.abortTransaction();
} finally {
  session.endSession();
}
```

### Change Streams
Watch for real-time changes to a collection, database, or entire deployment:
```js
const changeStream = coll.watch();
changeStream.on('change', (change) => console.log(change));
```
Change Streams require a replica set or sharded cluster (Atlas clusters always qualify).

---

## Driver Compatibility

- **Compatibility tables** (driver vs. MongoDB server version): https://www.mongodb.com/docs/drivers/compatibility/
- All drivers support MongoDB 5.0 and later. Check the compatibility table before upgrading server or driver versions.
- **Stable API** (available in drivers 1.7+): Lets you pin to a versioned subset of the MongoDB API so server upgrades don't break your application. See https://www.mongodb.com/docs/manual/reference/stable-api/

---

## Further Reading

- [All Drivers Overview](https://www.mongodb.com/docs/drivers/)
- [Quick Start (all languages)](https://www.mongodb.com/docs/get-started/)
- [MongoDB University — free driver courses](https://learn.mongodb.com/)
- [Developer Center tutorials](https://www.mongodb.com/developer/)
