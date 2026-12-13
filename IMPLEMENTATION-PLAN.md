# ARC V8 — Implementation Plan

## Product direction
V8 is the online evolution of ARC's V3–V7 personal operating system. Preserve all established modules and browser data while adding account-based cloud sync, a genuinely online XP leaderboard and a more visual exercise discovery experience.

## Preserved modules
Overview, focus timer, habits, goals and milestones, workout logging/history, breathing, sleep/recovery, journal, study, nutrition/hydration, ARC Coach offline helper, progress/skills scan, leaderboard, digital discipline, calendar, finance and analytics.

## V8 work
1. **Workout explorer:** anatomical-style muscle group tiles, search, equipment filtering, exercise cards and detail-to-log handoff. The exercise artwork is schematic and original.
2. **Liquid Glass refinement:** layered translucent surfaces, blur/saturation, subtle highlights, spring-like transitions and reduced-motion accessibility.
3. **Identity:** new ARC symbol and V8 manifest/service-worker cache.
4. **Authentication:** Supabase email/password sign-up and sign-in, display name metadata, Google OAuth entry point, persistent session and sign-out.
5. **Cloud sync:** private `arc_user_data` table, owner-only RLS, debounced state synchronization and V3–V7 local migration.
6. **Leaderboard:** authenticated read of public display names and XP only; no private activity is exposed.

## Backend setup required
Supabase project, SQL schema execution, URL and anon key in `config.js`, auth redirect URL configuration, and optional Google OAuth provider configuration. Online service is not live until these external setup steps are completed.

## Security and product boundaries
- Never put service-role or AI provider secrets in client code.
- Private ARC state is restricted to its owner by RLS.
- Leaderboard fields are limited to display name and XP.
- Offline mode remains available but does not sync across devices.
- Screen-time logging is manual in a browser PWA; no OS-level app blocking.
- Coach remains an offline helper until a secure server-side AI provider is configured.

## Release gates
- Validate JavaScript syntax and manifest JSON.
- Test local V7 data migration without deleting old keys.
- Test account lifecycle and RLS.
- Test cloud sync on two browsers/devices.
- Test leaderboard privacy and ordering.
- Test workout search/filter/detail/log handoff.
- Test mobile layouts, reduced motion, PWA install and service-worker refresh.
