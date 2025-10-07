# Getting Started (Local Development)

Prerequisites
- Node.js 18+ and npm.
- Supabase project (for Auth + DB) and OpenAI API key.

Setup
1) Clone and install
```
git clone https://github.com/<owner>/<repo>.git
cd <repo>
npm install
```

2) Environment variables (create `.env.local`)
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
OPENAI_API_KEY=your_openai_api_key
```

3) Run the app
```
npm run dev
```
The app runs at http://localhost:3000

Useful Paths
- App routes: `app/`
- UI components: `components/`
- Chat/Avatar components: `components/chat/`
- API routes: `app/api/*`
- RPM helpers: `lib/rpm.ts`

Next Steps
- Create/select avatars in Profile → 3D Avatars.
- Try Chat → Avatar mode to see the 3D preview.
- See [[Architecture]] and [[Components]] for code-level details.