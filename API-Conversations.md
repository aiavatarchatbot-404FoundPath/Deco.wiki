# Conversations & Ownership API

## Overview

In Deco, a **conversation** represents a chat session between one or more users. Each conversation can be a direct message thread, a group chat, or a multi-user discussion. Conversations track ownership (who created them), participants (who has access), and messages (the actual content exchanged). The Conversations API provides endpoints to create, manage, and query conversations while enforcing proper access control and ownership tracking.

Key concepts:
- **Ownership**: Each conversation has a creator and tracks which user owns messages
- **Threads**: Conversations contain ordered message threads
- **Multi-user support**: Group conversations can have multiple participants
- **Access control**: RLS policies ensure users only access authorized conversations

## API Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/api/conversations` | POST | Create a new conversation (requires service-role key, returns id) |
| `/api/conversations/ensure-ownership` | POST | Ensure all messages have valid created_by after user signs in |
| `/api/conversations/:id` | GET | Fetch conversation details (auth required) |
| `/api/conversations/:id/messages` | GET | List messages in a conversation |
| `/api/conversations/:id/participants` | GET | List users in a group conversation |
| `/api/conversations/:id/rename` | POST | Rename a conversation |

## Example Requests

### Create a New Conversation

**POST** `/api/conversations`

```json
{
  "user_id": "uuid-of-user",
  "title": "My Chat Session",
  "type": "private"
}
```

**Response:**
```json
{
  "id": "conv-uuid-123",
  "title": "My Chat Session",
  "created_by": "uuid-of-user",
  "created_at": "2025-10-10T10:00:00Z"
}
```

**Note**: This endpoint requires a service-role key for authentication. It creates a new conversation record and returns the conversation ID for subsequent operations.

### Fetch Conversation Details

**GET** `/api/conversations/:id`

**Headers:**
```
Authorization: Bearer <user-token>
```

**Response:**
```json
{
  "id": "conv-uuid-123",
  "title": "My Chat Session",
  "created_by": "uuid-of-user",
  "created_at": "2025-10-10T10:00:00Z",
  "updated_at": "2025-10-10T11:30:00Z",
  "participant_count": 2
}
```

**Note**: Requires user authentication. Returns conversation metadata including title, ownership, timestamps, and participant count.

### Rename a Conversation

**POST** `/api/conversations/:id/rename`

**Payload:**
```json
{
  "title": "Updated Chat Title"
}
```

**Response:**
```json
{
  "success": true,
  "conversation": {
    "id": "conv-uuid-123",
    "title": "Updated Chat Title"
  }
}
```

**Note**: Allows authorized users to update the conversation title. Access is controlled by RLS policies.

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Auth
    participant API
    participant DB
    
    User->>Auth: Authenticate
    Auth-->>User: Return token
    User->>API: POST /api/conversations
    API->>Auth: Verify service-role key
    Auth-->>API: Authorized
    API->>DB: Insert conversation record
    DB-->>API: Conversation created
    API-->>User: Return Conversation ID
```

## Ownership Logic

### Who Owns a Conversation?

- **Creator**: The user who initiated the conversation is recorded in the `created_by` field
- **Messages**: Each message within a conversation tracks its author via `created_by`
- **Participants**: In group conversations, all participants have access but only the creator has owner privileges

### Multi-user (Group) Conversations

- Group conversations can have multiple participants tracked in the `conversation_participants` table
- Each participant has read access to all messages in the conversation
- Ownership doesn't prevent other users from participating, but may control rename/delete permissions

### Access Permissions & Policies

- **RLS (Row-Level Security)** enforces access control at the database level
- Users can only query conversations where they are the creator or a participant
- Service-role key bypasses RLS for system operations (like initial conversation creation)
- Anonymous sessions can create conversations, but ownership must be claimed via `ensure-ownership` after sign-in

## Integration with Supabase

### Database Schema

The Conversations API integrates with two primary Supabase tables:

**conversations** table:
- `id` (uuid, primary key)
- `title` (text)
- `created_by` (uuid, foreign key to users)
- `created_at` (timestamp)
- `updated_at` (timestamp)
- `type` (enum: private, group, etc.)

**conversation_participants** table:
- `id` (uuid, primary key)
- `conversation_id` (uuid, foreign key to conversations)
- `user_id` (uuid, foreign key to users)
- `joined_at` (timestamp)
- `role` (enum: owner, participant, viewer)

### RLS Approach

```sql
-- Users can only see conversations they participate in
CREATE POLICY "Users can view own conversations"
  ON conversations FOR SELECT
  USING (
    auth.uid() = created_by OR
    EXISTS (
      SELECT 1 FROM conversation_participants
      WHERE conversation_id = conversations.id
      AND user_id = auth.uid()
    )
  );
```

RLS policies ensure:
- Users can only access conversations they created or were invited to
- Service-role operations bypass restrictions for system tasks
- Anonymous users have limited temporary access before authentication

## See Also

- **[Data Model](#)** - Detailed schema for conversations table
- **[System Overview](#)** - Architecture and design principles
- **[Chat API](#)** - Message-level API endpoints and real-time features

---

*Last updated: October 10, 2025*