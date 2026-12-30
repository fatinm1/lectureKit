# LectureKit

## 60-second demo



https://github.com/user-attachments/assets/46d76fdf-15e6-48e3-a01e-830889ccd648



**[Watch or download the demo](https://github.com/fatinm1/lectureKit/releases/download/demo-v1/LectureKit-Demo.mp4)** · 60 seconds

Real footage on an MIT 6.006 lecture: a timestamped outline that jumps the video, flashcards, and Ask the lecture, with answers that cite timestamps and say when the lecture doesn't cover a question.

**Turn any YouTube lecture into intelligence — instantly.**

LectureKit is a multi-agent AI system built for the **Cloudforce Frontier Internship Hackathon**. Paste any public YouTube lecture URL and get a complete study environment, a private faculty audit, or a curriculum coverage map — powered by six distinct AI agents.

**Live:** https://lecture-kit.vercel.app  
**Backend:** https://lecturekit-production.up.railway.app  
**GitHub:** https://github.com/fatinm1/lectureKit

---

## Results

Measured in production (Nov 17–18, 2026). Quality numbers come from the eval harness ([Evals](#evals)) on a small labeled set (2 lectures, 18 search questions, 8 chat questions), so treat them as a baseline rather than a benchmark.

| | Before | Now |
|---|---|---|
| Time to first content | 69–77 s (blocking request) | **2.7–3.1 s** (background job + SSE) |
| First summary words | 70–81 s | **3.5–4.7 s** (streamed) |
| Full study kit | 70–81 s | **38–48 s** (two parallel Claude calls) |
| Same lecture again | 44 s | **7 ms** (Postgres/Redis result cache), ~$0.066 saved |
| Lecture length read by the faculty audit | first ~40 min | **whole lecture** (map-reduce; tested on a 68-min lecture) |
| Search: right moment in top 3 | not measured | **94%** (hit@1 78%, MRR 0.87) |
| Chat: answerable questions citing the right moment | — | **100%** (4/4) |
| Chat: says "the lecture doesn't cover this" when it doesn't | — | **100%** (4/4) |
| Chat: first words / cost per question | — | **1.5–1.9 s** / **~$0.01** |
| Study kit structure checks | not measured | **24/24** |

Production checks also caught eight bugs the unit tests didn't. Two examples: a `tools` list on the streaming call made Claude drop its section markers, and CORS was missing `PATCH`, so rename failed in browsers. Each fix came with a test or eval check for that case.

---

## Three Capabilities. One URL

### Capability 1 — Student

A college student pastes a lecture URL and gets:

- Structured outline with timestamped jump-points back into the video
- Summaries at three depths — 90 seconds, 5 minutes, and full
- 10 flashcards with source timestamp citations
- Semantic search — finds the exact moment in the video that answers any question
- Ask the lecture — a chat that answers from the lecture only, with timestamp citations
- Bilingual support in English, Spanish, French, Bengali, and Arabic

### Capability 2 — Faculty

A faculty member pastes their lecture URL and gets a private audit across:

- Pedagogical quality
- Accessibility
- Equity and inclusion
- Clarity and delivery

Each dimension has a score, strengths, timestamped issues, and specific suggested rewrites. A single top priority fix is highlighted at the top.

### Capability 3 — Provost

A provost pastes multiple lecture URLs and their course learning objectives and gets:

- A curriculum coverage map showing which objectives were covered, partially covered, or missing
- Evidence from the lectures with specific timestamps
- Critical gaps with impact analysis
- Five prioritized recommendations

---

## Architecture — Six AI Agents

### Agent 1 — Transcript Agent

- Fetches transcript via **Supadata API** (primary — handles YouTube bot detection on cloud servers)
- Falls back to **yt-dlp** with multi-proxy support
- Cleans text: strips disfluencies (um/uh), HTML tags, collapses whitespace, deduplicates consecutive phrases
- Chunks into ~500-word segments with precise timestamps
- Validates video ID format before attempting fetch to fail fast on invalid URLs

### Agent 2 — Content Agent

- Uses **Claude Sonnet** via Anthropic SDK
- **Two parallel calls** (background jobs): the three summaries are **streamed** as plain text and shown as Claude writes them, while a second call returns the outline + 10 flashcards as JSON
- **Prompt caching:** both calls share a system prompt holding the transcript (`cache_control: ephemeral`). The structured call starts once the streaming call has begun responding, so it reads the transcript from cache instead of paying for it twice. Token usage, including cache reads, is reported per call in each job's `done` event
- **Stop button:** both calls stream, so pressing Stop closes them within about half a second, which stops generation and billing. Whatever was written so far is kept
- The blocking `/process` fallback still uses a single call
- Outline, flashcards, faculty audits and curriculum maps come back as **structured output**: a forced tool call whose input schema is generated from Pydantic models (see below)
- Explicit English output regardless of transcript language

### Agent 3 — Search Agent

- Embeds transcript chunks **locally** using `sentence-transformers` `all-MiniLM-L6-v2`
- Stores vectors in **Postgres + pgvector** when `DATABASE_URL` is set, otherwise in local **ChromaDB** (one collection per video_id); both use cosine distance
- Skips reindexing if collection already exists
- Under 0.02s search latency

### Agent 4 — Translation Agent

- Translates outline, summaries, and flashcards via **Claude Sonnet**
- Supports English, Spanish, French, Bengali, Arabic
- Falls back to two smaller Claude calls only when the single-call output is truncated or unparseable
- Frontend caches translations per language in component state

### Agent 5 — Faculty Agent

- Audits lecture across pedagogy, accessibility, equity, and clarity
- Uses **Claude Sonnet** with max 8000 tokens
- Background jobs read the whole lecture: transcripts over 6,000 words are condensed into section notes first (map-reduce)
- Returns overall score, top priority fix, 4 category audits, 5 prioritized fixes with timestamps and suggested rewrites

### Agent 6 — Provost Agent

- Accepts up to 10 YouTube URLs + learning objectives text
- Background jobs read each lecture in full: transcripts over 4,000 words are condensed into section notes first (map-reduce)
- Maps objectives to covered/partial/missing with evidence and timestamps
- Handles partial failures gracefully — processes successful URLs and reports which ones failed

---

## Background Jobs and Live Progress

Processing a lecture takes over a minute, mostly waiting on Claude. Instead of holding one HTTP request open for that long:

1. `POST /jobs` validates the URL, enqueues an **ARQ** job in **Redis**, and returns a `job_id` in milliseconds.
2. The worker runs the agents and appends an event to a **Redis Stream** as each stage finishes: `transcript_fetched`, then concurrently `chunks_indexed`, `summary_delta` (summary text as Claude writes it, batched about every 100 ms) → `summaries_ready`, and `outline_ready` → `flashcards_ready`; finally `done`, `failed` or `cancelled`.
3. `GET /jobs/{id}/events` streams those events to the browser as **Server-Sent Events**.
4. Student mode opens `/study` as soon as the transcript is ready. The video player appears first, search becomes usable when indexing finishes (usually before Claude is done), and the outline, summaries and flashcards fill in as they arrive.

Why a Redis Stream rather than pub/sub: every event is kept, so a browser that connects late, refreshes, or drops its connection gets the full history. The stream entry id is used as the SSE `id`, so `EventSource` resumes from `Last-Event-ID` without receiving anything twice.

The worker runs inside the API process by default, so the API and worker share one ChromaDB directory. Jobs are never retried automatically, because a retry would quietly spend Claude credits again. If `REDIS_URL` isn't set, `POST /jobs` returns 503 and the frontend falls back to the blocking endpoints, so the frontend and backend can be deployed in either order. Deployment steps: [docs/deploy-railway.md](docs/deploy-railway.md).

To measure time to first visible content before and after against a live backend:

```bash
cd backend && python scripts/measure_ttfc.py --api <backend-url> <lecture-url> [...]
```

---

## Persistence and Caching

With `DATABASE_URL` set (Postgres + pgvector), LectureKit stores everything it would otherwise recompute:

| Table | Holds | Why |
|---|---|---|
| `lectures` | one row per video | parent of everything else |
| `transcript_chunks` | timestamped chunks + 384-d embedding (`vector`) | a transcript is fetched once; search survives redeploys |
| `results` | study kits / faculty reports keyed by `(video_id, kind, language, prompt_version)` | a popular lecture is generated once and served to everyone |
| `jobs` | every job: cache hit or not, timings, Claude token usage | source of the hit-rate and spend metrics |

- **Prompt-versioned results.** `prompt_version` is a hash of the prompts, model and output limits. Edit a prompt and old results simply stop matching, so they're regenerated instead of being served stale. The transcript and embeddings are still reused.
- **Cached jobs look like fresh ones.** A cache hit replays the same SSE events (minus the streamed text) in milliseconds, so the frontend needs no special case.
- **Redis in front of Postgres.** Result lookups (1 h TTL) and search queries (10 min TTL, normalized text) are served from Redis first.
- **Exact vector search.** Search is always scoped to one lecture (at most a few hundred chunks), so it runs as an exact cosine scan behind the primary-key index. An approximate HNSW index would add little and needs care to stay correct under the `video_id` filter.
- **`GET /metrics`** reports cache hit rates, median latency for hits versus misses, Claude tokens spent, and tokens and dollars saved by the cache. The dollar figures are estimates; prices are set by environment variables.

Without `DATABASE_URL` the app behaves as before: no result cache, and search uses local ChromaDB.

---

## Ask the lecture

A chat on the study page that answers questions using only what was said in the lecture.

1. **Retrieve.** The question is embedded and the 5 closest transcript chunks are pulled from the same pgvector index as search. They're numbered [1]–[5] in lecture order, each with its time range.
2. **Answer.** Claude gets only those excerpts and must cite every claim inline ("…the negative gradient [2]."). If the excerpts don't answer the question it has to say so, not fall back on general knowledge. The answer streams over SSE (`sources` → `delta` × N → `done`), and Stop or closing the tab ends the Claude call too.
3. **Check.** The server keeps only citations that point at a retrieved excerpt. An answer with no valid citation is marked `grounded: false`, and the UI says it may not be covered by the lecture. Valid citations become timestamp chips that seek the video.

Follow-ups work: the last 3 turns go back as plain Q/A, but their excerpts aren't resent, which keeps follow-up questions cheap. First questions are cached per lecture and normalized question for 7 days. Answers are capped at 700 tokens, and `ANTHROPIC_ASK_MODEL` can point the chat at a cheaper model. `/ask` is behind the same per-minute budget as the other AI endpoints, and `/metrics` reports answers, the ungrounded rate and the cache hit rate. The conversation is kept per lecture in the browser, so a refresh doesn't lose it.

---

## Evals

`backend/evals/` measures quality against a live API with a fixed, labeled question set (`evals/dataset.json`):

| Suite | Measures | Cost |
|---|---|---|
| `retrieval` | Search: does a returned chunk overlap the labeled moment? hit@1, hit@3, hit@5, MRR | Free (embeddings only) |
| `content` | Cached study kits: outline order and coverage of the whole lecture, 10 unique flashcards spread across it, summary lengths on target | Free (reads the cache) |
| `ask` | Chat: answerable questions must cite the labeled moment; questions the lecture doesn't cover must be called out as not covered | ~$0.01 per new question; repeats are cached |

```bash
cd backend && pip install httpx
python -m evals.run                                  # retrieval + content
python -m evals.run --suites retrieval,content,ask --out report.md
```

Or Actions → **Evals** → Run workflow; the report lands on the run's summary page. Each report states the Claude spend for that run (from `/metrics`). Gold time ranges came from generated outlines, so they're marked `verified: false` until a human checks them.

---

## Accounts, library and sharing

- **Email + password accounts.** Passwords are hashed with argon2id. Logins take the same time whether or not the email exists, and login/signup are limited to 10 tries per IP per hour. Changing your password signs you out everywhere else; deleting your account removes your library and every share link.
- **Sessions** are 30-day bearer tokens. The browser keeps the token; the database keeps only its SHA-256, so a database leak doesn't hand out live sessions. A header instead of a cookie because the frontend (Vercel) and API (Railway) are on different sites, where browsers increasingly block third-party cookies.
- **Library.** Every run finished while signed in is saved automatically: study kits, faculty audits and curriculum maps, each as a snapshot so it never changes when prompts or caches move on. Runs finished *before* signing in are remembered for a day and saved when you sign in. Open, rename, filter and delete from `/library`.
- **Read-only share links.** Share turns on an unguessable link (`/s/<token>`) that opens the item for anyone, signed in or not, with a "shared with you" banner and nothing about the owner. Stop sharing kills the link at once; sharing again makes a new one. Shared pages are `noindex`.
- **Not yet:** password reset by email (needs an email provider).

---

## Production basics

- **Spend accounting.** Every Claude call reports its token usage to one place (`usage.py`). That includes retries, rejected tool calls, fallbacks, chat, translation and the map step, since all of them are billed. Usage is counted lifetime, per agent and per UTC day. `/metrics` shows estimated dollars in total, by agent and for today.
- **Daily budget.** With `DAILY_BUDGET_USD` set, new AI requests get a 503 (with `Retry-After`) once today's estimate reaches it. Reads, search and cached lectures already open keep working.
- **Per-IP rate limits.** A fixed one-hour window in Redis, so it holds across restarts: 20 runs and 60 chat questions per visitor per hour by default. The client IP comes from Railway's `X-Real-IP`, not `X-Forwarded-For`, which anyone can forge to get a fresh bucket. Limited responses are 429s with `Retry-After` and a plain-English message, and they still carry CORS headers so the browser can show it.
- **Structured logs and request IDs.** JSON logs, one line per event, plus one line per request (method, path, status, duration, client IP). Each request gets an ID, either the caller's `X-Request-ID` or Railway's, that's on every log line and echoed in the response.
- **Sentry (opt-in).** On only when `SENTRY_DSN` is set, and never sends request bodies or cookies.
- **PostHog (opt-in).** On only when `NEXT_PUBLIC_POSTHOG_KEY` is set. It's loaded on demand with autocapture and session recording off, and events carry mode, timings and outcomes only: no URLs, lecture content or questions.
- **Tests.** About 140 offline tests (fake Claude, real Redis and Postgres in CI) cover the pipeline, caching, structured outputs, map-reduce, chat, limits and logging. The streaming UI is checked with Playwright scripts against a local fake backend.

Setup steps are in [docs/deploy-railway.md](docs/deploy-railway.md#protecting-your-anthropic-balance-recommended).

---

## Long lectures (map-reduce)

Each mode can only read so much in one prompt, and long lectures used to be cut silently. Faculty read the first 6,000 words (about 40 minutes). Provost read the first 4,000 words of each lecture. Student sent everything in one prompt, however long.

Now every mode has a word budget, and a lecture over it goes through two steps:

1. **Map.** The transcript is split on chunk boundaries into sections of about 4,000 words. Each section gets structured notes from Claude, in parallel (4 at a time): a title, a dense summary, 6–12 timestamped key points, and the terms the lecturer defines. These are forced tool calls validated by Pydantic, and every timestamp must fall inside its own section; a stray one is sent back for correction.
2. **Reduce.** The notes are turned back into timestamped pseudo-chunks and handed to the existing agents, which format, prompt and validate exactly as before. A 2.5-hour lecture (about 22,000 words) becomes roughly 3,000 words of notes.

| Mode | Budget | Over budget |
|------|--------|-------------|
| Student | 9,000 words (~1 h; `LONG_LECTURE_WORDS`) | summaries + outline + flashcards from the notes |
| Faculty | 6,000 words | audit from the notes, covering the whole lecture |
| Provost | 4,000 words per lecture | each long lecture is mapped (all in parallel); short ones stay raw |

Notes are cached per lecture (`kind = "notes"`, keyed by their own prompt version), so the map step runs once and Student, Faculty and Provost all reuse it. Search always indexes the full transcript, not the notes. The study page shows "Long lecture: 3 of 6 sections read…" while the map step runs, and Stop cancels it. `ANTHROPIC_MAP_MODEL` can point the map step at a cheaper model than the rest.

---

## Data Flow

```text
User pastes URL + selects mode
              │
              ▼
   Next.js Frontend (Vercel)
              │
              ▼
FastAPI Backend (Railway EU West)
              │
              ▼
Agent 1: Transcript Agent ◄── Supadata API / yt-dlp
              │
      ┌───────┼─────────┐
      │       │         │
      ▼       ▼         ▼
   Agent 2    Agent 3     Agent 5/6
   Content    Search      Faculty / Provost
  (Claude) (MiniLM+ChromaDB) (Claude)
      │       │               │
      └───┬───┘               │
          │                   │
          ▼                   ▼
    localStorage        localStorage
          │                   │
          ▼                   ▼
       /study        /report or /curriculum
          │                   │
          ▼                   ▼
   YouTube iframe       YouTube iframe
   (seekTo via postMessage)
```

Agent 2 and Agent 3 run in parallel in Student mode. With background jobs, every arrow above becomes an SSE event, and the study page renders each section as soon as its event arrives. Agent 4 (Translation) runs on demand when the user selects a language — separate /translate call, cached per session.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14, TypeScript, Tailwind CSS |
| Design | Lumina design system — Playfair Display + Inter |
| Backend | FastAPI, Python 3.11, uvicorn |
| Jobs | ARQ worker + Redis Streams, Server-Sent Events |
| LLM | Claude Sonnet — claude-sonnet-4-6 |
| Embeddings | sentence-transformers all-MiniLM-L6-v2 (local) |
| Database | Postgres + pgvector (transcripts, embeddings, cached results, job log) |
| Cache | Redis (hot result + search cache, metrics counters) |
| Vector Store (fallback) | ChromaDB when `DATABASE_URL` isn't set |
| Transcript | Supadata API (primary) + yt-dlp (fallback) |
| Deployment | Vercel (frontend) + Railway EU West (backend) |

---

## Performance

Measured in production on Nov 17–18, 2026, with lectures of 19 min, 50 min, 68 min and 2.5 h:

| Metric | Value |
|--------|-------|
| Time to first content, blocking `/process` (before) | 69–77 s |
| Time to first content, background jobs + SSE | **2.7–3.1 s** |
| Search usable after submit | 4.2–6.4 s |
| First summary words, streamed (before: 70–81 s) | **3.5–4.7 s** |
| Full study kit: one call (before) → two parallel calls | 70–81 s → **38–48 s** |
| Repeat request for a processed lecture (result cache) | 44 s → **7 ms** |
| "Ask the lecture": first words / cost per question | **1.5–1.9 s** / ~$0.01 |
| `POST /jobs` server time | 14 ms |
| Semantic search latency | <0.02 seconds |
| Chunks from 2.5hr lecture | 50 |
| Languages supported | 5 |
| Flashcards per lecture | 10 |
| Max Provost lectures | 10 |

---

## Local Development

### Backend

```bash
docker compose up -d            # Redis + Postgres/pgvector (both optional)
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Add your ANTHROPIC_API_KEY and SUPADATA_API_KEY to .env
# Optional: REDIS_URL=redis://localhost:6379 for background jobs + live progress
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Tests

```bash
cd backend
pip install pytest
python -m pytest -q
# Job/SSE tests need Redis; storage/cache tests also need Postgres with pgvector:
TEST_REDIS_URL=redis://localhost:6379/0 \
TEST_DATABASE_URL=postgresql://postgres:postgres@localhost:5432/lecturekit \
python -m pytest -q
```

No API keys or network needed: Claude, transcript fetching and the embedding model are mocked.

### Frontend

```bash
cd frontend
npm install
cp .env.local.example .env.local
# Set NEXT_PUBLIC_API_URL=http://localhost:8000
npm run dev
```

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Description |
|----------|-------------|
| ANTHROPIC_API_KEY | Required for Content, Translation, Faculty, Provost agents |
| ANTHROPIC_MODEL | Claude model (default: claude-sonnet-4-6) |
| SUPADATA_API_KEY | Required for YouTube transcript fetching |
| CORS_ORIGINS | Comma-separated list of allowed frontend origins |
| CHROMA_DB_PATH | Path to ChromaDB storage (default: /tmp/chroma_db) |
| YOUTUBE_COOKIES_BASE64 | Base64-encoded cookies.txt for yt-dlp fallback |
| YTDLP_COOKIE_FILE | Path to decoded cookies file (default: /tmp/cookies.txt) |
| YOUTUBE_PROXY_URL | Primary proxy URL for yt-dlp fallback |
| YOUTUBE_PROXY_URL_1 through _9 | Additional proxy URLs tried in sequence |
| REDIS_URL | Enables background jobs + live progress (unset → blocking endpoints only) |
| DATABASE_URL | Postgres + pgvector: result cache, persistent search (unset → no cache, local ChromaDB) |
| RUN_WORKER_IN_PROCESS | Run the ARQ worker inside the API process (default `true`) |
| WORKER_MAX_JOBS | Lectures processed concurrently per worker (default `2`) |
| LONG_LECTURE_WORDS | Student word budget before map-reduce kicks in (default `9000`) |
| MAP_SECTION_WORDS | Target words per map section (default `4000`) |
| MAP_CONCURRENCY | Sections mapped in parallel (default `4`) |
| ANTHROPIC_MAP_MODEL | Model for the map step (default: `ANTHROPIC_MODEL`) |
| ANTHROPIC_ASK_MODEL | Model for "Ask the lecture" (default: `ANTHROPIC_MODEL`) |
| DAILY_BUDGET_USD | Stop new AI work once today's estimated spend reaches this (unset = off) |
| RATE_LIMIT_PER_HOUR / ASK_RATE_LIMIT_PER_HOUR / AUTH_RATE_LIMIT_PER_HOUR | Per-IP hourly limits for runs / chat questions / sign-in attempts (defaults 20 / 60 / 10; 0 = off) |
| SENTRY_DSN | Error tracking (unset = off) |
| LOG_FORMAT / LOG_LEVEL | `json` (default) or `text`; log level (default `INFO`) |
| PRICE_*_PER_MTOK | Token prices for the dollar estimates (default: Sonnet list prices) |

### Frontend (`frontend/.env.local`)

| Variable | Description |
|----------|-------------|
| NEXT_PUBLIC_API_URL | Backend URL (default: http://localhost:8000) |
| NEXT_PUBLIC_POSTHOG_KEY / NEXT_PUBLIC_POSTHOG_HOST | Optional PostHog analytics (unset = not loaded) |

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /health | Health check |
| POST | /jobs | Enqueue a student / faculty / provost run; returns `job_id` immediately (202) |
| GET | /jobs/{job_id} | Job status and final result |
| GET | /metrics | Structured-output path counts and parse-failure rate, cache hit rates, latency for hits vs misses, Claude tokens/$ spent and saved |
| POST | /jobs/{job_id}/cancel | Stop a running student job; keeps what was generated so far |
| GET | /jobs/{job_id}/events | Server-Sent Events progress stream (replays from start or `Last-Event-ID`) |
| POST | /process | Student mode, blocking (fallback when Redis isn't configured) |
| POST | /search | Semantic search for a processed video |
| POST | /ask | "Ask the lecture": grounded answer with `[n]` citations, streamed as SSE |
| POST | /auth/signup, /auth/login, /auth/logout | Email + password sessions (bearer token) |
| GET | /lectures/{video_id} | Stored lecture info + cached study kit, read-only (used by the evals) |
| GET | /auth/me | The signed-in user |
| POST / DELETE | /auth/password, /auth/account | Change password (ends other sessions) / delete account and library |
| GET / POST | /library | List the library / save a finished job (`{job_id}`) |
| GET / PATCH / DELETE | /library/{id} | Open / rename / delete an item |
| POST / DELETE | /library/{id}/share | Turn a read-only share link on / off |
| GET | /shared/{token} | A shared item (no sign-in needed) |
| POST | /translate | Translate study materials to a target language |
| POST | /faculty | Faculty audit report |
| POST | /provost | Provost curriculum map (multiple URLs) |

CORS preflight is handled by FastAPI's `CORSMiddleware` using `CORS_ORIGINS`.

---

## Project Structure

```
lectureKit/
├── backend/
│   ├── main.py                   # FastAPI app, all endpoints, CORS
│   ├── services.py               # Shared agent singletons + error classification
│   ├── budget.py                 # Per-process rate/concurrency guard for AI routes
│   ├── db/
│   │   ├── store.py              # Postgres + pgvector: schema, transcripts, embeddings, results, job log
│   │   └── cache.py              # Redis read-through cache + hit/miss and token counters
│   ├── jobs/
│   │   ├── routes.py             # POST /jobs, GET /jobs/{id}, SSE /jobs/{id}/events, lifespan
│   │   ├── pipeline.py           # Student / Faculty / Provost pipelines that emit stage events
│   │   ├── events.py             # Redis Streams job state + event bus
│   │   └── worker.py             # ARQ worker (in-process or `arq jobs.worker.WorkerSettings`)
│   ├── agents/
│   │   ├── transcript_agent.py   # Agent 1: Supadata + yt-dlp + clean + chunk
│   │   ├── content_agent.py      # Agent 2: Claude outline + summaries + flashcards
│   │   ├── search_agent.py       # Agent 3: MiniLM embeddings + ChromaDB
│   │   ├── translate_agent.py    # Agent 4: Claude translation, 5 languages
│   │   ├── faculty_agent.py      # Agent 5: pedagogical audit
│   │   └── provost_agent.py      # Agent 6: curriculum map
│   ├── models/
│   │   └── schemas.py            # Pydantic request/response models
│   ├── tests/                    # pytest suite (Claude, transcripts, embeddings mocked)
│   └── requirements.txt
└── frontend/
    └── app/
        ├── layout.tsx            # Playfair Display font, lumina.css
        ├── page.tsx              # Marketing landing page
        ├── app/page.tsx          # URL input + mode toggle + loading stepper
        ├── study/page.tsx        # Student study dashboard
        ├── report/page.tsx       # Faculty audit report
        ├── curriculum/page.tsx   # Provost curriculum map
        ├── components/
        │   ├── app/
        │   │   ├── ProcessUrlPanel.tsx      # Main input + mode toggle
        │   │   ├── AppWorkspaceNavbar.tsx   # Shared navbar
        │   │   └── AppSubpageHeader.tsx     # Back arrow + page title
        │   └── marketing/                   # Landing page components
    ├── types/
    │   └── lecture.ts            # All TypeScript types
    └── utils/
        ├── format.ts             # Timestamp formatting
        └── jobs.ts               # POST /jobs + EventSource client
```

---

## Key Engineering Decisions

**YouTube bot detection:** Railway cloud IPs are blocked by YouTube. Tried 10 datacenter proxies, cookies, and region changes — all failed. Supadata API handles bot detection on their end and became the primary transcript source.

**Local embeddings:** sentence-transformers all-MiniLM-L6-v2 runs locally on Railway with no external API cost, no rate limits, and under 0.02s search latency after indexing.

**Parallel agent execution:** In Student mode, Agent 2 (Content, network-bound on Claude) and Agent 3 (Search indexing, CPU-bound embeddings) run concurrently in a thread pool once Agent 1's chunks are ready, so total time is max(content, indexing) instead of the sum.

**Non-blocking endpoints:** Every endpoint that calls a blocking agent is a plain `def`, so FastAPI runs it in its threadpool. An `async def` endpoint calling blocking code would freeze the event loop for every other user (a regression test guards this).

**localStorage session management:** Results are stored in localStorage immediately after the API response. Output pages read from localStorage on mount. No database required for hackathon scope.

**YouTube seekTo:** Every timestamp in the app seeks the embedded YouTube player using the iframe postMessage API with enablejsapi=1 and the page origin in the embed URL.

**Structured outputs instead of JSON repair:** every structured result (study outline + flashcards, faculty audit, curriculum map) is a forced tool call (`tool_choice: {"type": "tool"}`) whose `input_schema` is generated from a Pydantic model. Claude returns arguments that already have the right shape, so there are no markdown fences or truncated text to repair. The Pydantic validators then check what JSON Schema can't:
- timestamps fall inside the lecture
- the outline is chronological
- exactly 10 flashcards and 5 prioritized fixes
- cited lecture numbers exist

A failed check goes back to Claude once as an `is_error` tool result listing the exact errors, so the retry is a correction in context. The old text prompt and 4-strategy parser (strip fences → outermost braces → raw loads → repair call) stay as a last resort. Each call's path (`tool`, `tool_retry`, `legacy_fallback`, `failed`) is counted, and `GET /metrics` reports the first-try rate and parse-failure rate per agent.

Two lessons from production, both caught by `/metrics` rather than the unit tests:
- **Keep the streamed summaries call tool-free.** Sending the same tool list with `tool_choice: none` (to share one cached prompt prefix) made Claude drop the `@@SUMMARY_*@@` section markers, and every Student run failed.
- **Don't ask the model for what you can compute.** The curriculum map's `coverage_distribution` is just a count of the per-objective statuses. Claude kept miscounting it, even after a retry that named the mismatch, so the server now derives it and it's no longer in the tool schema.

**Map-reduce for long lectures:** see [Long lectures](#long-lectures-map-reduce).

---

Built by **Fatin Mojumder**.

## Verification and operating limits

Run `cd backend && python -m pytest -q` for the offline suite (parser, repair, schema rejection, URLs, cleaning, search ranking, API concurrency); Claude, transcripts and the embedding model are mocked. The existing frontend smoke script expects a running frontend/backend and can call the configured model, so it is separate from free offline CI.

The multi-agent design is a staged application workflow, not a guarantee of autonomous reasoning or factual correctness. Retrieval latency is not a retrieval-quality score. Evaluate timestamp grounding and retrieval on a labeled set before claiming accuracy. Public demo operators should enforce authenticated usage quotas, concurrency limits, retention policies, and cost monitoring before accepting untrusted workloads at scale. Faculty/curriculum routes are plain `def` endpoints, so FastAPI runs their blocking work in its threadpool instead of on the event loop.

Public AI routes have a per-process rolling budget (default 10 starts/minute, 2 concurrent). Configure `AI_REQUESTS_PER_MINUTE` and `AI_MAX_CONCURRENT` explicitly for the deployment. Rejected requests return 429 without starting provider work. This intentionally bounds the whole demo, not individual identities; multi-worker deployments need a shared external quota and authentication.
