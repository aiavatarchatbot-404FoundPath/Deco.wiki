# System Overview

## Introduction

**Deco** is an AI avatar chatbot platform built for real-time, safe, and modular conversations. It combines Supabase for backend infrastructure with modern full-stack tools to deliver an interactive and ethical conversational experience. The platform enables users to create personalized AI avatars that engage in natural dialogue while maintaining safety and content moderation standards.

## High-Level Architecture

The following diagram illustrates the core data flow through Deco's system:

```mermaid
graph LR
    A[User] --> B[Frontend: Next.js + Avatar UI]
    B --> C[API Routes]
    C --> D[Chat API]
    C --> E[Avatar API]
    C --> F[Safety API]
    D --> G[Supabase]
    D --> H[OpenAI API]
    E --> G
    F --> G
    G --> I[Storage]
    G --> J[Auth]
    G --> K[Database]
```

**User** → **Frontend (Next.js + Avatar UI)** → **API routes (chat, avatar, safety)** → **Supabase (storage/auth/db) + OpenAI API**

## Key Components

### 1. Frontend (Next.js, Avatar Builder, 3D UI)

The frontend layer provides an immersive user experience through:

- **Next.js Framework**: Server-side rendering and optimized performance for fast page loads
- **Avatar Builder**: Interactive interface allowing users to customize their AI avatar's appearance, personality, and voice
- **3D UI Components**: Real-time avatar visualization and animation during conversations
- **Responsive Design**: Mobile-first approach ensuring accessibility across devices

The frontend communicates with backend API routes to fetch avatar configurations, send messages, and receive AI responses. It handles real-time updates through WebSocket connections and manages local state for smooth user interactions.

### 2. Backend/API (Next.js API, Safety/RAG/Logging)

The backend infrastructure is built on Next.js API routes, providing:

- **Chat API**: Manages conversation flow, message routing, and response generation
- **Avatar API**: Handles avatar creation, customization, and retrieval operations
- **Safety Pipeline**: Content moderation layer that filters harmful content before and after AI processing
- **RAG Pipeline**: Retrieval-Augmented Generation system that enhances responses with contextual knowledge
- **Logging & Monitoring**: Comprehensive tracking of interactions, errors, and system performance

API routes serve as the middleware layer, orchestrating communication between the frontend, database, and external AI services. Each route implements authentication checks and rate limiting to ensure secure and reliable operations.

### 3. Database + Auth (Supabase, RLS, Messages, Avatars, Conversations)

Supabase provides a robust data layer with:

- **PostgreSQL Database**: Stores all persistent data including user profiles, avatars, conversations, and messages
- **Row-Level Security (RLS)**: Ensures users can only access their own data through policy-based permissions
- **Real-time Subscriptions**: Enables live updates for active conversations without polling
- **Authentication System**: Handles user registration, login, session management, and OAuth integrations

Key tables include:
- **users**: User profiles and preferences
- **avatars**: Avatar configurations, personalities, and visual settings
- **conversations**: Chat session metadata and participant information
- **messages**: Individual message records with timestamps and content

### 4. AI/ML (OpenAI, RAG Pipeline)

The AI/ML layer powers intelligent conversations through:

- **OpenAI API Integration**: Leverages GPT models for natural language understanding and generation
- **RAG Pipeline**: Retrieval-Augmented Generation system that:
  - Indexes knowledge bases and conversation history
  - Retrieves relevant context for each user query
  - Augments prompts with retrieved information for more accurate responses
- **Prompt Engineering**: Carefully crafted system prompts that define avatar personalities and behavioral guidelines
- **Context Management**: Maintains conversation history and user preferences for coherent multi-turn dialogues

The RAG pipeline significantly improves response quality by grounding AI outputs in factual information and user-specific context.

### 5. Integrations (Ready Player Me Avatars, Vercel Deploy)

External integrations extend Deco's capabilities:

- **Ready Player Me**: Third-party avatar creation service providing:
  - Professional-quality 3D avatar models
  - Extensive customization options (facial features, clothing, accessories)
  - Cross-platform avatar compatibility
  - Easy integration via REST API
- **Vercel Deployment**: Hosting platform offering:
  - Automatic deployments from Git repositories
  - Edge network for global low-latency access
  - Serverless function execution for API routes
  - Built-in analytics and monitoring tools

These integrations reduce development complexity and leverage best-in-class services for avatar creation and infrastructure management.

## Architecture Strengths

Deco's architecture delivers several key advantages:

- **Modularity**: Each component (frontend, API, database, AI) is loosely coupled, enabling independent development, testing, and scaling. New features can be added without disrupting existing functionality.
- **Real-time Chat**: Supabase real-time subscriptions and optimized API routes provide instant message delivery and responsive user experiences.
- **Ethical/Safety Mid-Layer**: The dedicated safety pipeline acts as a gatekeeper, filtering content before AI processing and validating responses before delivery. This ensures conversations remain appropriate and aligned with community guidelines.
- **Easy Deployment**: Vercel integration enables continuous deployment with zero configuration. Code changes automatically trigger builds and deployments, with instant rollbacks if issues arise.
- **Scalability**: Serverless architecture and managed services (Supabase, Vercel) automatically scale to handle varying loads without manual infrastructure management.

## Related Documentation

For more detailed information about specific subsystems, see:

- [Data Model](Data-Model) - Database schema, relationships, and RLS policies
- [RAG Pipeline](RAG-Pipeline) - Retrieval-Augmented Generation implementation details
- [Safety Pipeline](Safety-Pipeline) - Content moderation rules and filtering logic
- [Avatar Builder](Avatar-Builder) - Frontend avatar customization interface and API integration