# MongoDB AI Integration Reference

> MongoDB Atlas is an AI-ready database platform. It stores operational data, metadata, and vector embeddings in the same database, supports semantic search via `$vectorSearch`, and integrates natively with all major AI frameworks. Use it as the data layer for RAG pipelines, AI agents, and production generative AI applications.

## Core Docs

- [AI Integrations Index](https://www.mongodb.com/docs/atlas/ai-integrations/)
- [Atlas Vector Search Overview](https://www.mongodb.com/docs/atlas/atlas-vector-search/vector-search-overview/)
- [RAG with MongoDB](https://www.mongodb.com/docs/atlas/atlas-vector-search/rag/)
- [Build AI Agents with MongoDB](https://www.mongodb.com/docs/atlas/atlas-vector-search/ai-agents/)
- [GenAI Showcase (Python notebooks)](https://github.com/mongodb-developer/GenAI-Showcase)
- [MCP Server](https://www.mongodb.com/docs/mcp-server/) — see also `/mcp-server.md`

---

## MongoDB as an AI Data Platform

MongoDB serves multiple roles in AI applications within a single deployment:

| Role | MongoDB Feature |
|---|---|
| Operational data store | Standard collections, CRUD, aggregation |
| Vector database | Atlas Vector Search (`$vectorSearch`) |
| Full-text search | Atlas Search (`$search`) |
| Agent memory (short-term) | Collections storing conversation history; LangGraph checkpointer |
| Agent memory (long-term) | Collections with semantic retrieval via vector search |
| Agentic RAG knowledge base | Chunked documents with embeddings + `$vectorSearch` |
| Document intelligence | Vector + full-text hybrid search on unstructured documents |
| Time-series data | Atlas Time Series collections |

---

## Vector Search

See `/atlas-search.md` for full syntax. Key facts for AI developers:

- Store embeddings as BSON `double` arrays, max **4096 dimensions**.
- Use `$vectorSearch` as the first stage of an aggregation pipeline.
- Supports ANN (fast, approximate) and ENN (exact, slower) search.
- Pre-filter on metadata fields before the vector search using the `filter` option.
- Combine with `$search` (full-text) for hybrid search.
- Retrieve similarity score: `{ $meta: "vectorSearchScore" }`.
- Automated Embedding: Atlas can auto-generate embeddings using Voyage AI — no embedding code needed.

**Supported embedding models** (examples — use any model whose output fits ≤ 4096 dims):
- OpenAI `text-embedding-3-small` (1536 dims), `text-embedding-3-large` (3072 dims)
- Voyage AI `voyage-3`, `voyage-3-lite`, `voyage-context-3` (recommended by MongoDB)
- Cohere `embed-english-v3.0` (1024 dims)
- Google `text-embedding-004`
- Ollama local models

---

## RAG (Retrieval-Augmented Generation)

RAG augments LLM responses with relevant data retrieved from your own documents.

**Basic RAG flow:**
1. **Ingest**: Chunk documents → generate embeddings → store in MongoDB with metadata.
2. **Retrieve**: Embed the user query → run `$vectorSearch` → retrieve top-k relevant chunks.
3. **Generate**: Pass retrieved chunks + query to LLM → return response.

- [RAG Tutorial](https://www.mongodb.com/docs/atlas/atlas-vector-search/rag/)
- [Chatbot Demo Builder](https://www.mongodb.com/products/platform/atlas-vector-search#playground) — no-code RAG demo

**Ingestion pattern (Node.js + OpenAI):**
```js
import { MongoClient } from 'mongodb';
import OpenAI from 'openai';

const openai = new OpenAI();
const client = new MongoClient(process.env.MONGODB_URI);
const coll = client.db("ragdb").collection("documents");

async function ingestDocument(text, metadata) {
  const response = await openai.embeddings.create({
    model: "text-embedding-3-small",
    input: text,
  });
  const embedding = response.data[0].embedding;
  await coll.insertOne({ text, embedding, ...metadata });
}
```

**Retrieval pattern:**
```js
async function retrieve(queryText, k = 5) {
  const response = await openai.embeddings.create({
    model: "text-embedding-3-small",
    input: queryText,
  });
  const queryEmbedding = response.data[0].embedding;

  return coll.aggregate([
    {
      $vectorSearch: {
        index: "vector_index",
        path: "embedding",
        queryVector: queryEmbedding,
        numCandidates: 100,
        limit: k,
      }
    },
    { $project: { text: 1, score: { $meta: "vectorSearchScore" }, _id: 0 } }
  ]).toArray();
}
```

---

## AI Agents with MongoDB

MongoDB provides the data infrastructure for building production AI agents:

- **Agentic RAG tools**: Define vector search and full-text search as callable tools for your agent.
- **Short-term memory**: Store conversation history in a MongoDB collection; use the MongoDB LangGraph checkpointer for stateful multi-turn conversations.
- **Long-term memory**: Store important interactions with embeddings; retrieve semantically relevant memories using `$vectorSearch`.

- [Build AI Agents with MongoDB](https://www.mongodb.com/docs/atlas/atlas-vector-search/ai-agents/)
- [Build an Agent with LangGraph + MongoDB (Python)](https://www.mongodb.com/docs/atlas/ai-integrations/langgraph/build-agents/)
- [Build an Agent with LangGraph.js + MongoDB (Node.js)](https://www.mongodb.com/docs/atlas/ai-integrations/langgraph-js/build-agents/)
- [Agentic RAG with CrewAI + MongoDB](https://www.mongodb.com/docs/atlas/ai-integrations/crewai/build-agents/)

**MongoDB LangGraph Checkpointer (Python)**:
```python
from langchain_mongodb.chat_message_histories import MongoDBChatMessageHistory
from langgraph.checkpoint.mongodb import MongoDBSaver

# Short-term memory: MongoDB checkpointer for LangGraph
checkpointer = MongoDBSaver.from_conn_string(os.environ["MONGODB_URI"])
graph = workflow.compile(checkpointer=checkpointer)

# Invoke with a thread ID for per-conversation memory
result = graph.invoke(
    {"messages": [HumanMessage(content="Tell me about MongoDB")]},
    config={"configurable": {"thread_id": "user-123-session-456"}}
)
```

---

## Framework Integrations

MongoDB maintains official integrations with all major AI frameworks. All integrations use Atlas Vector Search as the vector store.

### LangChain (Python and JS/TS)

- **Python docs**: https://www.mongodb.com/docs/atlas/ai-integrations/langchain/
- **JS/TS docs**: https://www.mongodb.com/docs/atlas/ai-integrations/langchain-js/
- **Install (Python)**: `pip install langchain-mongodb`
- **Install (JS)**: `npm install @langchain/mongodb`

```python
from langchain_mongodb import MongoDBAtlasVectorSearch
from langchain_openai import OpenAIEmbeddings

vector_store = MongoDBAtlasVectorSearch(
    collection=coll,
    embedding=OpenAIEmbeddings(),
    index_name="vector_index",
    relevance_score_fn="cosine",
)

# Add documents
vector_store.add_texts(["MongoDB is a document database", "Vector search is powerful"])

# Similarity search
results = vector_store.similarity_search("what is MongoDB?", k=3)

# Use as a LangChain retriever
retriever = vector_store.as_retriever(search_kwargs={"k": 5})
```

### LangGraph (Python and JS/TS)
- **Python agent tutorial**: https://www.mongodb.com/docs/atlas/ai-integrations/langgraph/build-agents/
- **JS/TS agent tutorial**: https://www.mongodb.com/docs/atlas/ai-integrations/langgraph-js/build-agents/
- **MongoDB checkpointer (Python)**: `pip install langgraph-checkpoint-mongodb`
- **MongoDB checkpointer (JS)**: `npm install @langchain/langgraph-checkpoint-mongodb`

### LlamaIndex (Python)
- **Docs**: https://www.mongodb.com/docs/atlas/ai-integrations/llamaindex/
- **Install**: `pip install llama-index-vector-stores-mongodb`

```python
from llama_index.vector_stores.mongodb import MongoDBAtlasVectorSearch
from llama_index.core import VectorStoreIndex, StorageContext

vector_store = MongoDBAtlasVectorSearch(
    mongodb_client=client,
    db_name="ragdb",
    collection_name="documents",
    vector_index_name="vector_index",
)
storage_context = StorageContext.from_defaults(vector_store=vector_store)
index = VectorStoreIndex.from_documents(documents, storage_context=storage_context)
query_engine = index.as_query_engine()
response = query_engine.query("What is MongoDB?")
```

### CrewAI (Python)
- **Docs**: https://www.mongodb.com/docs/atlas/ai-integrations/crewai/
- **Agentic RAG tutorial**: https://www.mongodb.com/docs/atlas/ai-integrations/crewai/build-agents/
- MongoDB Vector Search Tool available as a native CrewAI tool.

### Haystack (Python)
- **Docs**: https://www.mongodb.com/docs/atlas/ai-integrations/haystack/
- **Install**: `pip install mongodb-haystack`
- MongoDB Atlas Document Store available as a Haystack document store.

### Spring AI (Java)
- **Docs**: https://www.mongodb.com/docs/atlas/ai-integrations/spring-ai/
- MongoDB Atlas Vector Store available as a Spring AI VectorStore.

### Semantic Kernel (C#)
- **Docs**: https://www.mongodb.com/docs/atlas/ai-integrations/semantic-kernel/
- MongoDB Atlas Vector Store available as a Semantic Kernel memory store.

### LangChain4j (Java)
- **Docs**: https://www.mongodb.com/docs/atlas/ai-integrations/langchain4j/
- MongoDB Atlas Vector Store available.

### Vercel AI SDK (JS/TS)
- Community-supported integration. See the AI Integrations index for current status.

---

## LLM Provider Integration

MongoDB works with any LLM via standard APIs. No special integration needed — connect to your LLM provider independently and use MongoDB for storage and retrieval.

Commonly used with:
- **OpenAI** (GPT-4o, o3, embeddings via `text-embedding-3-*`)
- **Anthropic** (Claude via API)
- **Google** (Gemini via Vertex AI or AI Studio)
- **Cohere** (embeddings + reranking)
- **Voyage AI** (MongoDB's recommended embedding provider; Voyage AI is an Anthropic company)
- **Ollama** (local models)
- **AWS Bedrock**, **Azure OpenAI**

---

## Voyage AI (Recommended Embeddings)

MongoDB recommends Voyage AI embedding models for best performance with MongoDB Vector Search. Voyage AI was acquired by Anthropic.

- **Install**: `pip install voyageai`
- **Models**: `voyage-3`, `voyage-3-lite`, `voyage-context-3`, `voyage-code-3`, `voyage-finance-2`
- **API**: https://docs.voyageai.com/

```python
import voyageai

vo = voyageai.Client(api_key=os.environ["VOYAGE_API_KEY"])
result = vo.embed(["MongoDB is a document database"], model="voyage-3")
embedding = result.embeddings[0]  # list of floats
```

Voyage AI embeddings can also be automatically generated by Atlas Vector Search via Automated Embedding (no embedding code needed). See `/atlas-search.md`.

---

## Agentic Architecture Patterns

### Pattern 1: Single-Agent RAG
One agent with vector search tool(s) for retrieval. Simple, suitable for question-answering applications.

### Pattern 2: Multi-Agent with MongoDB State
Multiple specialized agents. MongoDB stores shared state, conversation history, and retrieved context. LangGraph or similar framework orchestrates agents.

### Pattern 3: Self-Correcting RAG (LangGraph)
A retrieval agent that grades document relevance and rewrites queries if retrieved documents are not relevant. Uses MongoDB checkpointer for conversation persistence.
- Reference architecture: https://www.mongodb.com/docs/atlas/architecture/current/solutions-library/document-intelligence/

### Pattern 4: Long-Term Memory Agent
Stores important interactions as embeddings. Semantically retrieves relevant past experiences to inform future responses.
- Tutorial: https://www.mongodb.com/docs/atlas/ai-integrations/langgraph/build-agents/

---

## Architecture Reference: Solutions Library

MongoDB's Solutions Library contains production-ready reference architectures for common AI use cases. Recommended starting points for agents building AI applications:

- [Building Continuously Updating RAG Applications](https://www.mongodb.com/docs/atlas/architecture/current/solutions-library/rag-applications/): Use Atlas Stream Processing and Vector Search together to keep embeddings current as source data changes.
- [Context-Aware RAG for Technical Docs](https://www.mongodb.com/docs/atlas/architecture/current/solutions-library/rag-technical-documents/): Transform technical documentation into an intelligent retrieval system with code examples.
- [Document Intelligence with Agentic AI](https://www.mongodb.com/docs/atlas/architecture/current/solutions-library/document-intelligence/): Self-correcting agentic RAG pipeline for document-heavy workloads (financial services focused but generally applicable).
- [Agentic Voice Assistant for Airport Operations](https://www.mongodb.com/docs/atlas/architecture/current/solutions-library/agentic-airport-operations/): End-to-end agentic pipeline with voice input, demonstrating tool use and real-time data retrieval.
- [AI Agent Workflows for Insurance Claims Processing](https://www.mongodb.com/docs/atlas/architecture/current/solutions-library/insurance-agentic-claims/): Multi-step agentic workflow with MongoDB as the state and knowledge store.
- [Multi-Agent AI Predictive Maintenance](https://www.mongodb.com/docs/atlas/architecture/current/solutions-library/multi-agent-predictive-maintenance/): Multi-agent coordination pattern with shared MongoDB state.
- [Full Solutions Library Index](https://www.mongodb.com/docs/atlas/architecture/current/solutions-library/): Browse all reference architectures by industry and use case.

---

## Chunking Strategies for RAG

Before ingesting documents, chunk them into smaller pieces for effective retrieval. MongoDB does not enforce a chunking strategy — choose based on your data and retrieval needs.

Common approaches:
- **Fixed-size chunking**: Split by character count (e.g., 512 tokens, 20% overlap). Simple baseline.
- **Recursive character splitting**: Split on paragraph/sentence boundaries, falling back to characters. Preserves context.
- **Semantic chunking**: Group sentences by semantic similarity. Produces more coherent chunks but slower.
- **Parent-document retrieval**: Store small chunks for retrieval but return larger parent chunks to the LLM.
- **Contextual retrieval** (Anthropic): Prepend context to each chunk using Claude before embedding.

- [Chunking Strategies Notebook](https://github.com/mongodb-developer/GenAI-Showcase) — practical Python notebook with Ragas evaluation.

---

## Production Considerations

- **Embedding consistency**: Use the same model for ingestion and query embedding. Mismatched models will produce incorrect results.
- **Index configuration**: Choose `numDimensions` to match your model's output dimension exactly.
- **`numCandidates`**: Must be ≥ `limit`. Larger values increase recall but reduce speed. Start with 10× your limit.
- **Atlas cluster tier**: M10+ required for Atlas Search and Atlas Vector Search. M30+ recommended for production vector search workloads.
- **Connection pooling**: Reuse `MongoClient` instances — create one per application, not per request.
- **Monitoring**: Use Atlas Performance Advisor and Atlas Metrics to monitor query latency.

---

## Further Reading

- [Atlas Vector Search Tutorials](https://www.mongodb.com/docs/atlas/atlas-vector-search/tutorials/)
- [MongoDB AI use case page](https://www.mongodb.com/solutions/use-cases/artificial-intelligence)
- [GenAI Showcase GitHub](https://github.com/mongodb-developer/GenAI-Showcase) — extensive collection of runnable notebooks
- [MongoDB University: AI Applications](https://learn.mongodb.com/)
