# ReL AI Movie Studio — v0.2

Private repository for the ReL TV film-production workspace.

## Included
- Responsive web dashboard (mobile + desktop)
- Project setup: title, genre, duration, aspect ratio, premise, visual style
- Synopsis and screenplay editor
- Scene list with duration and descriptions
- Character master sheets and WARDROBE LOCK
- Per-scene image/video prompt storage
- Voice-over text and audio/visual asset inventory
- Scene timeline overview
- JSON project backup and restore

## Current limitations
This is a frontend prototype. Metadata is stored in browser localStorage. Selected media files are only inventoried by name/type/size; their bytes are not uploaded or retained by this prototype. There is no cloud sync, AI generation, TTS, video rendering, or MP4 export yet. Do not treat this version as cloud-backed storage.

## Next development milestones
1. Connect Supabase Auth + database + Storage (requires user-owned project URL/anon key; never commit service-role keys).
2. Add project sync across laptop and Android.
3. Add free/local script-assistance templates and optional AI provider connectors.
4. Add browser speech synthesis / imported voice audio.
5. Build timeline media playback and MP4 rendering; evaluate FFmpeg/WebCodecs and device limits.
6. Package as installable PWA, then Android wrapper after web stability.

## Cost
The local editor and JSON backup are free. Cloud storage, AI image/video generation, hosted TTS, and remote rendering have quotas or may incur costs. A truly unlimited hosted AI/video service cannot be promised at Rp0.
