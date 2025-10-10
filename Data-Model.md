# Data Model (Supabase)

## Overview

Deco uses **Supabase** as its managed backend-as-a-service platform, providing:
- **PostgreSQL database**: Stores all conversation, user, and RAG data
- **Authentication**: User management and JWT-based auth
- **File storage**: Bucket storage for document uploads and avatar files
- **Realtime API**: WebSocket-based real-time subscriptions for live updates

Supabase handles infrastructure concerns, allowing the project to focus on the chatbot logic, RAG pipeline, and safety features.

---

## Table Overview

### conversations
Tracks individual chat sessions.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key, unique conversation identifier |
| `created_by` | uuid | Foreign key to auth.users, owner of conversation |
| `is_group` | boolean | Indicates if conversation involves multiple participants |
| `title` | text | Human-readable conversation name |
| `created_at` | timestamptz | Timestamp of conversation creation |

**RLS**: Enabled. Users can only access their own conversations.

**Relationships**: One conversation has many messages.

---

### messages
Stores individual chat messages within conversations.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key, unique message identifier |
| `client_id` | text | Client-side ID for optimistic updates |
| `conversation_id` | uuid | Foreign key to conversations table |
| `sender_id` | uuid | Foreign key to auth.users, message author |
| `content` | text | Message text content |
| `role` | text | Message role: 'user', 'assistant', or 'system' |
| `created_at` | timestamptz | Timestamp of message creation |
| `metadata` | jsonb | Additional message metadata (e.g., tool calls) |

**RLS**: Enabled. Users can only access messages from their conversations.

**Relationships**: Many messages belong to one conversation.

---

### profiles
User metadata and profile information.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key, matches auth.users.id |
| `display_name` | text | User's display name |
| `avatar_url` | text | URL to user's avatar image |
| `bio` | text | User biography/description |
| `created_at` | timestamptz | Profile creation timestamp |
| `updated_at` | timestamptz | Last profile update timestamp |

**RLS**: Enabled. Users can read all profiles but only update their own.

**Relationships**: One-to-one with auth.users.

---

### mood_checkins
Tracks users' emotional state entries over time.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `user_id` | uuid | Foreign key to auth.users |
| `mood` | text | Mood category (e.g., 'happy', 'anxious', 'calm') |
| `intensity` | integer | Mood intensity level (1-10) |
| `notes` | text | Optional user notes about their mood |
| `created_at` | timestamptz | Check-in timestamp |

**RLS**: Enabled. Users can only access their own mood check-ins.

**Relationships**: Many mood check-ins belong to one user.

---

### documents
Context sources used for RAG (Retrieval-Augmented Generation).

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `title` | text | Document title |
| `source` | text | Source URL or file path |
| `created_at` | timestamptz | Document ingestion timestamp |

**RLS**: ⚠️ **Disabled** (marked as "Unrestricted"). All authenticated users can access all documents. This is intentional for RAG context sharing but requires monitoring.

**Relationships**: One document has many file_chunks.

---

### file_chunks
Embedded text chunks for vector search in RAG pipeline.

| Column | Type | Description |
|--------|------|-------------|
| `row_id` | int8 | Primary key, sequential chunk identifier |
| `file` | text | Source document identifier |
| `chunk_id` | text | Unique chunk identifier |
| `content` | text | Chunk text content |
| `embedding` | vector | Text embedding for similarity search |
| `metadata` | jsonb | Additional chunk metadata |

**RLS**: ⚠️ **Disabled** (marked as "Unrestricted"). Allows RAG pipeline to query all chunks efficiently. Monitor for sensitive data leakage.

**Relationships**: Many chunks belong to one document.

---

### files
Metadata for uploaded files (used with RAG ingestion).

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `filename` | text | Original file name |
| `storage_path` | text | Path in Supabase Storage |
| `mime_type` | text | File MIME type |
| `size` | integer | File size in bytes |
| `uploaded_by` | uuid | Foreign key to auth.users |
| `created_at` | timestamptz | Upload timestamp |

**RLS**: ⚠️ **Disabled** (marked as "Unrestricted").

---

### temporary_avatars
Tracks anonymous user avatars for temporary sessions.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `owner_id` | uuid | Foreign key to auth.users |
| `conversation_id` | uuid | Associated conversation |
| `session_id` | text | Anonymous session identifier |
| `avatar_data` | jsonb | Avatar configuration (appearance, style) |
| `created_at` | timestamptz | Avatar creation timestamp |

**RLS**: Enabled with 4 policies. Users can only access avatars for their sessions.

**Relationships**: Linked to users and conversations.

---

### latest_temporary_avatar (view)
Database view that fetches the most recent temporary avatar for a given session.

**RLS**: ⚠️ **Disabled** (marked as "Unrestricted"). Views inherit security from underlying tables, but this requires extra attention.

---

### conversation_participants
Junction table for multi-user conversations.

| Column | Type | Description |
|--------|------|-------------|
| `conversation_id` | uuid | Foreign key to conversations |
| `user_id` | uuid | Foreign key to auth.users |
| `joined_at` | timestamptz | When user joined conversation |
| `role` | text | Participant role (e.g., 'member', 'moderator') |

**RLS**: Enabled. Users can only see participants in conversations they're part of.

**Relationships**: Many-to-many between conversations and users.

---

### companion_avatars
Stores AI companion avatar configurations.

