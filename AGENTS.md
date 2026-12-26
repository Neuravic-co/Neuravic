# Neuravic website: guide for agents

Read this first. It describes the whole application. The owner's standing rules are in [CLAUDE.md](CLAUDE.md): ask for a
branch name before creating one, keep commit messages short with no author attribution, do not merge failing checks,
and leave Dependabot pull requests to the owner.

## What it is

The public company website. A visitor reads about Neuravic and sends an enquiry; the team gets it by email (and
optionally Slack) and the visitor gets an acknowledgement. There are no accounts or logins. The internal staff portal is
a separate repository (Neuravic-Portal).

## Parts

| Folder | What it is |
|---|---|
| `nfe/` | Next.js 16 / React 19 website, plus a same-origin proxy to the API. Has its own `package.json` and lockfile |
| `nbe/` | Hono API in TypeScript (Drizzle, zod, `pg`, nodemailer) |
| `database/` | SQL migrations, migration runner, a private local Postgres |
| `test/` | `unit`, `integration`, `email`, `e2e`, `contact-e2e` |
| `security/` | Secret generator and the secret/dependency scan |
| `deployment/` | Dockerfiles, Compose, Kubernetes, Helm |

`nbe`, `database` and `test` are npm workspaces. `nfe` is not: install and check it separately.

`nfe/` uses a Next.js version with breaking changes. Read the guide in `nfe/node_modules/next/dist/docs/` before
changing framework-level code.

## How an enquiry travels

1. `nfe/components/contact-form.tsx` validates (`nfe/lib/validation.ts`) and posts to `/api/v1/leads`.
2. `nfe/app/api/[...path]/route.ts` forwards it (`nfe/lib/api-proxy.ts`), stripping client-supplied forwarding headers and
   adding the proxy secret.
3. `nbe/src/modules/leads/routes.ts`: rate limit (5 per 5 minutes per visitor), zod schema, Turnstile check.
4. `leads/service.ts`: a filled `website` field (honeypot) is accepted and dropped. Duplicates (same email and message on
   the same day) are stored once. Spam (score 5 or more) is stored but sends nothing.
5. In one transaction the lead and its outbox jobs (team email, acknowledgement, Slack) are written.
6. `outbox/dispatcher.ts` delivers with leases and retries. A job older than 23 hours is marked dead. Payloads are cleared
   once a job is sent or dead.

## API

| Route | Purpose |
|---|---|
| `POST /api/v1/leads` | Submit an enquiry (202) |
| `GET /api/v1/health`, `/version` | Status |
| `GET/DELETE /api/v1/dev/mailbox` | Only in development with no mail provider |
| `GET/POST /internal/cron` | Bearer `CRON_SECRET`: drains the outbox, runs maintenance |

Errors are `application/problem+json`. Wiring is in `nbe/src/container.ts`, settings in `nbe/src/config.ts`.

## Database

The code uses three tables (`nbe/src/db/schema.ts`): `leads`, `outbox`, `rate_limits`. `database/migrations/001_init.sql`
also creates tables for users, organisations, projects and approvals that **no current code uses**.
`database/legacy-cleanup.sql` drops them: it deletes data, so never run it unless the owner asks.

The app connects as `neuravic_app` (no DDL). Migrations run as `neuravic_migrator` through `DATABASE_URL_UNPOOLED`.
Schema changes are a new numbered file in `database/migrations/`, statements separated by `-- @@`; never edit an applied
one. Retention: spam leads 90 days, sent jobs 30, dead jobs 90.

## Content

Site text, services, projects and the team are in `nfe/lib/site-content.ts`; legal pages in `nfe/lib/legal-content.ts`.
Styles are in `nfe/app/globals.css`. Fonts load from Adobe Typekit, which the CSP (`nfe/lib/csp.ts`) allows.

## Run and check

```bash
npm install
npm run db:local        # local Postgres on 5433; writes .env if there is none. Leave it running
npm run db:migrate
npm start               # API on http://127.0.0.1:8787
cd nfe && npm install && npm run dev   # website on http://localhost:5173
```

`npm run app` asks for a mode and starts everything.

```bash
npm run typecheck && npm run test:unit      # backend
npm run test:integration                    # needs the API running
cd nfe && npm run lint && npm run typecheck && npm run build
npm run security
```

## Deployment

Website and API deploy separately (`nfe/vercel.json`, `nbe/services/vercel/`). A production build of the API on Vercel
**applies database migrations**. The API picks Resend, then SMTP, for mail. Outside development it refuses enquiries
unless Turnstile is configured.

## Working here

- Follow `.claude/skills/clean-code/`.
- Keep `APP_URL` listed in `ALLOWED_ORIGINS`; both must be HTTPS outside development.
- Never log enquiry contents, addresses or secrets; IP addresses are only stored as keyed hashes.
- `README.md` links to a `docs/` folder that is not in the repository. Trust the code.
