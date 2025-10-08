# Troubleshooting

### Avatars Don’t Load
- **Symptom:** blank panel or missing model.
- **Checks:**
  - Is the GLB URL valid? Try `lib/rpm.ts:1` helpers (e.g., `useValidatedRpmGlb`) or paste the URL in a browser.
  - For local files, ensure they are under `public/` and paths start with `/`.
  - Confirm dynamic import is enabled (see `AvatarDisplay` → dynamic `RpmViewer`).

---

### Animation Doesn’t Play / Jittery
- Ensure FBX clips exist and are accessible under `public/mixamo/*`.
- Verify retargeting: if skeletons don’t match, `retargetClip` can fail silently; check console warnings from `RpmModel`.
- Reduce `timeScale` or adjust `fadeSec` if crossfades feel abrupt.

---

### Performance Issues (Low FPS)
- Limit triangle count on GLBs; remove unnecessary accessories.
- Avoid multiple expensive lights/shadows; keep setup minimal.
- Test on mobile; lower `fov` or camera distance if needed.

---

### Supabase Profile Not Updating
- Confirm auth status in `ReadyPlayerMeSelector` and check for `.upsert()` errors.
- Inspect the `profiles` table for `rpm_user_url` / `rpm_companion_url` columns.

---

### API Errors
- Check Vercel function logs for routes in `app/api/*`.
- Ensure `OPENAI_API_KEY` and Supabase environment variables are configured correctly.

---

### General Chat or RAG Issues
- **No assistant replies:** verify API key and correct model (`gpt-4o` or `gpt-4o-mini`).
- **RAG returns nothing:** check `match_file_chunks` RPC and confirm embeddings exist.
- **Supabase auth errors:** verify anon vs service-role key usage.
- **Avatar missing:** ensure correct sessionId handling with `/api/temp-avatars`.
