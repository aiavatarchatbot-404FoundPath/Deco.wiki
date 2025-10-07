# Ready Player Me

Overview
Ready Player Me (RPM) provides cross-platform, skinned GLB avatars. This app loads RPM GLBs for the user and companion, and animates them with Mixamo FBX clips retargeted to the RPM skeleton.

Key Files
- Loader/retarget: `components/chat/RpmModel.tsx:1`
- Viewer/scene: `components/chat/RpmViewer.tsx:1`
- Selector UI: `app/profile/ReadyPlayerMeSelector.tsx:1`
- Helpers: `lib/rpm.ts:1`

Creating an Avatar
1) Open Profile → 3D Avatars.
2) Click Create/Customize to launch the RPM creator.
3) Press “Export Avatar” in the RPM window; the app captures the `url` via `postMessage` and saves it to Supabase.

Displaying Avatars
- `AvatarDisplay` dynamically imports `RpmViewer` to avoid SSR and draws either single or split panels.
- `RpmViewer` places `RpmModel` with talk or idle clip depending on app state (`assistantTalking`, `talkOverride`).

Animations
- Idle: `public/mixamo/breathing_idle.fbx`
- Talking: separate user/AI clips.
- `RpmModel` will:
  - load avatar GLB via `useGLTF`.
  - load FBX or GLB animation files (`useFBX` or `useGLTF`).
  - find first skinned meshes and retarget clips via `SkeletonUtils.retargetClip`.
  - crossfade actions and loop according to props.

Common Tips
- Ensure GLB/FBX files are reachable under `public/` or full URLs.
- If an RPM URL fails in one host, `lib/rpm.ts` offers fallbacks (`models.readyplayer.me` vs `api.readyplayer.me`).
- Keep avatars around 50–100k triangles for smooth mobile performance.