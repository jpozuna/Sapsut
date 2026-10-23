# Sapsut

Husky Hunt App Companion

Problem Statement Northeastern Husky Hunt is the Resident Student Association’s (RSA) premier annual event — a fast-paced, 24-hour scavenger hunt that takes teams of undergraduate students across Northeastern’s campus and throughout the city of Boston.

During the Hunt, teams race to solve puzzles, uncover hidden locations, collect unique items, and complete a variety of creative and physical challenges.

Today, the event relies on manual grading: organizers individually review every photo submission and text answer, score them by hand, and update standings themselves. These leads to weeks of delay between the event and the reveal of scores and the awarding of prizes as there are 50 teams with up to 12 people in each team.

This is a significant bottleneck as the delayed feedback for participants extinguishes the weight of the award ceremony.This hits hardest at the worst possible time of the semester. Organizers are student volunteers juggling finals, projects, co-ops, and job searches at the end of the semester. Manual review at this scale leads to scoring inconsistencies due to the natural variance of human judgement.

The Solution Sapsut solves this by bringing AI into the equation. Teams submit photos and text answers through a mobile app; GPT-4o handles visual perception — confirming what's actually in an image and returning a structured description. Claude then takes that description alongside the task requirements and reasons through scoring: assigning a score, confidence level, and written rationale. Simple input-output solutions are approved automatically. Submissions that require more nuanced interpretations are passed along to the organizers, equipped with Claude's rationale to make fast reviews.

Sapsut transforms Husky Hunt from a 24-hour sprint with a weeks-long wait into an experience with a real finish line. Same-day results mean the awards ceremony happens while the energy is still alive. Teams are incentived to cross the finish line knowing it meant something. The grueling 24 hours becomes worth it when the payoff is immediate, and the drawn-out process that killed motivation is gone.

## Demo

