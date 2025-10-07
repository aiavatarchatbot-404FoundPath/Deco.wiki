# FAQ

Can I use my own animations?
- Yes. Place FBX/GLB clips under `public/` and pass their paths to `RpmModel.animUrls`. Ensure the clip skeleton is compatible; retargeting maps bones from the source to the RPM avatar.

Do I need two avatars?
- No. The UI supports single avatar preview or both user/companion. `RpmViewer` decides layout based on which URLs are set.

Why is my GLB URL failing?
- Some RPM hosts differ by region or CORS. See `lib/rpm.ts` for fallbacks (`models.*` vs `api.*`) and a `useValidatedRpmGlb` hook to pick a reachable candidate.

Is this production-ready?
- No. This is a research prototype focused on supportive UX, not hardened production security.