| Column | Type | Description |
|--------|------|-------------|
| `id` | uuid | Primary key |
| `name` | text | Companion name |
| `personality` | jsonb | Personality traits and behavior config |
| `appearance` | jsonb | Visual appearance configuration |
| `created_at` | timestamptz | Creation timestamp |

**RLS**: Enabled. Access controlled based on companion ownership.

---

## Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ conversations : creates
    users ||--|| profiles : has
    users ||--o{ mood_checkins : records
    users ||--o{ temporary_avatars : owns
    users ||--o{ conversation_participants : joins
    
    conversations ||--o{ messages : contains
    conversations ||--o{ conversation_participants : includes
    conversations ||--o{ temporary_avatars : uses
    
    documents ||--o{ file_chunks : splits_into
    
    users {
        uuid id PK
        text email
        timestamptz created_at
    }
    
    profiles {
        uuid id PK, FK
        text display_name
        text avatar_url
        text bio
        timestamptz created_at
    }
    
    conversations {
        uuid id PK
        uuid created_by FK
        boolean is_group
        text title
        timestamptz created_at
    }
    
    messages {
        uuid id PK
        text client_id
        uuid conversation_id FK
        uuid sender_id FK
        text content
        text role
        jsonb metadata
        timestamptz created_at
    }
    
    mood_checkins {
        uuid id PK
        uuid user_id FK
        text mood
        integer intensity
        text notes
        timestamptz created_at
    }
    
    documents {
        uuid id PK
        text title
        text source
        timestamptz created_at
    }
    
    file_chunks {
        int8 row_id PK
        text file
        text chunk_id
        text content
        vector embedding
        jsonb metadata
    }
    
    temporary_avatars {
        uuid id PK
        uuid owner_id FK
        uuid conversation_id FK
        text session_id
        jsonb avatar_data
        timestamptz created_at
    }
    
    conversation_participants {
        uuid conversation_id FK
        uuid user_id FK
        timestamptz joined_at
        text role
    }
```

---

## Row Level Security (RLS)

Supabase's Row Level Security ensures data isolation at the database level:

### Policy Approach

1. **conversations**: Users can SELECT/INSERT/UPDATE/DELETE only conversations where `created_by = auth.uid()` OR they are a participant.

2. **messages**: Users can SELECT/INSERT only messages in conversations they have access to.

3. **profiles**: Users can SELECT all profiles (for display names in chats) but UPDATE only their own (`id = auth.uid()`).

4. **mood_checkins**: Users can SELECT/INSERT/UPDATE/DELETE only their own check-ins (`user_id = auth.uid()`).

5. **temporary_avatars**: 4 policies control access based on `owner_id` or `session_id` matching.

6. **conversation_participants**: Users can only see participants in conversations they belong to.

7. **companion_avatars**: Access controlled based on companion ownership.

### Tables Without RLS (⚠️ Security Notes)

The following tables have RLS **disabled** for operational reasons:

- **documents**: Allows RAG pipeline to retrieve context from all documents. **Caution**: Do not store user-specific or sensitive data here without additional application-level filtering.

- **file_chunks**: Enables efficient vector search across all embeddings. **Caution**: Chunk content is visible to all authenticated users.

- **files**: File metadata accessible to all. **Caution**: Ensure file storage buckets have their own security policies.

- **latest_temporary_avatar (view)**: Derived from temporary_avatars but marked unrestricted. Security should be enforced at the application layer.

**Recommendation**: Audit these tables regularly for sensitive data. Consider adding application-level access controls if needed.

---

## Realtime Subscriptions

Supabase Realtime enables WebSocket-based live updates for:

### Enabled Tables

1. **conversations**: Clients subscribe to new conversations created by or shared with the user.

2. **messages**: Clients subscribe to message inserts/updates in active conversations for instant chat delivery.

3. **temporary_avatars**: Live avatar updates during anonymous sessions.

### How It Works

- Frontend establishes WebSocket connection to Supabase Realtime API
- Subscribes to specific table changes with filters (e.g., `conversation_id = X`)
- Receives JSON payloads on INSERT, UPDATE, DELETE events
- RLS policies apply to realtime events (users only see changes they're authorized for)

### Configuration

Realtime is enabled per-table in the Supabase dashboard. Events are published via PostgreSQL's logical replication.

---

## Storage

Supabase Storage provides S3-compatible object storage:

### Buckets

- **RAG csv**: Stores CSV files for RAG document ingestion
- Additional buckets can be created for:
  - User-uploaded avatar images
  - Document attachments
  - Conversation exports

### Storage Policies

Storage buckets use separate RLS-like policies:

- **Upload**: Authenticated users can upload to their own user_id folder
- **Read**: Public read for avatars, private read for user documents
- **Delete**: Users can delete only their own files

### Integration with Tables

- `profiles.avatar_url` references Storage object paths
- `files.storage_path` references uploaded document paths
- Frontend uses Supabase client to generate signed URLs for private files

---

## Cross-References

For more context on how this data model integrates with the rest of Deco:

- **[[System Overview]]**: Architectural overview of the entire Deco system
- **[[RAG Pipeline]]**: How documents and file_chunks are used for retrieval-augmented generation
- **[[Safety Pipeline]]**: Content moderation and filtering applied to messages

---

## Future Enhancements

Potential improvements to the data model:

1. Add `vector` extension indexes on file_chunks for faster similarity search
2. Implement soft deletes (deleted_at column) for conversations and messages
3. Add audit logging table for compliance
4. Consider partitioning messages table by conversation or date for scalability
5. Add message reactions/threading tables for richer chat features