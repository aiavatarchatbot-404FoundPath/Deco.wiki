# Avatar API

## High-Level Overview

Avatars represent a user's digital identity in the Deco system. They can be created in two modes:

- **Temporary Avatars**: Created for anonymous sessions without authentication. These allow instant personalization and are tied to session/conversation IDs.
- **Persistent Avatars**: Linked to authenticated user accounts. These provide permanent storage and cross-session continuity.

When a user with a temporary avatar creates an account, the avatar and associated data are **promoted** to a persistent profile, ensuring a seamless transition from anonymous to authenticated experience.

---

## Temporary Avatars

### Purpose
Temporary avatars enable anonymous users to create and use personalized avatars immediately without signing up. They are:
- Stored with `sessionId` and `conversationId` identifiers
- Not tied to user authentication
- Used in chat conversations and personalized interactions
- Active until user logs in, signs up, or the session expires

### API Endpoints

#### `POST /api/temp-avatars`
Create a new temporary avatar for an anonymous session.

**Request Body:**
```json
{
  "sessionId": "sess_abc123xyz",
  "conversationId": "conv_def456uvw",
  "readyPlayerMeUrl": "https://models.readyplayer.me/64f8e123abc456.glb",
  "thumbnailUrl": "https://models.readyplayer.me/64f8e123abc456.png",
  "config": {
    "bodyType": "masculine",
    "skinTone": "light",
    "hairStyle": "short",
    "hairColor": "#3B2414",
    "outfit": "casual"
  }
}
```

**Response:**
```json
{
  "id": "temp_789ghi",
  "sessionId": "sess_abc123xyz",
  "conversationId": "conv_def456uvw",
  "readyPlayerMeUrl": "https://models.readyplayer.me/64f8e123abc456.glb",
  "thumbnailUrl": "https://models.readyplayer.me/64f8e123abc456.png",
  "createdAt": "2025-10-10T10:30:00Z"
}
```

#### `GET /api/temp-avatars?conversationId=...&sessionId=...`
Retrieve the latest temporary avatar for a given session.

**Query Parameters:**
- `sessionId` (required): The session identifier
- `conversationId` (optional): Filter by specific conversation

**Response:**
```json
{
  "id": "temp_789ghi",
  "sessionId": "sess_abc123xyz",
  "conversationId": "conv_def456uvw",
  "readyPlayerMeUrl": "https://models.readyplayer.me/64f8e123abc456.glb",
  "thumbnailUrl": "https://models.readyplayer.me/64f8e123abc456.png",
  "config": { /* avatar configuration */ },
  "createdAt": "2025-10-10T10:30:00Z",
  "lastUsed": "2025-10-10T11:45:00Z"
}
```

---

## Promotion Flow (Account Creation)

### Overview
When an anonymous user with a temporary avatar creates an account, the `POST /api/temp-avatars/promote` endpoint migrates all avatar data and conversation history to the authenticated profile.

### `POST /api/temp-avatars/promote`

**What Gets Migrated:**
1. **Avatar Configuration**: All Ready Player Me customizations, URLs, and thumbnails
2. **Conversation Ownership**: All conversations linked to the session are transferred to the user account
3. **Avatar Metadata**: Creation date, preferences, and usage history
4. **Media Assets**: Thumbnail images and 3D model references

**Request Body:**
```json
{
  "sessionId": "sess_abc123xyz",
  "userId": "user_newauth123",
  "conversationId": "conv_def456uvw"
}
```

**Response:**
```json
{
  "success": true,
  "persistentAvatarId": "avatar_persistent_999",
  "userId": "user_newauth123",
  "migratedData": {
    "conversationsTransferred": 3,
    "avatarConfigPreserved": true,
    "tempRecordsCleaned": true
  },
  "avatar": {
    "id": "avatar_persistent_999",
    "userId": "user_newauth123",
    "readyPlayerMeUrl": "https://models.readyplayer.me/64f8e123abc456.glb",
    "thumbnailUrl": "https://models.readyplayer.me/64f8e123abc456.png",
    "createdAt": "2025-10-10T10:30:00Z",
    "promotedAt": "2025-10-10T12:00:00Z"
  }
}
```

**Post-Promotion Behavior:**
- Temporary avatar records are cleaned up from `temporary_avatars` table
- New persistent record created in `avatars` table with `userId` foreign key
- All future access uses user authentication, not session ID
- Conversation ownership transferred to user account
- Session-based access to this avatar is disabled

---

## User Journey Sequence

