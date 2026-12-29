# GeMVerify AI — Deployment Guide

## 1. Environment Variables (`server/.env`)
Copy `server/.env.example` to `server/.env` and configure strong production values before starting:

- `DATABASE_URL`: PostgreSQL connection string (in Docker, automatically wired to the `postgres` service).
- `USE_EMBEDDED_POSTGRES`: Set `"false"` in production/Docker when using an external PostgreSQL instance; `"true"` only for zero-dependency local Windows/macOS development.
- `JWT_SECRET`: Required strong random secret (minimum 32 characters). Never commit real secrets.
- `GEMINI_API_KEY` / `OPENAI_API_KEY`: Optional LLM keys for live AI document and compliance analysis. If omitted, the platform runs transparently in `FALLBACK_MODE`.
- `CORS_ORIGIN`: Allowed frontend origin URL.

---

## 2. Docker Compose Deployment (Recommended for Production)

From the repository root:

```bash
docker compose up -d --build
```

Services started:
- **PostgreSQL 17** (`postgres:5432`) with persistent `gemverify_pgdata` volume
- **GeMVerify API** (`server:4000`) — runs `prisma db push` and seeds initial roles/accounts if empty
- **Nginx + React Client** (`client:8080`) — serves built static SPA and reverse-proxies `/api/*` to `server:4000`

Open `http://localhost:8080` after containers become healthy.

---

## 3. Manual Production Build (Without Docker)

```bash
npm install
npm --prefix server install
npm --prefix client install

npm --prefix server run db:generate
npm --prefix server run db:push
npm --prefix server run db:seed

npm run build
npm --prefix server run start
```
Serve `client/dist/` behind Nginx, Caddy, or a CDN pointing `/api` to port `4000`.
