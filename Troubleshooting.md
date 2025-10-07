# Troubleshooting

Avatars Don’t Load
- Symptom: blank panel or missing model.
- Checks:
  - Is the GLB URL valid? Try `lib/rpm.ts:1` helpers (e.g., `useValidatedRpmGlb`) or paste URL in a browser.
  - For local files, ensure they are under `public/` and paths start with `/`.
  - Confirm dynamic import is enabled (see `AvatarDisplay` → dynamic `RpmViewer`).

Animation Doesn’t Play / Jittery
- Ensure FBX clips exist and are accessible under `public/mixamo/*`.
- Verify retargeting: if skeletons don’t match, `retargetClip` can fail silently; check console warnings from `RpmModel`.
- Reduce `timeScale` or adjust `fadeSec` if crossfades feel abrupt.

Performance Issues (Low FPS)
- Limit triangle count on GLBs; remove unnecessary accessories.
- Avoid multiple expensive lights/shadows; current setup is minimal.
- Test on mobile; consider lowering `fov` or camera distance.

Supabase Profile Not Updating
- Confirm auth status in `ReadyPlayerMeSelector` and check for `.upsert()` errors.
- Inspect the `profiles` table for `rpm_user_url` / `rpm_companion_url` columns.

API Errors
- Check Vercel function logs for routes in `app/api/*`.
- Ensure `OPENAI_API_KEY` and Supabase env vars are set correctly.