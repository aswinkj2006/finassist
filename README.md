<p align="center">
  <img src="assets/readme/hero.svg" alt="FinAssist — Mobile-First Personal Finance PWA &amp; AI Coach" width="100%" />
</p>

<p align="center">
  <strong>Mobile-first personal finance PWA with multi-account tracking, budgets, subscriptions, investments, and a Gemini AI coach.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-19%20PWA-61DAFB?logo=react&logoColor=black" alt="React 19 PWA" />
  <a href="https://finassist429.vercel.app/"><img src="https://img.shields.io/badge/Live-Vercel-000000?logo=vercel" alt="Live on Vercel" /></a>
  <img src="https://img.shields.io/github/last-commit/aswinkj2006/finassist" alt="Last Commit" />
</p>

---

## Overview

**FinAssist** is a full-stack Progressive Web Application built for personal finance tracking. It combines a FastAPI backend (14 modular REST routers supporting SQLite locally or Supabase PostgreSQL in production) with a React 19 + Vite PWA frontend featuring offline sync, Recharts analytics, and a Google Gemini conversational financial assistant.

> **Live App:** [finassist429.vercel.app](https://finassist429.vercel.app/)

## Screenshots / Preview

<!-- TODO: add screenshots of the Dashboard, Budgets, and AI Chat Assistant views -->

## Features

- **Mobile-First PWA**: Installable via `vite-plugin-pwa` with offline transaction queueing (`frontend/src/utils/offlineSync.js`).
- **Accounts & Net Worth**: Track Cash, Bank Accounts, Credit Cards, and Wallets with balance reconciliation.
- **Categories, Budgets & Goals**: Custom category grids, monthly envelope limits, and savings goals (`routers/budgets.py`, `routers/goals.py`).
- **Subscriptions & Recurring Bills**: Automated recurring schedule tracking (`routers/recurring.py`, `routers/subscriptions.py`).
- **Investments & Debts Ledger**: Track investments and IOU debts (`routers/investments.py`, `routers/debts.py`).
- **AI Financial Coach**: Gemini-powered conversational assistant (`routers/chat.py`) with model fallback and contextual financial guidance.
- **Reports & Statements**: Visual Recharts breakdowns and exportable transaction views (`ReportsView.jsx`).

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 8, `vite-plugin-pwa`, React Router 7, Recharts, Lucide React, Axios |
| Backend | Python 3.10+, FastAPI, Uvicorn, SQLAlchemy, Pydantic, `bcrypt` |
| Database | SQLite (local) / PostgreSQL via `psycopg2-binary` (Supabase) |
| AI & Deployment | `google-genai` (Gemini), Vercel monorepo (`api/index.py` + `vercel.json`) |

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+ and npm
- Optional: `GEMINI_API_KEY` and `DATABASE_URL` (defaults to local SQLite)

### Local Development

```bash
git clone https://github.com/aswinkj2006/finassist.git
cd finassist

# 1. Backend
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8088
```

In a second terminal, start the frontend:

```bash
cd frontend
cp .env.example .env
npm install
npm run dev
```

## Project Structure

```text
├── api/                 # Vercel serverless FastAPI entrypoint (api/index.py)
├── assets/readme/       # README hero SVG
├── backend/
│   ├── app/
│   │   ├── routers/     # 14 modular FastAPI routers (auth, accounts, budgets, chat, etc.)
│   │   ├── crud.py      # Database operations
│   │   ├── models.py    # SQLAlchemy ORM models
│   │   └── main.py      # FastAPI app & CORS middleware
│   └── requirements.txt
├── frontend/
│   ├── src/components/  # Dashboard, Accounts, Budgets, Chat, Reports, Subscriptions
│   ├── src/api/         # Axios client
│   └── package.json
└── vercel.json          # Monorepo Vercel routing config
```

## Contributing

Issues and pull requests are welcome.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
