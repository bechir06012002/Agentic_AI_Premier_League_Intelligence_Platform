# Premier League Hub

A personalized Premier League news digest. Every day, AI agents collect football news, summarize it, and rank it for each registered user individually, then deliver it by email and on a web dashboard.

**Live app: [premier-league-hub-web.onrender.com](https://premier-league-hub-web.onrender.com/)**

## How it works

```mermaid
flowchart LR
    BBC["BBC Sport"] --> SCRAPE
    SKY["Sky Sports"] --> SCRAPE
    YT["YouTube"] --> SCRAPE

    subgraph CRON["Daily cron job on Render"]
        direction LR
        SCRAPE["1 · Scrape"] --> ENRICH["2 · Enrich<br/>articles + transcripts"]
        ENRICH --> DIGEST["3 · Digest Agent<br/>summarize each item"]
        CURATOR["4 · Curator Agent<br/>rank per user"] --> EMAIL["5 · Email Agent<br/>write the email"]
    end

    DIGEST --> DB[("Supabase<br/>PostgreSQL")]
    DB --> CURATOR
    EMAIL -->|Gmail SMTP| INBOX["User inbox"]
    DB --> WEB["React dashboard"]
```

Steps 1 to 3 run once per day and produce a shared pool of summaries: each article is summarized exactly once, no matter how many users are registered. Steps 4 and 5 loop over the registered profiles, so every user gets a different edition while the expensive summarization cost stays flat as the audience grows.

Three agents do the work. The **Digest Agent** turns one article or video transcript into a clean title and a short summary. The **Curator Agent** ranks the day's summaries against a single user profile and justifies each pick. The **Email Agent** writes the personal greeting and assembles the final digest. Each one is a single JSON-mode completion validated with Pydantic.

## Tech stack

| Layer | Choice |
|---|---|
| Backend | Python 3.12, managed with [uv](https://docs.astral.sh/uv/) |
| Database | PostgreSQL on [Supabase](https://supabase.com/), accessed with SQLAlchemy |
| LLM | OpenAI API (`gpt-4o-mini` by default) |
| Scraping | `feedparser`, `youtube-transcript-api`, `docling` |
| Email | Gmail SMTP |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| Auth | Supabase Auth with Row Level Security |
| Infrastructure | Docker, Render (cron service + static site) |

## Project structure

```
backend/
  daily_runner.py       # the five-step pipeline, entrypoint for the cron job
  app/
    scrapers/           # bbc_sport.py, sky_sports.py, youtube.py
    services/           # enrichment, digest generation, email delivery
    agent/              # digest_agent.py, curator_agent.py, email_agent.py
    database/           # SQLAlchemy models, connection, repository
frontend/
  src/                  # pages, components, contexts, Supabase client
render.yaml             # Render blueprint: cron service + static site
```

## Getting started

**Backend**

```bash
cd backend
docker compose -f docker/docker-compose.yml up -d   # local Postgres
cp app/services/example.env app/services/.env       # then fill in the values
uv run python -m app.database.create_tables
uv run python daily_runner.py
```

**Frontend**

```bash
cd frontend
cp example.env .env                                 # then fill in the Supabase values
npm install
npm run dev
```

**Environment variables**

| Variable | Used by | Purpose |
|---|---|---|
| `DATABASE_URL` | Backend | Supabase PostgreSQL connection string |
| `OPENAI_API_KEY` | Backend | Powers all three agents |
| `MY_EMAIL` / `APP_PASSWORD` | Backend | Gmail account and app password used to send the digests |
| `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` | Frontend | Supabase project credentials, read at build time |

## Deployment

`render.yaml` describes the whole deployment: a cron service that builds `backend/Dockerfile` and runs `python daily_runner.py` on a daily schedule, and a static site that builds and serves the Vite frontend. Database and authentication live in Supabase, and secrets are entered in the Render dashboard rather than committed.

## Video demonstration

A short walkthrough of the app: sign-up, onboarding, the personalized dashboard, and the daily email.

<!-- Paste the video link or embed below -->
