# RAG Debug API

## Overview

The `/api/rag-debug` endpoint helps you inspect what context chunks the RAG (Retrieval-Augmented Generation) pipeline is retrieving for any query. This debugging tool allows you to:

- See exactly which chunks are being retrieved from the knowledge base
- Understand why particular results appear in search results
- Debug chunk search behavior and relevance scoring
- Troubleshoot issues with missing or unexpected context
- Inspect metadata and source information for retrieved chunks

This endpoint is essential for diagnosing problems with chat answers, improving retrieval quality, and understanding how the RAG system processes queries.

---

## Endpoint Details

### `POST /api/rag-debug`

Debug the RAG retrieval pipeline by testing query embeddings and inspecting matching chunks.

#### Request Body

```json
{
  "query": "youth support program",
  "topK": 6,
  "threshold": 0.2
}
```

**Parameters:**

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `query` | string | Yes | - | The search query to debug |
| `topK` | integer | No | 5 | Number of top matching chunks to return |
| `threshold` | float | No | 0.0 | Minimum similarity score (0.0-1.0) to include results |

#### Response

```json
{
  "success": true,
  "query": "youth support program",
  "queryEmbedding": {
    "model": "text-embedding-3-small",
    "dimensions": 1536,
    "preview": [0.0234, -0.0521, 0.0891, "..."]
  },
  "results": [
    {
      "chunkId": "chunk_892",
      "content": "The Youth Support Initiative provides mentorship and counseling services for young people aged 12-25. Services include career guidance, mental health support, and educational workshops.",
      "similarity": 0.847,
      "source": {
        "fileName": "community_programs_2024.csv",
        "fileId": "file_45",
        "originalRow": 23,
        "uploadedAt": "2024-09-15T10:32:00Z"
      },
      "metadata": {
        "category": "Youth Services",
        "location": "Melbourne CBD",
        "lastUpdated": "2024-08-20"
      }
    },
    {
      "chunkId": "chunk_1203",
      "content": "Community Youth Outreach offers after-school programs, sports activities, and homework assistance for disadvantaged youth in the western suburbs.",
      "similarity": 0.782,
      "source": {
        "fileName": "outreach_services.csv",
        "fileId": "file_67",
        "originalRow": 45,
        "uploadedAt": "2024-09-20T14:15:00Z"
      },
      "metadata": {
        "category": "Community Programs",
        "location": "Western Melbourne"
      }
    }
  ],
  "totalMatches": 12,
  "retrievalTimeMs": 145
}
```

**Response Fields:**

- `success`: Whether the debug operation succeeded
- `query`: The original query string
- `queryEmbedding`: Information about the generated embedding vector
- `results`: Array of matching chunks with similarity scores
  - `chunkId`: Unique identifier for the chunk
  - `content`: The actual text content of the chunk
  - `similarity`: Cosine similarity score (0.0-1.0, higher = more relevant)
  - `source`: File and row information
  - `metadata`: Additional structured data from the original CSV
- `totalMatches`: Total number of chunks above threshold
- `retrievalTimeMs`: Time taken to retrieve results

---

## Example Usage

### Testing Search Quality

```bash
curl -X POST https://your-domain.com/api/rag-debug \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "query": "mental health services for teenagers",
    "topK": 10,
    "threshold": 0.3
  }'
```

### Comparing Query Variations

Test different phrasings to see which retrieves better results:

```json
// Query 1: "job assistance"
// Query 2: "employment support"
// Query 3: "help finding work"
```

Compare the `similarity` scores and `content` of results to understand which phrasing works best.

---

## Troubleshooting Guide

### Common Issues and Solutions

#### 1. **Bad or Irrelevant Answers**

**Symptom:** Chat provides incorrect or off-topic responses

**Debug Steps:**
- Use `/api/rag-debug` with the problematic query
- Check if retrieved chunks are relevant (read `content` field)
- Review `similarity` scores - are they too low? (< 0.6 suggests weak matches)
- Verify the correct chunks exist in the database

**Solutions:**
- If relevant chunks exist but score low, consider query rephrasing
- If relevant chunks are missing, check CSV ingestion logs
- Adjust `threshold` to filter out low-quality matches

#### 2. **Unexpected or Missing Context**

**Symptom:** Expected information doesn't appear in results

**Debug Steps:**
- Test with broader queries (more general terms)
- Check `totalMatches` - is it 0 or very low?
- Verify the source file was ingested (check `source.fileName`)
- Test with exact phrases from the missing content

