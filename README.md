<div align="center">

# ⚽ Premier League Hub

**AI-powered personalized Premier League news digests.**

Collect news, summarize and rank content with AI agents, then deliver personalized digests through email and a web dashboard.

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python\&logoColor=white)](#)
[![React](https://img.shields.io/badge/React-TypeScript-61DAFB?logo=react\&logoColor=white)](#)
[![OpenAI](https://img.shields.io/badge/AI-OpenAI%20API-412991?logo=openai\&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql\&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Deployment-Docker-2496ED?logo=docker\&logoColor=white)](#)

**[🌐 Live App](https://premier-league-hub-web.onrender.com/)**

</div>

---

## 📖 Table of Contents

* [✨ Features](#-features)
* [🧠 How It Works](#-how-it-works)
* [🛠️ Tech Stack](#️-tech-stack)
* [📁 Project Structure](#-project-structure)
* [⚙️ Getting Started](#️-getting-started)
* [🚀 Deployment](#-deployment)
* [🎬 Demo](#-demo)

---

## ✨ Features

|                             |                                                                |
| --------------------------- | -------------------------------------------------------------- |
| 📰 **News Collection**      | Collects football news from BBC Sport, Sky Sports, and YouTube |
| 🤖 **AI Summarization**     | Summarizes articles and video transcripts automatically        |
| 🎯 **Personalized Ranking** | Ranks news based on each user's profile and interests          |
| 📧 **Email Digests**        | Generates and delivers personalized daily digests              |
| 🖥️ **Web Dashboard**       | Browse personalized news through a React dashboard             |
| 🔐 **Authentication**       | Supabase Auth with Row Level Security                          |

---

## 🧠 How It Works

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

Three AI agents power the personalization pipeline:

1. 📰 **Digest Agent** — summarizes articles and video transcripts.
2. 🎯 **Curator Agent** — ranks content based on each user's profile.
3. 📧 **Email Agent** — generates and delivers the personalized digest.

---

## 🛠️ Tech Stack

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

---

## 📁 Project Structure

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

---

## ⚙️ Getting Started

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

> ⚠️ Configure the required environment variables for **Supabase, OpenAI, and Gmail** before running the application.

---

## 🚀 Deployment

The application is deployed on **Render**, with **Supabase** providing PostgreSQL and authentication.

A daily cron job automatically runs the news collection and AI digest pipeline.

---

## 🎬 Demo

https://github.com/user-attachments/assets/8d122463-994a-45eb-bc28-be5e0a44afa5

```
<!--
  Add your own demo video here.
  GitHub automatically renders a user-attachments video URL
  as an inline video player.
-->
```

<div align="center">

**🌐 [Try the Live App](https://premier-league-hub-web.onrender.com/)**

</div>
