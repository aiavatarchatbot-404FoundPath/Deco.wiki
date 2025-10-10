# API Ingest and Backfill

## Overview

The API Ingest and Backfill system transforms CSV or document uploads into searchable, semantically-enriched data that powers the Deco RAG (Retrieval-Augmented Generation) pipeline. By parsing uploaded files, splitting content into manageable chunks, and generating vector embeddings, this system enables intelligent search and retrieval across your data.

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

## Security and Limits

### Authentication Requirements
- **API Key**: All requests must include a valid API key in the Authorization header
- **Service Role**: Backfill operations require service-role level permissions
- **User Authorization**: Only authorized users can upload files (checked against project permissions)

### File Size Limits
- Maximum file size: **50MB** per upload
- Maximum CSV rows: **100,000** rows per file
- Maximum chunk size: **2,000 tokens** (approximately 1,500 words)

### Rate Limits
- **Ingestion**: 10 requests per minute per user
- **Backfill**: 5 requests per minute per project
- **Embedding API**: Subject to OpenAI rate limits (check current tier)

### Batch Limits
- Default batch size: **200 chunks**
- Maximum batch size: **500 chunks**
- Recommended batch size for cost optimization: **100-200 chunks**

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

---

## Best Practices

### CSV Formatting
- **Use UTF-8 encoding** to avoid character encoding issues
- **Include headers**: First row should contain column names
- **Escape special characters**: Use quotes for fields containing commas or newlines
- **Consistent structure**: Maintain consistent column order across uploads
- **Clean data**: Remove HTML tags, excessive whitespace, and special formatting

### Handling Unsupported File Types
- Currently supported: **CSV, TXT, MD**
- For PDF/DOCX: Pre-convert to CSV or TXT before upload
- Binary files: Extract text content first using appropriate parsers
- Images: Use OCR services before ingestion

### Monitoring Embedding Usage and Costs
- **Track API calls**: Monitor OpenAI API usage dashboard
- **Estimate costs**: ~$0.0001 per 1K tokens (ada-002 model)
- **Optimize chunk size**: Larger chunks = fewer embeddings = lower cost
- **Batch processing**: Use backfill endpoint during off-peak hours
- **Set budgets**: Configure spending alerts in OpenAI dashboard

### API Error Handling

**Common Errors:**

| Error Code | Description | Solution |
|------------|-------------|----------|
| `FILE_TOO_LARGE` | File exceeds 50MB | Split into smaller files |
| `INVALID_CSV` | Malformed CSV format | Validate CSV structure |
| `EMBEDDING_FAILED` | OpenAI API error | Check API key and quota |
| `UNAUTHORIZED` | Invalid or missing API key | Verify authentication |
| `RATE_LIMIT_EXCEEDED` | Too many requests | Wait and retry with backoff |

**Retry Strategy:**
```javascript
const retryWithBackoff = async (fn, maxRetries = 3) => {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error) {
      if (error.code === 'RATE_LIMIT_EXCEEDED' && i < maxRetries - 1) {
        await new Promise(resolve => setTimeout(resolve, 2 ** i * 1000));
      } else {
        throw error;
      }
    }
  }
};
```

### Performance Tips
- **Pre-validate files**: Check format and size before uploading
- **Use batch uploads**: Group related documents in single CSV
- **Schedule backfills**: Run during low-traffic periods
- **Monitor queue depth**: Track pending chunks in database
- **Cache embeddings**: Avoid re-embedding identical content

---

## Related Documentation

- **[Data Model](#)**: Detailed schema for files, documents, and file_chunks tables
- **[RAG Pipeline](#)**: How embeddings power semantic search and retrieval
- **[CSV Ingestion Troubleshooting](#)**: Common issues and solutions for CSV uploads
- **[Vector Search Configuration](#)**: Optimizing similarity search performance
- **[Authentication & Authorization](#)**: API key management and permissions

---

## Quick Start Example

```bash
# 1. Upload a CSV file
curl -X POST https://your-domain.com/api/ingest-csv \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "file=@docs.csv" \
  -F "project_id=12345"

# 2. Check for any missing embeddings
curl -X POST https://your-domain.com/api/backfill-file-chunks \
  -H "Authorization: Bearer YOUR_SERVICE_ROLE_KEY" \
  -H "Content-Type: application/json" \
  -d '{"batch_size": 200, "project_id": 12345}'

# 3. Verify chunks are searchable (example query)
curl -X POST https://your-domain.com/api/search \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "user authentication", "project_id": 12345, "limit": 5}'
```

---

## Support

For issues or questions:
- Check [CSV Ingestion Troubleshooting](#)
- Review [API Error Codes](#)
- Contact support with error logs and request IDs