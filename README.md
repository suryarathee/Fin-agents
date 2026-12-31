# Fin-agents

An interactive financial market dashboard with stock search, historical charts, market sentiment, global market clocks, and an AI-agent chat interface.

**Live demo:** https://fin-agents-navy.vercel.app/

The AI task manager is maintained in the separate [Deploy-agents](https://github.com/suryarathee/Deploy-agents) repository. This repository provides the Django API and React dashboard used to submit tasks and display their results.

## Features

- Symbol search and OHLC stock charts
- Yahoo Finance-backed historical market data
- Market sentiment treemap for major companies
- Live market status clocks for NYSE, NSE, LSE, and TSE
- Asynchronous chat with the financial agent task manager
- Responsive React interface

## Architecture

```text
Browser
  |
  | HTTP
  v
React / Vite frontend
  |
  | REST API
  v
Django REST backend
  |
  +--> Yahoo Finance / yfinance
  |
  `--> External Deploy-agents task manager
```

The Django backend exposes the API under `/api/`. For chat requests, it forwards tasks to the external task manager configured in `server/api/views.py`.

## Technology Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, Lightweight Charts, Recharts
- **Backend:** Python, Django 5, Django REST Framework
- **Market data:** yfinance and Yahoo Finance endpoints
- **Data:** SQLite for development
- **Deployment:** Docker, Docker Compose, Gunicorn

## Repository Structure

```text
frontend/                 React and TypeScript dashboard
  src/
    components/           Chart, sentiment, market clock, and UI components
server/                   Django application
  api/                    Chat and stock API endpoints
  backend/                Django project settings and URLs
  stocks/                 Stock and market sentiment endpoints
  agents.py               Google ADK agent definitions
docker-compose.yml        Local backend and frontend services
```

## Prerequisites

- Python 3.13 recommended
- Node.js 20 or newer
- npm
- Docker and Docker Compose for containerized development

## Local Development

### 1. Start the backend

```bash
cd server
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The API will be available at `http://localhost:8000`.

### 2. Start the frontend

In a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`.

The frontend is configured with `VITE_API_URL` in `frontend/.env`. For local development, use:

```dotenv
VITE_API_URL=http://127.0.0.1:8000
VITE_FINNHUB_API_KEY=your_finnhub_key
```

Only variables prefixed with `VITE_` are exposed to the browser. Never place credentials that should remain private in the frontend environment.

## Docker

Build and start both services:

```bash
docker compose up --build
```

The backend is mapped to `http://localhost:8000`. The frontend is configured by Vite on port `5173`; after startup, open `http://localhost:5173`.

## API Endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health/` | Backend health check |
| `GET` | `/api/search/?q=Apple` | Search for stock symbols |
| `GET` | `/api/stock/?symbol=AAPL&interval=1d` | Daily or intraday stock data |
| `GET` | `/api/stock-history/?symbol=AAPL&resolution=1` | Cached OHLC candle history |
| `GET` | `/api/market-sentiment/` | Market sentiment treemap data |
| `POST` | `/api/chat/` | Start an asynchronous agent chat task |
| `GET` | `/api/chat/status/<task_id>/` | Poll an agent chat task |

The chat API accepts JSON in the following shape:

```json
{
  "message": "Analyze AAPL",
  "session_id": "optional-session-id",
  "user_id": "optional-user-id"
}
```

## Deployment

The frontend and Django backend can be deployed separately. Set the frontend's `VITE_API_URL` to the public backend URL at build time. The backend's task manager target is currently configured by `FASTAPI_URL` in `server/api/views.py`.

See [Deploy-agents](https://github.com/suryarathee/Deploy-agents) for the agent runtime and model deployment components.

## Contributing

Issues and pull requests are welcome. Please keep API changes synchronized with the React integration and include focused tests when adding backend behavior.

## License

Licensed under the [Apache License 2.0](LICENSE).

