# AGENTS.md — class-games

This repo builds a classroom multiplayer learning-games site. The first game is a 3D car race.

## Product brief

- The **teacher** opens a room on a big screen: the 3D race circuit runs there with every student's car on it.
- **Students** join from their phones with a 6-digit room code and a name, then only answer questions on the phone (no 3D on phones).
- The **server clock** is the only authority: all players get the same question at the same instant.
- A right answer gives that player's car a **nitro boost** (speed + flame + speed lines); a wrong answer or a timeout makes the car stumble/spin.
- Scoring: 100 + up to 45 speed bonus + 25 per streak (streak cap 4). Wrong/timeout: 0.
- Questions are English multiple-choice (4 options, shuffled per player) from the physics Year 1 (STEM) concepts. Formats: choose the meaning, choose the term, fill the blank, word order.
- Race ends when a player finishes the laps (1-5, default 3) or the question list (10-18, default 12) ends. Results: standings by progress then points, accuracy per student, hardest concepts.
- Teacher controls: create room (seconds per question 10-30 default 15, laps 1-5 default 3), start, next, end.
- Full original brief: see issue #1.

## Stack (free tiers only)

- Next.js (App Router) + TypeScript, deployed on **Vercel Hobby**.
- **Supabase** (free plan, project `class-games`, region eu-central-1) for Postgres.
- three.js (`three@0.128.0`) for the 3D scene. No paid services, no paid models.
- No student accounts needed; name + code only.

## Data (Supabase tables)

- `rooms(code pk, state, mode, laps, seconds, started_at, duration_ms, index, queue jsonb, created_at)`; state: lobby | question | reveal | done
- `players(id, room_code, name, color, score, streak, correct, wrong, nitro, distance, updated_at)`
- `answers(id, room_code, round, player, choice, correct, ms, points, created_at)`
- `concepts(id, node_id, term, meaning, example, context, status, position)` — physics Year 1 (STEM) cards, English. Seed SQL goes in `supabase/seed.sql` (183 concepts; a starter set is fine until the full seed lands).
- Env vars: `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` (never commit keys; `.env.example` only has placeholders).

## Look of the 3D scene (match the owner's game `3D Race car - v4.html`)

Closed smooth circuit (CatmullRom loop), wide dark asphalt, white edge lines, dashed centre line, black/white checkered start line, red-white rumble curbs, overhead START/FINISH gantry with banner, covered grandstand with coloured spectators, waving flags, low-poly hills, small trees, podium. Low-poly cars: body colour per player, cabin, roof badge, rear spoiler, headlights, taillights, 4 rotating wheels, number plate. Chase camera, dark blue sky + fog. Nitro flame and speed lines on boost.

## Design rules (the owner's saved design skills, condensed)

- Dark navy ground `#0C1120`, surface `#141B2E`, text `#F5F7FF`, muted `#9AA6C4`, accent lime `#C8F23C`, accent alt coral `#FF6B3D`, data sky `#38BDF8`, danger `#FF5470`. No violet/lavender.
- Fonts: Lalezar (display) + Tajawal (body) from Google Fonts; tabular numerals for scores.
- One primary button style (lime on navy), one secondary (outlined), one card style. radius 16px cards / pill tags.
- Motion: transform/opacity only, 150-250ms, `cubic-bezier(.23,1,.32,1)`; buttons `:active { transform: scale(.97) }`; no fade-in on scroll, no parallax, no carousels; respect `prefers-reduced-motion`; hover inside `@media (hover:hover) and (pointer:fine)`; touch targets 44px.
- No eyebrow/kicker labels, no gradient text, no emoji as icons (inline SVG only), no nested cards, no captions under images.
- Contrast >= 4.5:1 for body text; visible focus rings; skip link; single column at 390px; no horizontal overflow at 320px; RTL-correct with English questions kept English.
- Interface is bilingual (Arabic/English toggle); questions, terms and meanings are always English.

## 3D / performance rules

- 60fps target; reuse geometries/materials; no per-frame allocations; pixelRatio <= 2; dispose on unmount.
- WebGL fallback (2D canvas message) if three fails to load.
- Poll state every 700-1000ms; no websockets needed.

## Code rules

- TypeScript strict, small modules, no `any` unless necessary, no dead code, no secrets in code.
- Every API route validates its input and returns JSON `{ ok: true, ... }` or `{ ok: false, error }` with a proper status code.
- `npm run build` and `npm run lint` must pass before finishing a task.
- Keep a short README with setup steps (npm install, env vars, supabase schema/seed, run dev) and `.env.example`.
- Work in small commits; write a summary of what changed and how to test it.
