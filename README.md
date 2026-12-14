# TempBox

TempBox is a fast, simple, and privacy focused temporary email service that lets users instantly generate disposable email addresses without creating an account. Users can receive emails in a temporary inbox, view messages in real time, and generate a new address whenever needed. Temporary mailboxes automatically expire, helping keep the service clean and reducing unnecessary data retention.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

## Quick Start

```bash
git clone https://github.com/AsimKhan999/TempBox.git
cd TempBox
docker compose up -d
```

Open **http://localhost** in your browser.

## Local development

1. Install [Node.js](https://nodejs.org/) and [Docker Desktop](https://www.docker.com/products/docker-desktop/).

2. Install dependencies for the root command, backend, and frontend:

   ```bash
   npm install
   npm install --prefix backend
   npm install --prefix frontend

3. Start Docker Desktop, then from the project root start PostgreSQL and Redis:

   ```bash
   docker compose up -d postgres redis
   ```


   ```

4. Run both local development servers together:

   ```bash
   npm run dev
   ```

5. Open the Vite URL printed in the terminal (usually **http://localhost:5173**). The backend runs at **http://localhost:5000**.

The backend applies database migrations on startup. To stop both servers, press **Ctrl+C**; stop the database containers with `docker compose down` when finished.

This starts the app locally but does not make `tempbox.com` receive mail from the internet. External delivery requires a domain with MX records pointing to a publicly reachable SMTP server. For development, send a test email directly to the SMTP container on `localhost:25`; its development override forwards mail to the local backend:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d smtp
```

## Deploy to Railway Free

The Free plan currently includes $5/month in usage credits, allows up to three container services, and serves static Websites at no cost. This setup uses one static Website plus three container services (API, PostgreSQL, and Redis). The database and Redis below are self-hosted containers, not Railway-managed databases; managed databases require a paid plan. Check [Railway pricing](https://railway.com/pricing) before deploying, since plan limits and prices can change and usage may exceed the included credits.

### 1. Create the PostgreSQL service

In your Railway project, add a service from the Docker image `postgres:16-alpine` and name it `Postgres`. Set these variables on that service:

| Variable | Value |
|----------|-------|
| `POSTGRES_USER` | `tempbox` |
| `POSTGRES_PASSWORD` | A strong, unique password using URL-safe characters (for example, a generated hex string) |
| `POSTGRES_DB` | `tempbox` |

Add a Railway volume mounted at `/var/lib/postgresql/data`. Keep the database private; do not enable public networking. The Free plan currently limits volumes to 500 MB. This is a small self-managed database: arrange backups and monitor storage before using it for important data.

### 2. Create the Redis service

Add a service from the Docker image `redis:7-alpine` and name it `Redis`. Do not enable public networking. TempBox uses Redis for request limits and its mailbox cleanup queue; PostgreSQL remains the source of mailbox and message data.

### 3. Deploy the API

Add a service from this GitHub repository and name it `Backend`. In service settings, set the root directory to `/backend`; Railway will build the included Dockerfile. Set these variables on the Backend service:

| Variable | Value |
|----------|-------|
| `NODE_ENV` | `production` |
| `DATABASE_URL` | `postgresql://${{Postgres.POSTGRES_USER}}:${{Postgres.POSTGRES_PASSWORD}}@postgres.railway.internal:5432/${{Postgres.POSTGRES_DB}}` |
| `REDIS_URL` | `redis://redis.railway.internal:6379` |
| `JWT_SECRET` | A long, random secret |
| `MAIL_DOMAIN` | A domain you own (see the email note below) |
| `MAILBOX_TTL_MINUTES` | `20` |

Generate separate random secrets locally with `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"` and paste them into Railway's variable editor. Never commit secrets or put them in the GitHub repository.

Railway supplies `PORT` automatically. Generate a public Railway domain for the Backend service, then verify `https://<backend-domain>/api/health` returns `{"status":"ok"}`. Database migrations run automatically when the API starts.

### 4. Deploy the frontend as a static Website

Create a Railway **Website** from the same GitHub repository. Set the root directory to `/frontend`, the build command to `npm ci && npm run build`, and the output directory to `dist`. Set the Website's `VITE_API_URL` variable to `https://<backend-domain>/api` (replace the placeholder with the Backend's generated public domain) and set its SPA fallback file to `index.html`. The `public/_redirects` file also configures the SPA fallback. Generate the Website's public domain and open it to check the app.

If you change the Backend's public domain, update `VITE_API_URL` and redeploy the Website. Vite embeds this value at build time.

### Receiving real email

The Railway deployment above serves the UI and API, but it does not receive messages from the public email system. To receive real email, you also need a domain you control, its MX record pointed at a publicly reachable SMTP receiver, and that receiver configured with the same `MAIL_DOMAIN` and the Backend's public URL as `BACKEND_URL`. Run the SMTP receiver on an external host that supports inbound TCP port 25; Railway is not suitable for this SMTP listener. Without that DNS and SMTP setup, the app can create mailboxes but they will not receive external messages.

On Railway Free, the API can sleep after inactivity, so its first request may be delayed. The $5 monthly credit is shared across the container services; monitor usage and storage in Railway, and do not assume production-grade availability or backups from this free setup.


## Services

| Service | Description |
|---------|-------------|
| Frontend | React UI served via Nginx |
| Backend | Express API server |
| SMTP | Receives incoming emails |
| PostgreSQL | Database |
| Redis | Caching and rate limiting |
| Nginx | Reverse proxy |

## Stopping

```bash
docker compose down
```

To also remove stored data:

```bash
docker compose down -v
```
