# FinanceBot

Telegram-bot for personal finance tracking via receipt photos.

## Highlights
- Receipt & bank-screenshot parsing with vision LLMs → strict **JSON validated against JSON Schema**; pluggable provider (Gemini by default, Claude as alternative).
- **FastAPI** backend for the [Mini App](https://github.com/karzhaneuski/financebot-miniapp) with Telegram `initData` **HMAC verification**.
- Docker Compose (Postgres, Redis, Alembic migrations), deploy to **fly.io** (`fly.toml`).

## Features
- 📸 Receipt parsing via vision LLMs (Gemini by default, Claude as alternative)
- 💱 Multi-currency support (PLN, EUR, USD, CZK, BYR)
- 📊 Statistics with charts (weekly / monthly / yearly)
- 💰 Budget tracking with alerts
- ➕ Manual expense entry
- 📤 Excel export

## Stack
Python 3.12 · aiogram 3 · FastAPI · PostgreSQL 16 · Redis 7 · Alembic · Gemini / Claude (vision, structured JSON output) · Docker · fly.io

## Quick start

1. Copy `.env.example` to `.env` and fill in all values
2. Run:
```bash
docker compose up -d
```
3. Open Telegram, find your bot, send /start

## Environment variables
See `.env.example` for all required variables.

## Commands
| Command | Description |
|---------|-------------|
| /start  | Welcome message |
| /stats  | View spending statistics |
| /budget | Manage budgets |
| /add    | Add expense manually |
| /export | Export to Excel |
| /help   | Show help |
