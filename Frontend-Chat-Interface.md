## High-Level Summary
The real-time chat UI connects users, avatars and AI with integrated safety pipeline. It provides a seamless, secure and responsive interface for conversations that prioritize user well-being.

## Features

* **Real-time chat** – Powered by Supabase channels for instant message delivery
* **Optimistic UI** – Provides immediate feedback to users as they send messages
* **Rolling conversation summaries** – Context management for long chat sessions to maintain performance and relevance
* **Mood check-ins** – Entry and exit assessments to monitor user emotional state
* **Safety-triggered interruptions** – Auto-escalate on risk detection for immediate intervention
* **Link avatar selection** – Choose temporary or persistent avatar companions
* **File and image attachments** – Support for multimedia content (if implemented)
* **Typing indicators** – Real-time visibility of when others are composing messages
* **Message status marks** – Visual confirmation of message delivery and read status
* **Mobile and accessible UX** – Responsive design with comprehensive accessibility features

## Typical User Journey

1. **Join chat** → User enters the chat interface
2. **Select avatar** → Choose an avatar companion (temporary or persistent)
3. **Send/receive messages** → Engage in real-time conversation with AI and avatar
4. **Safety or mood event triggers** → System responds to detected risks or mood changes
5. **End session** → Session summary and optional data export

## Architecture Flow

```mermaid
graph LR
    User[User] --> ChatUI[Chat Interface]
    ChatUI --> MessageEntry[Message Entry]
    MessageEntry --> RealtimeAPI[Real-Time API]
    RealtimeAPI --> Database[Database]
    RealtimeAPI --> AI[AI Service]
    RealtimeAPI --> Safety[Safety Pipeline]
    Database --> RenderMessage[Render Message]
    AI --> RenderMessage
    Safety --> RenderMessage
    RenderMessage --> ContextMgmt[Context Management]
    ContextMgmt --> ChatUI
```

## Integration Points

* **Chat API** – Real-time message handling and delivery
* **Safety Pipeline** – Continuous monitoring and risk assessment
* **RAG Pipeline** – Context-aware AI responses with retrieval augmentation
* **mood_checkins** – Emotional state tracking and assessment
* **avatars** – Avatar selection and personality integration