**Solutions:**
- Re-run CSV ingestion if files are missing
- Check if content was chunked correctly (chunk size issues)
- Verify embeddings were generated (check for null embeddings)

#### 3. **Null or Missing Embeddings**

**Symptom:** `queryEmbedding` is null or results are empty despite data existing

**Debug Steps:**
- Check if embedding service is running
- Verify API keys for OpenAI/embedding provider
- Check database for null `embedding` columns in `file_chunks` table

**Solutions:**
- Run backfill operation to generate missing embeddings
- Check embedding service logs for errors
- Verify network connectivity to embedding API

#### 4. **Misclassified or Wrong Chunks**

**Symptom:** Results include unrelated content

**Debug Steps:**
- Review `metadata` fields to understand chunk classification
- Check if original CSV had data quality issues
- Look at `source.originalRow` to trace back to source data

**Solutions:**
- Clean and re-import source CSV files
- Add metadata filters to retrieval queries
- Review chunking strategy (chunk size and overlap settings)

#### 5. **Interpreting Similarity Scores**

**Score Ranges:**
- **0.85 - 1.0**: Excellent match, highly relevant
- **0.70 - 0.84**: Good match, relevant content
- **0.50 - 0.69**: Moderate match, may be relevant
- **0.30 - 0.49**: Weak match, possibly tangential
- **< 0.30**: Poor match, likely irrelevant

**Tips:**
- Set `threshold` to 0.6-0.7 for production use
- Lower threshold for broader exploration during debugging
- Consider semantic similarity vs. keyword matching

---

## System Flow Diagram

```mermaid
flowchart LR
    A[User] --> B[POST /api/rag-debug]
    B --> C[Generate Query Embedding]
    C --> D[OpenAI Embedding API]
    D --> E[Query Vector 1536d]
    E --> F[Database Chunk Lookup]
    F --> G[(file_chunks table)]
    G --> H[Cosine Similarity Search]
    H --> I[Filter by Threshold]
    I --> J[Top-K Results]
    J --> K[Attach Source Metadata]
    K --> L[Return Debug Output]
    L --> M[Inspect & Analyze]
    M --> N{Issue Found?}
    N -->|Yes| O[Fix Data/Config]
    N -->|No| P[Use in Production]
    O --> Q[Re-test]
    Q --> B
```

---

## Security & Privacy

### Authentication Requirements

- **Only authenticated users** can access `/api/rag-debug`
- Valid session token or API key required in Authorization header
- Unauthenticated requests return `401 Unauthorized`

### Data Visibility & Access Control

- Results respect **Row-Level Security (RLS)** policies on `file_chunks` table
- Users only see chunks from files they have permission to access
- Organization-level isolation enforced at database level
- Debug output filtered based on user's role and permissions

### Privacy Considerations

- Query text is logged for debugging purposes (check retention policies)
- Similarity scores and chunk content may contain sensitive information
- Ensure proper access controls before sharing debug output
- Consider PII redaction in logs and responses

### Rate Limiting

- Debug endpoint may have stricter rate limits than production endpoints
- Avoid running automated tests at high frequency
- Use caching for repeated queries

---

## Related Documentation

- **[RAG Pipeline](RAG-Pipeline)** - Overview of the complete RAG architecture and retrieval process
- **[Data Model (Supabase)](Data-Model)** - Database schema including `file_chunks` table structure and embedding storage
- **[CSV Ingestion & Backfill](API-Ingest-and-Backfill)** - How to import CSV files and generate embeddings for all chunks

---

## Additional Tips

### Best Practices for Debugging

1. **Start with known-good queries** - Test with queries you know should work
2. **Test incrementally** - Add complexity gradually to isolate issues
3. **Compare variations** - Try synonyms and rephrasing to understand semantic matching
4. **Check the source** - Always verify the original CSV data is correct
5. **Monitor scores** - Track similarity score distributions over time

### Performance Optimization

- Use reasonable `topK` values (5-20 typically sufficient)
- Set appropriate `threshold` to reduce unnecessary results
- Cache debug results for repeated queries
- Monitor `retrievalTimeMs` to identify slow queries

### Integration with Development Workflow

1. Import new CSV files via ingestion API
2. Test retrieval with `/api/rag-debug`
3. Verify chunk quality and relevance
4. Adjust chunking or metadata if needed
5. Re-import and re-test
6. Deploy to production once validated