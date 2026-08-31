# Premier League Hub

An AI-powered personalized **Premier League news digest**. AI agents collect football news, summarize it, rank it for each user, and deliver personalized digests by email and through a web dashboard.

**Live app:** [premier-league-hub-web.onrender.com](https://premier-league-hub-web.onrender.com/)

## How It Works

```mermaid
flowchart LR
    NEWS["BBC Sport · Sky Sports · YouTube"] --> SCRAPE["Scrape & Enrich"]
    SCRAPE --> DIGEST["Digest Agent"]
    DIGEST --> DB[("Supabase PostgreSQL")]
    DB --> CURATOR["Curator Agent"]
    CURATOR --> EMAIL["Email Agent"]
    EMAIL --> INBOX["User Inbox"]
    DB --> WEB["React Dashboard"]
```

Three AI agents handle the pipeline:

* **Digest Agent** — summarizes articles and video transcripts.
* **Curator Agent** — ranks content based on each user's profile.
* **Email Agent** — generates and delivers the personalized digest.

## Tech Stack

| Layer      | Technology                                  |
| ---------- | ------------------------------------------- |
| Backend    | Python, SQLAlchemy                          |
| AI         | OpenAI API, Pydantic                        |
| Database   | PostgreSQL, Supabase                        |
| Scraping   | feedparser, YouTube Transcript API, Docling |
| Frontend   | React, TypeScript, Vite, Tailwind           |
| Auth       | Supabase Auth + RLS                         |
| Deployment | Docker, Render                              |
| Email      | Gmail SMTP                                  |

## Project Structure

```text
backend/
├── daily_runner.py
├── app/
│   ├── scrapers/
│   ├── services/
│   ├── agent/
│   └── database/

frontend/
└── src/

render.yaml
```

## Getting Started

### Backend

```bash
cd backend
uv sync
uv run python -m app.database.create_tables
uv run python daily_runner.py
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Configure the required environment variables for **Supabase, OpenAI, and Gmail** before running the application.

## Deployment

The application is deployed on **Render**, with Supabase providing the PostgreSQL database and authentication. A daily cron job runs the news collection and AI digest pipeline.

## Demo

https://github.com/user-attachments/assets/8d122463-994a-45eb-bc28-be5e0a44afa5
