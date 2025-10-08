# Data Model (Supabase)

| Table | Description |
|--------|--------------|
| conversations | Tracks chat sessions |
| messages | Stores user & assistant messages |
| profiles | User metadata + avatar URLs |
| mood_checkins | Emotional state entries |
| documents | Context sources for RAG |
| file_chunks | Embedded text chunks |
| temporary_avatars | Anonymous user avatars |
| latest_temporary_avatar (view) | Fetches last avatar for session |

**Relationships**
- One-to-many: conversations → messages
- One-to-one: user → profile
- One-to-many: documents → file_chunks

