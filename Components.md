# Components

Overview
- `components/chat/AvatarDisplay.tsx:1` — Split view showing user and companion avatars; loads `RpmViewer` dynamically.
- `components/chat/RpmViewer.tsx:1` — Sets up Three.js canvas, lights, controls; places `RpmModel` for one or two avatars and chooses talk/idle animation.
- `components/chat/RpmModel.tsx:1` — Loads RPM GLB and FBX/GLB animations, retargets to avatar skeleton, crossfades, and plays.
- `app/profile/ReadyPlayerMeSelector.tsx:1` — UI to create/select avatars; listens for RPM postMessage on export; persists URLs to Supabase.
- `components/ChatInterfaceScreen.tsx:1` — Main chat layout; manages mood intro, message list, and typing states that drive avatar talk animation.

RpmModel Props
- `avatarUrl: string` — GLB path for the RPM model.
- `animUrls: string | string[]` — One or more FBX/GLB clips (e.g., talk/idle).
- `clip?: string` — Optional specific clip name (post-retarget); defaults to first.
- `playing?: boolean` — Play/pause state (default true).
- `timeScale?: number` — Playback speed (default 1).
- `fadeSec?: number` — Crossfade duration (default 0.25s).
- `loop?: THREE.AnimationActionLoopStyles` — Loop style (default repeat).
- `repetitions?: number` — Loop repetitions (default Infinity).

Animation Assets
- Idle: `public/mixamo/breathing_idle.fbx`
- User talking: `public/mixamo/Talking_user.fbx`
- AI talking: `public/mixamo/Talking_ai.fbx`

Viewer Behavior
- Duo mode when both user and companion URLs exist; otherwise single.
- Subtle yaw/position presets so avatars face each other.
- Locks orbit controls to fixed framing (no pan/zoom/rotate via UI).

Ready Player Me Selector
- Opens RPM creator in a dialog and captures the exported avatar via `window.postMessage`.
- Persists URLs to Supabase `profiles` with `rpm_user_url`/`rpm_companion_url`.
- Provides thumbnails by swapping `.glb` → `.png` where available.

Helpers
- `lib/rpm.ts:1` — `normalizeRpm`, `firstReachable`, `useValidatedRpmGlb`, and `toThumbnail` help fix common RPM URL/CORS issues.