```mermaid
sequenceDiagram
    participant User as Anonymous User
    participant Client as Client App
    participant API as Deco API
    participant TempDB as temporary_avatars
    participant PersistDB as avatars
    participant ConvDB as conversations

    User->>Client: Creates avatar in Avatar Builder
    Client->>API: POST /api/temp-avatars
    API->>TempDB: Store avatar with sessionId
    TempDB-->>API: temp_avatar_id
    API-->>Client: Temporary avatar created
    
    User->>Client: Uses avatar in conversations
    Client->>API: GET /api/temp-avatars?sessionId=...
    API->>TempDB: Fetch by sessionId
    TempDB-->>Client: Return avatar data
    
    User->>Client: Decides to create account
    Client->>API: POST /api/temp-avatars/promote
    API->>TempDB: Retrieve temp avatar data
    API->>PersistDB: Create persistent avatar record
    API->>ConvDB: Update conversation ownership
    API->>TempDB: Delete temporary records
    API-->>Client: Promotion complete
    Client-->>User: Avatar now linked to account
    
    User->>Client: Returns later (authenticated)
    Client->>API: GET /api/avatars (authenticated)
    API->>PersistDB: Fetch by userId
    PersistDB-->>Client: Return persistent avatar
```

---

## Data Model Integration

### Tables

#### `temporary_avatars`
```sql
CREATE TABLE temporary_avatars (
  id VARCHAR(255) PRIMARY KEY,
  session_id VARCHAR(255) NOT NULL,
  conversation_id VARCHAR(255),
  ready_player_me_url TEXT NOT NULL,
  thumbnail_url TEXT,
  config JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  last_used TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP,
  INDEX idx_session_id (session_id),
  INDEX idx_conversation_id (conversation_id)
);
```

#### `avatars` (persistent)
```sql
CREATE TABLE avatars (
  id VARCHAR(255) PRIMARY KEY,
  user_id VARCHAR(255) NOT NULL UNIQUE,
  ready_player_me_url TEXT NOT NULL,
  thumbnail_url TEXT,
  config JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  promoted_at TIMESTAMP,
  updated_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### Migration Details

**Data Preserved During Promotion:**
- Ready Player Me avatar URL (`.glb` 3D model)
- Thumbnail image URL (`.png` preview)
- Full avatar configuration JSON (body type, colors, accessories, etc.)
- Original creation timestamp
- Conversation history and ownership

**Data Cleaned Up:**
- Temporary avatar records from `temporary_avatars` table
- Orphaned session associations
- Expired or unused temporary data

**Constraints:**
- Temporary avatars auto-delete after 30 days of inactivity
- One active temporary avatar per `sessionId`
- One persistent avatar per `userId` (can be updated)
- Ready Player Me URLs must be valid and accessible
- Thumbnail URLs are optional but recommended

---

## Storage and Privacy

### Ready Player Me Integration
- **3D Model URL**: Points to Ready Player Me CDN (`.glb` format)
- **Thumbnail URL**: PNG preview image, also hosted by Ready Player Me
- **URL Persistence**: URLs remain valid after promotion
- **No Re-upload Required**: Same URLs used for temp and persistent avatars

### Privacy Considerations
- **No Persistent Storage Until Account Creation**: Temporary avatars are session-scoped and auto-expire
- **User-Controlled Promotion**: Users explicitly choose to create an account and promote their avatar
- **Data Minimization**: Only avatar configuration and necessary metadata are stored
- **Right to Deletion**: Users can delete their persistent avatar at any time via authenticated DELETE endpoint
- **Compliance**: Conforms to GDPR, CCPA, and privacy-by-design principles
- **Session Expiry**: Temporary data automatically removed after inactivity period

---

## Cross-References

- **[Data Model](Data-Model)**: Full database schema including avatar tables
- **[Avatar Builder UI](Avatar-Builder-UI)**: Frontend component for avatar creation
- **[System Overview](System-Overview)**: Architecture and service interactions
- **[Conversations API](API-Conversations)**: How avatars link to chat conversations
- **[Authentication Flow](Authentication-Flow)**: User account creation and session management
- **[Ready Player Me Integration](Ready-Player-Me)**: Details on 3D avatar generation

---

## Error Handling

**Common Error Responses:**

- `400 Bad Request`: Missing required fields (sessionId, readyPlayerMeUrl)
- `404 Not Found`: No temporary avatar found for given sessionId/conversationId
- `409 Conflict`: Avatar already promoted or userId already has a persistent avatar
- `422 Unprocessable Entity`: Invalid Ready Player Me URL or malformed config
- `500 Internal Server Error`: Database or external service failure

**Example Error:**
```json
{
  "error": "TEMP_AVATAR_NOT_FOUND",
  "message": "No temporary avatar found for sessionId: sess_abc123xyz",
  "statusCode": 404
}
```