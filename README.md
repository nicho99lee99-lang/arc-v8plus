# ARC V8 — INFINITY ONLINE

ARC V8 is a new Android-first web/PWA project built from the ARC V7 foundation. It preserves V3–V7 modules and reads existing local browser data from V7, V6, V5, V4 and V3 storage keys before writing to `arc-v8-data`.

## What's new in V8
- Reworked workout explorer inspired by the supplied references: muscle-group grid, exercise search, equipment filter, exercise cards, detail panel and add-to-log handoff.
- Refined Liquid Glass surfaces, layered blur, motion and reduced-motion support.
- New ARC app icon and V8 PWA identity.
- Email/password sign-up and sign-in, Google OAuth entry point, sign-out and offline continuation.
- Supabase cloud data sync, private per-user records and authenticated XP leaderboard.
- Online features are wired but require your own Supabase project configuration; this package does not contain credentials or a hosted backend.

## Run locally
Serve this folder over HTTP/HTTPS (for example, VS Code Live Server). `index.html` opened as a file may limit PWA and auth behavior.

## Enable real online accounts and cloud sync
1. Create a Supabase project at https://supabase.com.
2. In Supabase → SQL Editor, run `supabase/schema.sql`.
3. In Project Settings → API, copy the Project URL and anon/public key.
4. Paste those two public values into `config.js` (`url` and `anonKey`). Never use the `service_role` key in the browser.
5. In Supabase → Authentication → URL Configuration, add your deployed HTTPS site URL to Site URL and Redirect URLs.
6. For Google sign-in, configure Google as an OAuth provider in Supabase Authentication and add the provider credentials there.
7. Deploy the **contents** of this folder to the root of your GitHub repository, enable GitHub Pages on `main` / root, then open the HTTPS URL.
8. Sign up. Confirm your email if Supabase email confirmation is enabled.

Until steps 1–4 are complete, ARC shows the account screen with an offline option. Offline mode stores records in this browser only; it is not cloud sync.

## Data and privacy
- `arc_user_data` stores each account's private ARC state as JSONB. Row Level Security restricts reads/writes to that account owner.
- The leaderboard exposes only display name and XP to authenticated users. Journals, habits, workouts, finance entries and other personal records are not public.
- Existing local data is read from `arc-v7-data`, `arc-v6-liquid`, `arc-v6-pro`, `arc-v6-data`, `arc-v5-data`, `arc-v4-data`, or `arc-v3-data`; V8 writes to `arc-v8-data`. Older keys are not intentionally deleted.
- Keep a backup before changing site origins or clearing browser storage. A different browser/device will not contain old local-only data until it is uploaded to your signed-in cloud account.
- Do not use a service-role key or AI provider secret in frontend files.

## Feature boundaries
- The exercise art is an original stylized schematic, not a medical illustration, recorded demonstration or personalized form analysis.
- The progress area is a private skills/progress journal; it does not rate appearance or infer health.
- The browser app cannot block other Android apps or automatically read Android system screen-time.
- The Coach remains an offline coaching helper until a secure AI provider is separately configured server-side.
- A live online leaderboard requires the Supabase SQL setup and authenticated accounts.

## QA checklist
- [ ] `node --check app.js`
- [ ] Validate `manifest.webmanifest` as JSON.
- [ ] Test V7 local data migration and confirm `arc-v7-data` remains untouched.
- [ ] Test sign-up, email confirmation, sign-in, sign-out and password reset through Supabase.
- [ ] Test Google OAuth after configuring its provider.
- [ ] Confirm one account cannot read another account's `arc_user_data`.
- [ ] Confirm leaderboard returns display name and XP only.
- [ ] Test workout filters, search, detail and add-to-log handoff.
- [ ] Test 360px, 390px, tablet and desktop widths.
- [ ] Verify installability and service-worker update over HTTPS.
