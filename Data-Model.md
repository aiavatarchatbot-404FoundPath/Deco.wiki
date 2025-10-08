
## Supabase Setup
1. Create tables:
   - `conversations`, `messages`, `profiles`, `mood_checkins`
   - `documents`, `chunks` / `file_chunks`, `temporary_avatars`
2. Create `latest_temporary_avatar` view.
3. Enable RLS and row-level policies for all user data.

## Useful Commands
```bash
pnpm lint
pnpm dev
pnpm build
