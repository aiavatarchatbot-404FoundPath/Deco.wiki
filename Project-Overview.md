# Project Overview

This project is a Next.js-based, research prototype for supportive, trauma-informed avatar conversations. It lets users create a Ready Player Me (RPM) avatar, chat with a companion avatar (e.g., Adam/Eve) and optionally share anonymised transcripts with trusted professionals.

Goals
- Provide a safe, youth-friendly space for expression.
- Use avatars to reduce pressure and build trust.
- Ground AI responses in vetted resources via RAG.
- Prioritise privacy, consent, and gentle UX.

Key Features
- Avatar creation and preview in-app (RPM integration).
- Companion chat with RAG-backed assistant.
- Mood Check-In and supportive UX flows.
- Optional transcript saving/sharing.

Tech Stack
- Frontend: Next.js (App Router), Tailwind, ShadCN, Three.js.
- Backend: Serverless API routes (Vercel), Supabase (Auth/DB).
- AI/RAG: OpenAI API + simple RAG pipeline.
- Avatars: Ready Player Me (GLB) + Mixamo FBX animations.

For architecture details, see [[Architecture]]. To get started locally, see [[Local-Development]].