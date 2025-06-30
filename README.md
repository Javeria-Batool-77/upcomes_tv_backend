# Upcomes TV — Backend

REST API for **Upcomes TV**, an IPTV streaming app built as my final year project. It handles accounts, subscriptions and payments, and serves live channels, movies and series pulled from an Xtream IPTV provider. The Flutter client lives in [upcomes_tv_app](https://github.com/Javeria-Batool-77/upcomes_tv_app).

## Features

- **Authentication** — registration with email verification, login with JWT access and refresh tokens, password reset by email.
- **Subscriptions and payments** — subscription packages, Stripe checkout sessions, webhook handling, plan updates and cancellation.
- **Content** — categories, live channels, movies and series synced from the Xtream API.
- **Search** with filters and search history.
- **Favourites**, **continue watching** and **watch history** per user.
- **Recommendations** based on content similarity.
- **Profile** management.

## Tech stack

Python, FastAPI, MongoDB (Motor), JWT, Stripe, httpx, Gmail SMTP.

## Setup

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # MongoDB, Xtream provider and Gmail settings
cp app/config.example.py app/config.py   # JWT secret and Stripe keys
uvicorn main:app --reload
```

The API runs on `http://localhost:8000` and serves interactive docs at `/docs`.

`.env` and `app/config.py` hold secrets and are gitignored — never commit them.

## Project structure

```
main.py            FastAPI app and router registration
app/
  db.py            MongoDB connection
  models/          Data models
  routes/          API endpoints
  utils/           Security, email, Xtream client and content sync
```
