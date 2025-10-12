## Overview

The API Ingest and Backfill system transforms CSV or document uploads into searchable, semantically-enriched data that powers the Deco RAG (Retrieval-Augmented Generation) pipeline. By parsing uploaded files, splitting content into manageable chunks and generating vector embeddings, this system enables intelligent search and retrieval across your data.

---

## Workflow Summary

### 1. POST /api/ingest-csv

Accepts a CSV file upload and processes it through the following steps:
- **Parse CSV rows**: Reads and validates the uploaded CSV file
- **Create document records**: Generates entries in the `documents` table
- **Split into text chunks**: Breaks content into smaller, semantically meaningful segments
- **Generate embeddings**: Uses OpenAI API to create vector embeddings for each chunk
- **Store in file_chunks**: Saves chunks with their vector representations in the `file_chunks` table

### 2. POST /api/backfill-file-chunks

Scans the database for chunks missing embeddings and processes them:
- **Identify missing embeddings**: Queries `file_chunks` for rows with null vector columns
- **Batch processing**: Processes chunks in configurable batches (default: 200)
- **Generate embeddings**: Creates vector embeddings for unprocessed chunks
- **Update records**: Writes embeddings back to the `file_chunks` table

### 3. Chunks Indexed for Search

Once embedded, chunks are automatically available for:
- Semantic search via vector similarity
- RAG pipeline retrieval
- Context generation for AI responses

---

## API Endpoints

### POST /api/ingest-csv

**Request:**
```bash
curl -X POST https://your-domain.com/api/ingest-csv \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@data.csv" \
  -F "project_id=12345"
```

**Example CSV Format:**
```csv
title,content,category
"Product Overview","Our flagship product offers...","Documentation"
"User Guide","To get started, follow these steps...","Tutorial"
"FAQ","Common questions and answers...","Support"
```

**Response (Success):**
```json
{
  "success": true,
  "documents_created": 3,
  "chunks_created": 47,
  "embeddings_generated": 47,
  "file_id": "file_abc123",
  "processing_time_ms": 2341
}
```

**Response (Error):**
```json
{
  "success": false,
  "error": "File size exceeds 50MB limit",
  "code": "FILE_TOO_LARGE"
}
```

---

### POST /api/backfill-file-chunks

**Request:**
```bash
curl -X POST https://your-domain.com/api/backfill-file-chunks \
  -H "Authorization: Bearer YOUR_SERVICE_ROLE_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "batch_size": 200,
    "project_id": 12345
  }'
```

**Response (Success):**
```json
{
  "success": true,
  "chunks_processed": 200,
  "embeddings_generated": 200,
  "remaining_chunks": 450,
  "processing_time_ms": 5823,
  "cost_estimate_usd": 0.12
}
```

**Response (No Work Needed):**
```json
{
  "success": true,
  "chunks_processed": 0,
  "message": "All chunks already have embeddings"
}
```

---

## System Architecture

```mermaid
flowchart LR
    A[CSV Upload] --> B[POST /api/ingest-csv]
    B --> C[Parse CSV Rows]
    C --> D[Create Document Records]
    D --> E[Generate Text Chunks]
    E --> F[OpenAI Embedding API]
    F --> G[Store in file_chunks table]
    G --> H[Chunks Indexed for Vector Search]
    H --> I[RAG Pipeline Retrieval]
    
    J[Missing Embeddings] --> K[POST /api/backfill-file-chunks]
    K --> L[Batch Query Chunks]
    L --> F
    
    style B fill:#e1f5ff
    style K fill:#e1f5ff
    style F fill:#fff4e1
    style I fill:#e8f5e9
```

---

## Integration with Data Model

### Database Tables

The ingestion system integrates with three core tables:

#### 1. **files** table
- Stores metadata about uploaded files
- Tracks upload status, file size, MIME type
- Links to user and project

#### 2. **documents** table
- One record per logical document (CSV row or file)
- Contains title, content, category, tags
- References parent `file_id`

#### 3. **file_chunks** table
- Stores text chunks split from documents
- **vector column**: Contains OpenAI embeddings (1536 dimensions)
- Includes chunk metadata: position, token count, overlap
- Powers vector similarity search for RAG

### How Chunk Embeddings Power RAG

1. **User Query**: "How do I reset my password?"
2. **Query Embedding**: Convert query to vector using OpenAI
3. **Vector Search**: Find top-k similar chunks in `file_chunks` using cosine similarity
4. **Context Assembly**: Retrieved chunks provide context to LLM
5. **Response Generation**: LLM generates answer using retrieved context

For more details, see [RAG Pipeline](#) documentation.