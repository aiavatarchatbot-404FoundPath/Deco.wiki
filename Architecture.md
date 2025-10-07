# Architecture

High-Level
- UI: Next.js (App Router) with Tailwind/ShadCN.
- 3D: Three.js via `@react-three/fiber` and `@react-three/drei`.
- Avatars: Ready Player Me GLB models, Mixamo FBX animations.
- Data/Auth: Supabase.
- AI/RAG: Serverless API routes calling OpenAI and RAG utilities.

Frontend Structure
- `app/` — routes and pages (e.g. `app/chat/*`, `app/profile/*`).
- `components/` — UI and feature components; chat UI under `components/chat/*`.
- `public/` — static assets, including `mixamo/*.fbx` talk/idle clips and `rpm-animations/*`.

Key Avatar Flow
1) User selects/creates avatars in `app/profile/ReadyPlayerMeSelector.tsx` (saves GLB URL(s) to Supabase Profile).
2) Chat UI renders `components/chat/AvatarDisplay.tsx`, which loads `RpmViewer` and `RpmModel`.
3) `RpmViewer` decides layout (single/duo) and which animation to play (talk vs idle) based on typing.
4) `RpmModel` loads the RPM GLB and FBX/GLB animations, retargets animation skeletons, and crossfades clips.

Important Files
- Rpm model/retarget: `components/chat/RpmModel.tsx:1`
- 3D scene wrapper: `components/chat/RpmViewer.tsx:1`
- Dual panel display: `components/chat/AvatarDisplay.tsx:1`
- RPM URL helpers: `lib/rpm.ts:1`
- Prebuilt companions: `lib/companions.ts:1`

Backend/API
- API routes live under `app/api/*` (e.g. `app/api/chat/route.ts`, `app/api/assistant-message/route.ts`).
- Supabase stores user profile avatar URLs (`profiles.rpm_user_url`, `profiles.rpm_companion_url`) and conversations/messages.

Rendering Notes
- The 3D canvas is client-only; `RpmViewer` is dynamically imported in `AvatarDisplay` to avoid SSR.
- OrbitControls are locked for a stable conversational framing.
- Environment HDRI uses Drei’s `<Environment preset="sunset" />` for quick lighting.