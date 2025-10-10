# RAG Pipeline

## Introduction

**RAG (Retrieval-Augmented Generation)** grounds AI answers in facts by injecting context from relevant documents. Instead of relying solely on the model's pre-trained knowledge, the RAG pipeline dynamically retrieves semantically similar document chunks and includes them in the prompt, ensuring responses are accurate, up-to-date, and traceable to source material.

## Architecture Flow

The following diagram illustrates the end-to-end RAG workflow:

```mermaid
graph LR
    A[User Query] --> B[Embed Query]
    B --> C[Supabase Similarity Search]
    C --> D[Fetch Top-K Chunks]
    D --> E[Append to System Prompt]
    E --> F[OpenAI GPT Response]
    F --> G[Return + Log to messages]
```

## Detailed Workflow

Each step in the RAG pipeline plays a critical role in delivering grounded, contextual responses:

### 1. User Message Embedded
- **Action**: The incoming user query is converted into a high-dimensional vector using OpenAI's **text-embedding-3-small** model.
- **Purpose**: This embedding captures the semantic meaning of the query, enabling similarity-based retrieval.

### 2. Supabase RPC Similarity Search
- **Action**: The embedded query is passed to the Supabase RPC function **`match_file_chunks`**, which runs a cosine similarity search on the `file_chunks` table (specifically the `vector` column).
- **Purpose**: Efficiently identifies document chunks that are semantically similar to the user's query.
- **Implementation**: Uses pgvector extension in PostgreSQL for fast vector operations.

### 3. Retrieve Top-K Semantically Similar Chunks
- **Action**: The RPC returns the top K chunks (typically 3-5) ranked by similarity score, along with metadata such as:
  - Chunk content/text
  - Source document ID
  - Similarity score
  - Chunk position/index
- **Purpose**: Provides the most relevant context while staying within model token limits.

### 4. Chunks Injected into Full Prompt
- **Action**: The retrieved chunks are formatted and prepended/appended to the system prompt before being sent to the LLM.
- **Considerations**:
  - **Context Window Management**: Total prompt length (system + chunks + user message + history) must fit within the model's context window (e.g., 128K tokens for GPT-4o mini).
  - **Prioritization**: Chunks may be truncated or filtered based on relevance scores if token budget is tight.

### 5. Send to OpenAI GPT-4o Mini
- **Action**: The augmented prompt is sent to **GPT-4o mini** for generation.
- **Purpose**: The model uses both its pre-trained knowledge and the injected document context to generate a grounded, factual response.

### 6. Response Saved and Returned
- **Action**: The generated response is:
  - Saved to the `messages` table (linked to the conversation)
  - Returned to the user
  - Conversation summary is updated periodically (every N turns) to maintain context in long conversations.
- **Purpose**: Maintains conversation history and enables future context retrieval.

## Database Components

### file_chunks Table
The core data structure for RAG:
- **`id`**: Unique identifier for each chunk
- **`document_id`**: Foreign key linking to parent document
- **`content`**: The actual text content of the chunk
- **`vector`**: 1536-dimensional embedding (from text-embedding-3-small)
- **`chunk_index`**: Position of chunk within the original document
- **`metadata`**: Additional JSON metadata (e.g., page numbers, section headers)

### Embeddings
- **Model**: OpenAI text-embedding-3-small (1536 dimensions)
- **Storage**: PostgreSQL with pgvector extension
- **Indexing**: HNSW or IVFFlat index on the vector column for fast approximate nearest neighbor search

### RPCs (Remote Procedure Calls)
- **`match_file_chunks(query_embedding, match_threshold, match_count)`**:
  - Accepts query embedding vector
  - Returns top N chunks with similarity scores above threshold
  - Implements efficient vector similarity search

## Debugging and Inspection

### `/api/rag-debug` Endpoint
A dedicated debugging endpoint for inspecting RAG pipeline behavior:

**Features**:
- Shows which chunks were retrieved for a given query
- Displays similarity scores for each chunk
- Reveals chunk content and metadata
- Helps diagnose why certain answers were generated

**Usage**:
```bash
POST /api/rag-debug
{
  "query": "How does authentication work?",
  "k": 5
}
```

**Response**:
```json
{
  "query_embedding": [...],
  "matches": [
    {
      "chunk_id": 123,
      "content": "...",
      "similarity_score": 0.87,
      "document_id": 45,
      "metadata": {...}
    },
    ...
  ]
}
```

## Security Considerations

⚠️ **Public Access Warning**: The `documents` and `file_chunks` tables may contain sensitive information. Ensure:
- Row-level security (RLS) policies are enabled on Supabase
- Access is restricted based on user permissions and document visibility settings
- Embedding generation doesn't expose private data
- RAG responses respect the same access controls as the source documents

**Best Practices**:
- Filter chunks based on user permissions before retrieval
- Implement audit logging for sensitive document access
- Consider data classification tags in metadata

## Related Documentation

- **[Data Model](Data-Model)**: Detailed schema for `documents` and `file_chunks` tables
- **[System Overview](System-Overview)**: High-level architecture and component interaction
- **[RAG Debug API](RAG-Debug-API)**: Complete API reference for debugging endpoint

## Future Improvements

Potential enhancements to consider:

### Enhanced Reranking
- **Current**: Simple cosine similarity
- **Future**: Two-stage retrieval with cross-encoder reranking
- **Benefit**: More accurate relevance scoring, especially for complex queries

### Filter Policies
- **Current**: Basic permission checks
- **Future**: Fine-grained filters (date ranges, document types, user tags)
- **Benefit**: More targeted retrieval, reduced noise

### Chunk Summarization
- **Current**: Raw chunk text injected
- **Future**: Dynamically summarize long chunks to save tokens
- **Benefit**: Fit more context within token limits

### Hybrid Search
- **Current**: Pure vector similarity
- **Future**: Combine vector search with keyword/BM25 search
- **Benefit**: Better handling of exact matches and rare terms

### Citation Tracking
- **Current**: Basic metadata in chunks
- **Future**: Automatic inline citations with source links in responses
- **Benefit**: Improved transparency and verifiability

### Adaptive Context Window
- **Current**: Fixed K chunks
- **Future**: Dynamically adjust number of chunks based on query complexity and available budget
- **Benefit**: Optimized token usage and cost efficiency

---

*Last updated: October 2025*