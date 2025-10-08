# Retrieval-Augmented Generation (RAG) Pipeline

**Objective:** Keep AI answers grounded and factual.

## Workflow
1. User query → embed using `text-embedding-3-small`
2. Supabase RPC `match_file_chunks` searches top-K relevant chunks
3. Context appended to system prompt for GPT-4o mini
4. Model generates response → stored in `messages`
5. Conversation summary refreshed every N turns

**Debugging**
- `/api/rag-debug` shows retrieved chunks and similarity.
