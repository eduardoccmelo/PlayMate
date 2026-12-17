# Deploying PlayMate Sports on an AWS EC2 instance

One instance, Docker Compose, three containers: PostgreSQL, the FastAPI
backend, and nginx serving the built frontend and proxying `/api/*` to the
backend. Nothing but nginx is reachable from outside the Docker network.

```text
internet ──:80──> frontend (nginx) ──/api/*──> backend:8000 ──> db:5432
```

## 1. Instance

- Ubuntu 24.04 LTS, `t3.small` or larger (the Node 22 build step needs ~1 GB free RAM; on a `t3.micro` add 1 GB of swap first).
- Security group inbound: **80** (and **443** once TLS is added) from anywhere, **22** from your IP only. Do not open 5432 or 8000.
- Install Docker Engine + Compose plugin from Docker's repository (the Ubuntu `docker.io` package ships an old Compose):

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER" && newgrp docker
docker compose version   # needs >= 2.20
```

## 2. First deploy

```bash
git clone https://github.com/eduardoccmelo/PlayMate.git
cd PlayMate
cp .env.example .env
# set POSTGRES_PASSWORD (openssl rand -base64 32); keep PLAYUP_ENVIRONMENT=production
nano .env

docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
docker compose ps           # all three "healthy"
curl -s http://localhost/api/health   # {"status":"ok","database":"ok"}
```

The backend runs `alembic upgrade head` on every start, so the schema is
created on the first boot and upgraded on later ones. The database lives in
the `playup-db` named volume and survives `down`/`up`.

The health check performs `SELECT 1` against PostgreSQL. A container or
deployment is therefore unhealthy when its API process is alive but its
database connection is not.

The frontend is built by Vite, so its `VITE_*` variables are build-time
inputs. GitHub repository variables `VITE_DATA_SOURCE` and `VITE_DEMO_SEED`
are written into the deployment `.env` and forwarded as Docker build args.
When `VITE_DATA_SOURCE` is unset the workflow still builds `browser` (the
localStorage prototype). Set it to `api` to serve groups and games from
PostgreSQL; the workflow then refuses to deploy unless every `SMTP_*` secret
is present, because production sign-in depends on emailed access codes.

## 2.1 SMTP for production sign-in

Production sign-in codes are sent through [SMTP2GO](https://www.smtp2go.com):

1. In SMTP2GO, add and verify the sending domain under **Sending > Verified
   Senders** (publish the DNS records it shows, so SPF and DKIM pass).
2. Create an SMTP user under **Sending > SMTP Users**. Use a long password
   without `$` or quotes: Compose interpolates `.env` values.
3. Set GitHub repository secrets:

   | Secret | Value |
   | --- | --- |
   | `SMTP_HOST` | `mail.smtp2go.com` |
   | `SMTP_PORT` | `2525` (SMTP2GO's default; `587` also works) |
   | `SMTP_USERNAME` | the SMTP user's username |
   | `SMTP_PASSWORD` | the SMTP user's password |
   | `SMTP_FROM_EMAIL` | e.g. `PlayMate Sports <no-reply@your-domain>`, on the verified domain |

The workflow writes them to the instance's `.env` as `PLAYUP_SMTP_*`, and
`docker-compose.yml` passes them to the backend container. Both ports use
STARTTLS, and outbound 2525/587 is open from EC2 (only port 25 is throttled).
When `VITE_DATA_SOURCE=api`, the deploy fails if a secret is missing, and
after start-up it checks that the backend itself sees the SMTP settings. The
backend also logs a warning at start-up in production when SMTP is missing.

The production API refuses `POST /api/v1/auth/start` with HTTP 503 when SMTP
is absent, rather than claiming a code was sent. Development continues to
return the code in the API response for local testing.

**Do not load `db/seed.sql` in production.** It creates demo users and groups
with placeholder credentials.

## 3. Updating

```bash
git pull
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
docker image prune -f
```

Compose only recreates containers whose image or config changed. The
backend re-runs migrations on start.

## 4. Operating

| Task | Command |
|---|---|
| Logs | `docker compose logs -f backend` |
| Backup | `docker compose exec -T db pg_dump -U playup -Fc playup > playup-$(date +%F).dump` |
| Restore | `docker compose exec -T db pg_restore -U playup -d playup --clean < playup.dump` |
| psql | `docker compose exec db psql -U playup -d playup` |
| Stop | `docker compose -f docker-compose.yml -f docker-compose.prod.yml down` |

Container logs rotate at 10 MB x 3 files (set in `docker-compose.prod.yml`).
Put the backup command in cron and copy the dump off the instance (S3 via
`aws s3 cp`); a named volume on one EBS disk is not a backup.

## 5. Things to know before real users

- **Sign-in needs working SMTP.** In production the access code is only
  emailed (see 2.1); the API never returns it and the log records only that
  a code was issued. If delivery fails, sign-in returns 503 and the backend
  log says why (`docker compose logs backend | grep "Access code email"`,
  for example a refused connection or `SMTPAuthenticationError: 535`). Ports
  465, 8465 and 443 use implicit TLS; other ports use STARTTLS. Do **not**
  work around a mail problem with `PLAYUP_ENVIRONMENT=development` on a
  public host: that returns the code to whoever asks, so anyone could sign in
  as any email.
- **No TLS.** Put Caddy or an Application Load Balancer with an ACM
  certificate in front of port 80, then set `WEB_PORT=8080` (or bind to
  `127.0.0.1:8080`) so nginx is only reachable through the proxy.
- **Rate limits.** nginx allows `/api/v1/auth/*`, `/api/v1/groups/join` and
  `/api/v1/games/join` 10 requests per minute per client IP (burst 10), then
  answers 429. The backend also refuses a second code for the same email
  within `PLAYUP_ACCESS_CODE_RESEND_SECONDS` (60). Behind a load balancer,
  configure nginx `real_ip` first, or every client shares the balancer's IP
  and its limit.
- **The frontend uses the API only in `api` mode.** With the default
  `browser` build the deployed site is the localStorage prototype plus a
  working API at `/api/v1/*`. In `api` mode, team balancing, skill voting
  and single-game codes are disabled until they are stored on the server.
- **Single instance only.** Migrations run inside the backend container's
  start command; with more than one backend replica, run them once
  separately and drop them from the `CMD`.
