# Chat API

This page documents the Chat API endpoint, which handles real-time messaging between users and AI avatars. The Chat API integrates with the [Data Model (Supabase)](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Data-Model) for conversation persistence and the [Safety & Risk Pipeline](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Safety-and-Risk-Pipeline) for content moderation.

## Endpoint Overview

**Endpoint:** `POST /api/chat`

**Description:** Processes user messages, generates AI responses, and manages conversation state. Each request is validated through the safety pipeline before processing and responses are checked before delivery.

**Authentication:** Requires valid session token or API key in request headers.

## Request Format

The endpoint accepts JSON payloads with the following structure:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `conversationId` | string (UUID) | Yes | Unique identifier for the conversation thread |
| `userMessage` | string | Yes | The message content from the user |
| `avatarId` | string (UUID) | Optional | Specific avatar to chat with (defaults to conversation's avatar) |
| `metadata` | object | Optional | Additional context (e.g., user preferences, session info) |

### Headers

```
Content-Type: application/json
Authorization: Bearer <token>
```

## Example Request

```json
{
  "conversationId": "550e8400-e29b-41d4-a716-446655440000",
  "userMessage": "What's the weather like today?",
  "avatarId": "a1b2c3d4-e5f6-4789-a012-bcdef0123456",
  "metadata": {
    "userTimezone": "America/New_York",
    "language": "en"
  }
}
```

## Example Response

### Success Response (200 OK)

```json
{
  "success": true,
  "messageId": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "conversationId": "550e8400-e29b-41d4-a716-446655440000",
  "response": {
    "content": "I don't have access to real-time weather data, but I can help you find weather information for your location.",
    "timestamp": "2025-10-10T09:02:15Z",
    "avatarId": "a1b2c3d4-e5f6-4789-a012-bcdef0123456"
  },
  "safetyCheck": {
    "passed": true,
    "flagged": false
  }
}
```

### Error Response (400 Bad Request)

```json
{
  "success": false,
  "error": {
    "code": "INVALID_REQUEST",
    "message": "conversationId is required",
    "details": {
      "field": "conversationId",
      "reason": "missing_required_field"
    }
  }
}
```

## Sequence Diagram

The following diagram illustrates the complete flow of a chat API request:

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API as POST /api/chat
    participant Safety as Safety Pipeline
    participant DB as Supabase DB
    participant AI as AI Model
    participant Backend

    User->>Frontend: Sends message
    Frontend->>API: POST /api/chat<br/>{conversationId, userMessage}
    
    API->>Safety: Validate user input
    Safety-->>API: Input approved/rejected
    
    alt Input rejected
        API-->>Frontend: Error response (safety violation)
        Frontend-->>User: Display moderation message
    else Input approved
        API->>DB: Store user message
        DB-->>API: Message stored
        
        API->>Backend: Process message
        Backend->>AI: Generate response
        AI-->>Backend: AI-generated content
        
        Backend->>Safety: Validate AI response
        Safety-->>Backend: Response approved/rejected
        
        alt Response rejected
            Backend->>AI: Regenerate safe response
            AI-->>Backend: New response
        end
        
        Backend->>DB: Store AI response
        DB-->>Backend: Response stored
        
        Backend-->>API: Complete response
        API-->>Frontend: Success response<br/>{messageId, content}
        Frontend-->>User: Display AI message
    end
```

## Error Handling

The Chat API implements comprehensive error handling for various scenarios:

### Common Error Codes

| Error Code | HTTP Status | Description | Resolution |
|------------|-------------|-------------|------------|
| `INVALID_REQUEST` | 400 | Missing or invalid parameters | Check request format and required fields |
| `UNAUTHORIZED` | 401 | Invalid or missing authentication token | Provide valid Bearer token in Authorization header |
| `CONVERSATION_NOT_FOUND` | 404 | Conversation ID doesn't exist | Create conversation via [Conversations API](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/API-Conversations) |
| `SAFETY_VIOLATION` | 422 | Content flagged by safety pipeline | Modify message content to comply with guidelines |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests | Wait before retrying (see Retry-After header) |
| `INTERNAL_ERROR` | 500 | Server-side processing error | Retry request or contact support |

### Rate Limiting

- **Default Limit:** 60 requests per minute per user
- **Burst Limit:** 10 requests per second
- **Headers:** `X-RateLimit-Remaining`, `X-RateLimit-Reset`

## Integration with Other Components

### Data Model Connection

The Chat API directly interfaces with the [Data Model (Supabase)](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Data-Model) to:
- **Store messages:** Each user message and AI response is persisted in the `messages` table
- **Track conversations:** Updates conversation metadata including last message timestamp
- **Maintain relationships:** Links messages to avatars and user profiles
- **Enable history:** Allows retrieval of conversation context for coherent responses

### Safety Pipeline Integration

All chat interactions are processed through the [Safety & Risk Pipeline](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/Safety-and-Risk-Pipeline):
- **Input validation:** User messages are scanned for prohibited content, PII, and harmful language
- **Output filtering:** AI responses are checked before delivery to prevent unsafe outputs
- **Real-time moderation:** Automatic flagging and blocking of policy violations
- **Audit logging:** All safety events are logged for review and model improvement

## Related API Endpoints

- **[Conversations & Ownership](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/API-Conversations)** - Create and manage conversation threads
- **[Avatars (Temp/Promote)](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/API-Avatars)** - Avatar creation and configuration
- **[RAG Debug](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/API-RAG-Debug)** - Debug retrieval-augmented generation
- **[CSV Ingestion & Backfill](https://github.com/aiavatarchatbot-404FoundPath/Deco/wiki/API-Ingest-and-Backfill)** - Bulk data operations

## Best Practices

1. **Always include conversationId** - Maintains context across messages
2. **Handle safety violations gracefully** - Provide user-friendly error messages
3. **Implement retry logic** - Use exponential backoff for transient errors
4. **Cache conversation context** - Reduces database queries and improves latency
5. **Monitor rate limits** - Track remaining quota to avoid disruptions

## Testing

Example cURL request:

```bash
curl -X POST https://your-domain.com/api/chat \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "conversationId": "550e8400-e29b-41d4-a716-446655440000",
    "userMessage": "Hello, how are you?"
  }'
```