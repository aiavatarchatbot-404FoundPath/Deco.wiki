# Quickstart

## Prereqs
- Node 18+, pnpm/npm
- Supabase project with tables & RLS enabled
- OpenAI API Key
- Vercel account (optional for prod)

## 1) Clone
```bash
git clone https://github.com/aiavatarchatbot-404FoundPath/Deco.git
cd Deco

## 2) Install & run
pnpm i
cp .env.example .env.local   # fill keys
pnpm dev


## 3) Smoke test

Open http://localhost:3000
Load /avatarbuilder → create/select an avatar
Start chat → send a message → expect assistant reply