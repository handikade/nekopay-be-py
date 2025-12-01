# Nekopay FastAPI backend

Minimal FastAPI scaffold with environment-driven settings.

## Setup
- Create/activate a virtualenv: `python -m venv .venv && .\.venv\Scripts\activate`
- Install deps: `pip install -r requirements.txt`
- Copy env template: `cp .env.example .env` (or use PowerShell `Copy-Item .env.example .env`) and adjust values.

## Run
- Start dev server: `uvicorn app.main:app --reload`
- Visit `http://127.0.0.1:8000/` for a welcome message.
- Health check at `http://127.0.0.1:8000/health`.
