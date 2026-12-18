# FinSight AI Platform

FinSight AI is a multi-service personal finance platform that combines transaction management, financial analytics, predictive insights, and an AI assistant.

## Architecture

| Service | Stack | Default port | Directory |
| --- | --- | ---: | --- |
| Web application | React 19, TypeScript, Vite, Tailwind CSS, Zustand, Recharts | 5173 | `frontend/` |
| API | Node.js 22+, Express, TypeScript, Prisma | 5000 | `server/` |
| AI service | Python 3.12+, FastAPI, Pandas, scikit-learn | 8000 | `ai/` |
| Database | PostgreSQL | 5432 | External/local |
| Cache | Redis (optional) | 6379 | External/local |

The browser application communicates with the Express API. The API uses PostgreSQL through Prisma and can call the Python service for classification, prediction, insights, and natural-language queries. Redis is optional; the API is designed to continue when the cache is unavailable.

## Prerequisites

- Node.js 22 or later and npm
- Python 3.12 or later
- PostgreSQL 15 or later
- Redis (optional)

## Local setup

### 1. Configure PostgreSQL

Create a database:

```sql
CREATE DATABASE finsight_db;
```

### 2. Start the API

```bash
cd server
cp .env.example .env
```

Update `.env` with your PostgreSQL credentials and strong, unique application secrets. Then run:

```bash
npm install
npx prisma generate
npx prisma db push
npm run dev
```

The API listens on `http://localhost:5000` by default. Check `http://localhost:5000/health` for its health response. Set `PORT` in `.env` to override the port.

### 3. Start the AI service

In a separate terminal:

```bash
cd ai
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install and launch:

```bash
pip install -r requirements.txt
cp .env.example .env
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

Set `GEMINI_API_KEY` in `ai/.env` only when using Gemini-backed functionality. The AI service root endpoint is available at `http://localhost:8000/`.

### 4. Start the frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite serves the app at `http://localhost:5173` by default.

## Useful commands

| Area | Command | Purpose |
| --- | --- | --- |
| API | `npm run dev` | Start the Express development server |
| API | `npm start` | Start the API with ts-node |
| API | `npm test` | Run Jest tests |
| API | `npm run db:migrate` | Run Prisma migrations |
| API | `npm run db:seed` | Seed the database |
| Frontend | `npm run dev` | Start Vite |
| Frontend | `npm run build` | Type-check and build production assets |

## Environment variables

Keep credentials in local environment files; never commit real `.env` files or API keys. The repository includes `.env.example` templates:

- `server/.env.example`: API port, PostgreSQL URL, optional Redis URL, JWT secrets, and AI service URL.
- `ai/.env.example`: AI service port and optional Gemini API key.

Use long, unique secrets outside local development. Do not expose server-side secrets in frontend variables.

## API health checks

- Express API: `GET /health`
- AI service: `GET /`

The AI service currently exposes transaction classification, batch classification, spending prediction, financial insights, and chat endpoints. See the FastAPI docs at `http://localhost:8000/docs` while the service is running.

## Tests and production readiness

Run the API tests with `cd server && npm test`. Type-check and build the frontend with `cd frontend && npm run build`. The current frontend `lint` script invokes ESLint, but ESLint is not declared in the frontend package dependencies yet; configure that dependency before relying on the lint command.

Before deploying, configure an explicit frontend origin in the API CORS settings, use managed PostgreSQL and Redis where appropriate, provision strong secrets, and configure HTTPS and service URLs for the deployment environment. Do not use wildcard CORS or development credentials in production.

## Repository layout

```text
.
├── ai/          # FastAPI classification, prediction, and LLM services
├── frontend/    # React + TypeScript web application
├── postman/     # API specification
└── server/      # Express API, Prisma schema, and tests
```