[https://drive.google.com/file/d/1LMcKjvp_Rk_65xzyr0C0og7QVOUPawNl/view?usp=sharing](https://drive.google.com/file/d/1LMcKjvp_Rk_65xzyr0C0og7QVOUPawNl/view?usp=sharing)

## Quick Tidbit:

- **Branding + story**
  - **Sapsut** references a husky whose father was part of the renowned dog-sled team that delivered emergency medicine to remote communities in Alaska (around 674 mile journey). This was national news throughout the country and his son was brought to Northeastern’s campus in 1927 when the school took on the Husky mascot.

## AI integration

Sapsut uses a small pipeline so scoring is fast when it can be, and reviewable when it can’t.

- **OpenAI (GPT‑4o)**
  - **Rubric OCR**: organizers can upload a rubric image; the backend extracts plain text and derives initial criteria.
  - **Photo understanding**: when a submission includes a photo, GPT‑4o produces a detailed, plain-language description of what’s in the image.
- **OpenAI embeddings (`text-embedding-3-small`)**
  - Used to embed submission content and retrieve the most relevant criteria for a task (simple semantic retrieval / lightweight RAG).
- **Anthropic (Claude)**
  - Used for **scoring + rationale**. Given the task, rubric/criteria, retrieved “most relevant” criteria, and the submission content (text or GPT‑4o’s photo description), Claude outputs **strict JSON**:
    - `score` (0..max_points)
    - `confidence` (0..1)
    - `rationale` (human-readable)

### Auto-approve vs review queue

Submissions land in one of three states:

- **Auto-approved**: if confidence is above the configured threshold (or it’s a perfect score with high confidence).
- **Flagged for organizer review**: if the model is uncertain or output validation fails.
- **Reviewed**: when an organizer approves or overrides a queued item.

Confidence thresholds are configurable via environment variables:

- `AUTO_APPROVE_CONFIDENCE_THRESHOLD` (clamped to [0.9, 1.0]; default `1.0`)
- `AUTO_APPROVE_MAX_SCORE_CONFIDENCE_THRESHOLD` (clamped to [0.8, 1.0]; default `0.95`)

### Why this setup

- **Speed + accuracy**: GPT‑4o is used where it’s strongest (vision/OCR). Claude is used where it’s strongest (structured reasoning + written rationale).
- **Reliability**: Claude is required to return **strict JSON**; invalid output falls back to the review queue rather than silently producing a wrong score.
- **Cost control**: embeddings + retrieval keep the prompt focused by surfacing the most relevant rubric criteria.

## AI-assisted development process

- **Feasibility + scope shaping**
  - Used AI early to check feasibility against my current skills/time constraints.
  - Refined the feature list into a concise, shippable flow and bucketed work into **MVP / Nice-to-haves / Out of scope**.
    **Other Brand Identity Aspects**
  - AI helped explore direction for **logo, typeface, and colors** after I provided the name and history.
- **System design acceleration**
  - Used AI to generate a draft **database schema**, **tech stack**, and a **data dictionary**, then iterated to match the actual product flow.
  - Used AI to create **seed data** for faster UI + API iteration.
- **Tooling + automation**
  - Connected **Supabase** as an MCP server inside Cursor to speed up iteration.
  - Used AI to help create and refine **GitHub issues**, draft PR descriptions, and review PRs.
  - Set up **CI/CD** with AI assistance (initial pipeline + iteration).

## Architecture / design decisions

Scope Diagram

- **Mobile app**: Expo / React Native (Expo Router).
- **Backend API**: FastAPI (`backend/main.py`), with routes for tasks, submissions, teams, leaderboard, and organizer actions.
- **Database + storage**: Supabase (tables for tasks/submissions/teams, plus storage buckets for photos).
- **Organizer gating**: organizers enter the organizer code (`ORGANIZER_DEMO_CODE`) once; `POST /organizer/session` exchanges it for a signed session token valid for 24 hours. Wrong codes are rate limited per IP (10 failures per 5 minutes).
- **Team sessions**: participants join with their team's invite code (`POST /teams/join`) and get a signed team token valid for 7 days (`TEAM_SESSION_SECRET`). Submissions are tied to the token's team.
- **Light / dark mode**: follows the system setting by default; the theme toggle overrides it, and the choice is saved on the device.
- **Dev MCPs**: used Supabase / GitHub / Figma MCPs during development.

### Submission integrity and abuse limits

- **Task windows**: the server only lists tasks that are active and past `opens_at`, and only accepts submissions before `closes_at`. Closed tasks stay visible.
- **One submission per task**: for tasks that don't allow multiple submissions, the database enforces one non-error submission per team (a unique index from `supabase/migrations/20261014000000_submission_integrity.sql`). A duplicate gets a clear error instead of a second row.
- **Atomic criteria replace**: editing a task's criteria swaps them in one database call, so a failed save keeps the old criteria.
- **Rate limits** (in memory, per backend process): 50 submissions per team per 10 minutes; 200 failed invite-code attempts per IP per 10 minutes.
- **Request size cap**: request bodies over 11 MB are rejected with `413` (photos up to 10 MB).
- **Production mode**: with `ENV=production`, `/docs`, `/redoc` and `/openapi.json` are turned off.

### Data flow (scoring)

- Participant submits **text**, **photo**, or **combo**.
- If there’s a photo:
  - backend downloads it from Supabase Storage
  - GPT‑4o generates a description
- backend embeds the submission content and retrieves top matching criteria
- Claude returns `{ score, confidence, rationale }` as strict JSON
- backend either:
  - **auto-approves** and updates team totals, or
  - **flags** and inserts into a **review queue** for organizers to approve/override

## Getting started

### Prereqs

- Node.js + npm
- Python 3.11+ (recommended)
- A Supabase project (URL + service key)
- API keys:
  - OpenAI
  - Anthropic

### 1) Install dependencies

Mobile app:

```bash
npm install
```

Backend:

```bash
python3 -m venv backend/venv
source backend/venv/bin/activate
pip install -r backend/requirements.txt
```

### 2) Environment variables

Copy `backend/.env.example` to `backend/.env` (the backend loads env via `python-dotenv`).

Required:

- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `ORGANIZER_DEMO_CODE` (organizer access code; 12+ random characters. Changing it signs out every organizer)
- `TEAM_SESSION_SECRET` (signs team tokens; 32+ random characters, different from the organizer code. Changing it signs out every team). Generate one with `python -c "import secrets; print(secrets.token_urlsafe(48))"`

Optional:

- `SUPABASE_STORAGE_BUCKET` (bucket for photos; default `submission-photos`)
- `CORS_ALLOW_ORIGINS` (comma-separated origins, `*` is ignored; default `http://localhost:8081,http://localhost:19006`)
- `AUTO_APPROVE_CONFIDENCE_THRESHOLD`
- `AUTO_APPROVE_MAX_SCORE_CONFIDENCE_THRESHOLD`
- `ENV` (set to `production` in deployed environments to hide the API docs)

The app reads its config from a root `.env`:

- `EXPO_PUBLIC_API_BASE_URL` (backend URL)
- `EXPO_PUBLIC_SUPABASE_URL`
- `EXPO_PUBLIC_SUPABASE_ANON_KEY`

### 3) Apply database migrations

Migrations live in `supabase/migrations/`. Apply them before (or together with) deploying the backend; editing task criteria needs the function added by the submission-integrity migration.

```bash
supabase db push
```

### 4) Run the backend API

From `backend/` (the backend imports its modules as `services`, `routes`, etc.):

```bash
cd backend
uvicorn main:app --reload --port 8000
```

Health check:

- `GET /health`

### 5) Run the mobile app

```bash
npm run start
```

Then open on iOS/Android via Expo Go or a dev client, depending on your setup.

## Testing

Backend tests:

```bash
backend/venv/bin/pytest backend/tests/ -q
```

The other checks CI runs (lint, types, formatting) are listed in `CLAUDE.md`.

## Error handling notes

- **Strict JSON enforcement**: if Claude returns invalid JSON, the submission is flagged for organizer review rather than producing a score.
- **Storage / model failures**: common failure points (download, OCR, embedding, vision description) are captured and recorded as `status=error` with an `ai_result` payload for debugging.

## Future improvements

- Add caching for embeddings and photo descriptions to reduce recompute on rescore.
- Add swipe gestures for faster organizer review.
- Add file upload retry flows.
- Add a notifications system (e.g., submission status updates / organizer alerts).
- Share rate-limit state across backend workers (it's currently in memory, per process).
