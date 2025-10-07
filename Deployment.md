# Deployment

Overview
- Frontend: Deploy with Vercel (Next.js App Router).
- Backend: Next.js API routes (under `app/api/*`) run as serverless functions.
- Data: Supabase (Auth, DB, Storage).

Environment Variables
Set the following in Vercel and locally (`.env.local`):
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `OPENAI_API_KEY`

Supabase
- Enable email auth (or providers as needed).
- Tables include `profiles` (stores `rpm_user_url`, `rpm_companion_url`) and conversation/message tables.
- Apply appropriate RLS policies for per-user privacy.

Vercel
1) Import the GitHub repo in Vercel.
2) Add environment variables for each environment.
3) Deploy; preview URLs will be created for PRs.

Post-Deploy Checks
- Can a user sign up/sign in? Are avatars persisted?
- Do chat API routes respond? (Check `app/api/chat/route.ts`).
- Do 3D avatars render on mobile + desktop? Verify animation smoothness.