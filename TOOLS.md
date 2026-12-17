# TOOLS.md

One file that explains the tools I actually use: the **packages** in my projects, and the **MCP servers** I connect to my AI assistant.

- The package list was checked against the real manifests in my projects on 2026-12-17
  (`requirements.txt`, `package.json`), not copied from a generic list.
- Every package below is something I already use somewhere, so every "why" answers a real problem.

**Projects referenced:**

| Short | Project |
|---|---|
| SS | SkillStream |
| NB | NaijaBay |
| EA | EmploymentApplication |
| OG | ogslsc-recruitment-portal |

---

## Part 1: Packages

### 1.1 Python / Django backend

| Package | What it does | Why use it | Used in |
|---|---|---|---|
| **Django** | Full web framework: models, URLs, views, admin, auth, migrations. | Gives the whole backend structure so you write business logic, not plumbing. | SS, NB, EA |
| **Django REST Framework (DRF)** | Turns Django models into JSON APIs with serializers, permissions and throttling. | The React frontends need JSON, not HTML pages. | SS, NB |
| **django-allauth** | Registration, email verification, password reset, social login. | Authentication has too many edge cases; don't invent your own. | SS, NB |
| **drf-auth-kit** | Glues allauth to DRF and handles the JWT auth flows. | Frontend logs in with cookies while the backend keeps allauth's rules. | SS, NB |
| **djangorestframework-simplejwt** (Simple JWT) | Creates and refreshes JSON Web Tokens. | Short-lived access token + longer refresh token = safer sessions. | SS, NB |
| **django-filter** | Filters querysets from URL query parameters. | Makes `/products/?category=music` work without hand-written filters. | SS, NB |
| **drf-spectacular** (+ sidecar) | Generates an OpenAPI schema and Swagger/ReDoc docs. | Every endpoint is documented automatically; clients can be generated from it. | SS, NB |
| **django-cors-headers** | Sends `Access-Control-Allow-*` headers. | Required when frontend and API live on different domains (e.g. Vercel + Render). | SS, NB |
| **django-unfold** | Modern skin and widgets for the Django admin. | Makes the admin usable for staff instead of looking like 2005. | SS, NB, EA |
| **python-decouple** | Reads settings from `.env` files and environment variables. | Keeps secrets and per-machine config out of the code. | SS, NB, EA |
| **django-formtools** | Helpers for multi-step form wizards. | Build guided multi-page forms without managing session state yourself. | EA |
| **django-axes** | Tracks failed logins and locks out attackers. | Stops brute-force attacks on admin and login pages. | NB |
| **django-phonenumber-field + phonenumbers** | Phone number validation and formatting. | Accepts international numbers correctly instead of regex guessing. | NB, EA |
| **PyOTP** | Generates and verifies one-time passwords (TOTP). | Adds two-factor authentication. | NB |
| **structlog** | Structured, context-rich logging. | Logs you can search and parse instead of free text. | SS, NB |
| **whitenoise** | Serves static files straight from Django. | Simple deployments without a separate static file server. | SS, NB, EA |
| **dj-database-url** | Parses `DATABASE_URL` into Django settings. | The same code works with local Postgres and cloud providers. | SS, NB, EA |
| **gunicorn** | Production WSGI application server. | Runs many workers so one slow request doesn't block all users. | SS, NB, EA |

### 1.2 Background jobs, queues and real-time

| Package | What it does | Why use it | Used in |
|---|---|---|---|
| **Celery** | Runs Python functions in the background via a queue. | Email, thumbnails and payment repair must not make the user wait. | SS, NB |
| **django-celery-beat** | Stores the periodic task schedule in the database. | Scheduled jobs can be edited in the admin without a deploy. | SS |
| **django-celery-results** | Stores each task's result and status in Postgres. | You can see succeeded/failed and retry from the admin. | SS |
| **Flower** | Web dashboard for Celery workers and queues. | When a job disappears, this is where you look first. | SS |
| **Redis** | In-memory store used as queue, cache and channel layer. | Very fast; takes load off Postgres. | SS, NB |
| **django-redis** | Django cache backend on Redis. | Cache expensive queries. | SS, NB |
| **Django Channels** | Adds WebSocket support to Django. | Chat and live notifications need a persistent two-way connection. | SS, NB |
| **channels_redis** | Redis-backed channel layer. | Lets multiple app servers broadcast to the same chat room. | SS, NB |
| **Daphne** | ASGI server that handles HTTP and WebSockets. | One process serves the API and the chat sockets. | SS, NB |

### 1.3 Database, files and media

| Package | What it does | Why use it | Used in |
|---|---|---|---|
| **PostgreSQL** | The main relational database. | Transactions and constraints you can trust with money and permissions. | SS, NB, EA |
| **psycopg 3** (`psycopg[binary]`) / **psycopg2-binary** | Python driver for PostgreSQL. | The bridge between Django and Postgres. | SS, EA / NB |
| **Pillow** | Image processing (resize, crop, convert). | Avatars and thumbnails must be generated and compressed. | SS, NB, EA |
| **django-resized** | Resizes images on save. | Saves disk space and bandwidth automatically. | SS |
| **Cloudinary + django-cloudinary-storage** | Cloud media storage, CDN and transforms. | Don't serve user media from your app server. | SS, NB, EA |
| **boto3** | AWS SDK for Python (S3). | Presigned uploads let the browser upload directly to S3. | SS, NB, EA |
| **django-storages** | Storage backends for S3, Azure, GCS. | Same Django code, different cloud provider. | SS, EA |
| **imageio-ffmpeg** | Bundles ffmpeg for Python. | Process and convert video without installing ffmpeg by hand. | SS |

### 1.4 Frontend / React

| Package | What it does | Why use it | Used in |
|---|---|---|---|
| **React + React DOM** | Component-based UI library. | Reusable pieces keep a large app manageable. | SS, NB, OG |
| **Vite** | Dev server and production bundler. | Instant hot reload and fast builds. | SS, NB |
| **@vitejs/plugin-react** | React support (Fast Refresh) inside Vite. | Edits show up without a full page reload. | SS, NB |
| **React Router** (`react-router-dom`) | Client-side routing and route guards. | `/login`, `/dashboard`, protected routes. | SS, NB |
| **Redux Toolkit** | Global state with less boilerplate. | User/session state shared by every page. | SS, NB |
| **react-redux** | Connects React components to the Redux store. | Components read and dispatch store actions. | SS, NB |
| **redux-persist** (+ redux-persist-expire) | Saves parts of Redux to browser storage. | Keeps small UI preferences across reloads (never store tokens there). | SS, NB |
| **TanStack Query** | Server-data caching, refetching, invalidation. | Avoids hand-written loading/error/refetch logic for every API call. | SS, NB |
| **axios** | HTTP client for the browser. | One interceptor handles cookies, base URL and token refresh globally. | SS, NB |
| **Tailwind CSS** (+ `@tailwindcss/vite`, `@tailwindcss/cli`, `@tailwindcss/postcss`) | Utility-first CSS framework. | Consistent design without writing hundreds of custom class names. | SS, NB, OG, EA |
| **React Hook Form** | Form state and validation with few re-renders. | Forms are where most UI bugs live; this tames them. | SS, NB |
| **React Icons** | Thousands of icons as React components. | No image files, consistent sizing. | SS, NB |
| **GSAP + @gsap/react** | Timeline-based animation. | Smooth, controlled motion for landing pages. | SS |
| **Lenis** | Smooth scrolling. | Gives a polished feel to long pages. | SS |
| **@sentry/react** | Frontend error and performance reporting. | You cannot fix browser errors you never see. | SS, NB |
| **ESLint** (+ react-hooks, react-refresh) | Catches bad patterns before they ship. | Prevents hook mistakes and broken Fast Refresh exports. | SS, NB, OG |
| **Vitest + Testing Library** | Fast frontend unit testing. | Test components without a real browser. | NB |

### 1.5 Next.js stack (OG)

| Package | What it does | Why use it | Used in |
|---|---|---|---|
| **Next.js** | React framework with routing, server rendering and API routes. | One framework for the portal's frontend and server code. | OG |
| **next-auth** | Authentication for Next.js. | Handles sessions and login providers. | OG |
| **Prisma + @prisma/client** | Type-safe ORM and migrations. | Database schema and queries in TypeScript. | OG |
| **@supabase/supabase-js** | Client for Supabase database and storage. | Managed Postgres and storage without running servers. | OG |
| **@upstash/redis + @upstash/ratelimit** | Serverless Redis and rate limiting. | Stops abuse of public form endpoints. | OG |
| **bcryptjs** | Password hashing. | Never store raw passwords. | OG |
| **exceljs** | Create and read Excel files. | Export applicant data to spreadsheets. | OG |
| **pdf-lib** | Create and modify PDFs. | Generate filled PDF documents. | OG |
| **Resend** | Transactional email API. | Verification and notification emails. | OG |
| **zod** | Schema validation. | Validate input once and reuse the inferred types. | OG |
| **TypeScript + tsx** | Typed JavaScript and a TS script runner. | Fewer runtime bugs; run scripts directly. | OG |

### 1.6 Monitoring, payments and AI

| Package | What it does | Why use it | Used in |
|---|---|---|---|
| **Sentry** (`sentry-sdk`) | Error and performance monitoring. | Know about failures before users complain. | SS, NB |
| **Stripe** | Payments SDK. | Secure checkout without handling card data yourself. | SS |
| **OpenAI SDK** | Client for AI models. | Powers the AI features (SkillStream's `ai` app). | SS |

**Rule of thumb:** start with the smallest package that solves the problem. Every extra dependency is code you must patch, monitor and understand.

---

## Part 2: MCP servers

### What is MCP?

**MCP = Model Context Protocol** — a standard "cable" between an AI assistant and outside tools.

```
[ Your AI ] ==== MCP ==== [ MCP Server ] ==== [ GitHub / DB / Docker / Cloud ... ]
  OpenCode,                 small local or        the real system
  Claude Code               remote program
```

- Installing an MCP server = giving your assistant a new ability (open PRs, query your database, deploy a container).
- Servers run **locally (stdio)** on your machine or **remotely (HTTP)** hosted by the vendor.
- **Why use it:** without MCP the assistant only sees what you paste in. With MCP it can read your repos, run real queries, check CI failures and look up current library docs by itself.
- MCP servers are **not sandboxes** — they inherit the permissions of the credentials you give them.

### Start with a minimal stack

Keep it to 3–5 servers you use daily. Too many tools fill the context window and make tool selection worse.

| Priority | Server | Why |
|---|---|---|
| 1 | **Context7** | Up-to-date library docs (~985 tokens, 2 tools) |
| 2 | **GitHub MCP** | Repos, issues, PRs, Actions. Filter toolsets — the default 46 tools cost ~11k tokens |
| 3 | **Playwright MCP** | Only if the agent must test in a real browser |
| 4 | **Database server** (Toolbox / Supabase / DBHub) | Only if you touch a DB weekly |
| 5 | **Deploy server** (Docker / Kubernetes / cloud) | Only when you actually deploy |

Skip the Filesystem, Git, Fetch and Sequential Thinking reference servers in agents that already have file and shell tools built in.

### MCP servers for building code

| Server | What you get | Why / notes |
|---|---|---|
| **GitHub MCP** (official) | Repos, issues, PRs, code search, Actions, security alerts | First DevOps integration for almost every team. Remote OAuth at `https://api.githubcopilot.com/mcp/` or Docker with a personal access token. The old npm `server-github` is deprecated |
| **Context7** (Upstash) | Current, version-specific library docs | Stops the agent writing code against an API that changed two versions ago. `npx ctx7 setup` or remote `https://mcp.context7.com/mcp` |
| **Serena** | Symbol-level code navigation and edits via language servers | Large codebases and semantic refactors |
| **Playwright MCP** (Microsoft) | Drives a real browser (navigate, click, type, snapshot) | End-to-end testing of your own web app. Pin the version in CI; `browser_run_code_unsafe` is RCE-equivalent |
| **Chrome DevTools MCP** (Google) | Performance traces, console and network debugging | "Why is this page slow or broken?" Use `--slim` to cut 30 tools to 3 |
| **Figma MCP** | Designs, components, design tokens | Design → code handoff |
| **Firecrawl MCP** | Web scraping returning clean markdown | Research and content pipelines |

### MCP servers for databases

| Server | What you get | Why / notes |
|---|---|---|
| **MCP Toolbox for Databases** (Google) | Postgres, MySQL, SQL Server, SQLite in one server | Most recommended general DB server. `--prebuilt=postgres/data` keeps it to 8 tools |
| **Supabase MCP** | Tables, SQL, config, logs for a Supabase project | For Supabase users. Connect to a **dev** project, `read_only=true` |
| **DBHub** (Bytebase) | Many databases with read-only mode and query timeouts | Lightweight alternative when not on Supabase |

### MCP servers for DevOps, CI/CD and deployment

| Server | What you get | Why / notes |
|---|---|---|
| **Docker MCP Catalog / Toolkit** | 300+ verified servers, image search, vulnerability reports | Container workflows through Docker Desktop |
| **Kubernetes MCP** | Pods, deployments, logs, events, Helm | Incident diagnosis: "which pods are CrashLoopBackOff and why?" |
| **Terraform MCP** (HashiCorp) | Provider/module lookup, workspace management | Infrastructure as code |
| **ArgoCD / Helm MCP** | Sync status, diffs, rollback / chart management | GitOps deployments |
| **CircleCI / Buildkite MCP** | Diagnose failed builds, flaky tests, rerun pipelines | CI debugging |
| **Sentry MCP** | Production errors, issues, traces, logs | Error triage straight from chat |
| **Grafana MCP** | Dashboards, metrics, alerts | Observability queries |

**Practice note:** keep the agent in a **read-CI** role. Let it explain failures; a human commits and pushes the fix.

### Cloud provider MCP servers

| Provider | Server | How it runs |
|---|---|---|
| **AWS** | AWS MCP Server (Agent Toolkit) | Hosted by AWS, your IAM credentials, CloudTrail logging. Start with restrictive IAM policies |
| **Azure** | Azure MCP Server 2.0 | Local: `npx -y @azure/mcp@latest server start`, Entra ID sign-in. Read-only option is off by default |
| **Google Cloud** | Remote MCP per product (GKE, Cloud Run, BigQuery, ...) | Hosted by Google, governed by IAM |
| **Cloudflare** | Cloudflare MCP | Hosted, OAuth. Workers, R2, DNS |

### How to install and make it work

**OpenCode** reads MCP servers from `opencode.json` (global or project-level):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "context7": {
      "type": "local",
      "command": ["npx", "-y", "@upstash/context7-mcp", "--api-key", "YOUR_API_KEY"],
      "enabled": true
    },
    "github": {
      "type": "local",
      "command": ["docker", "run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "ghcr.io/github/github-mcp-server"],
      "environment": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "{env:GITHUB_PERSONAL_ACCESS_TOKEN}"
      },
      "enabled": true
    }
  }
}
```

Restart OpenCode fully after editing the config.

**Claude Code:**

```bash
# Context7
claude mcp add --scope user context7 -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY

# GitHub (official Docker image)
claude mcp add --scope user github -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN ghcr.io/github/github-mcp-server

# Playwright
claude mcp add playwright -- npx @playwright/mcp@latest

# Postgres (read-only role!)
claude mcp add postgres -e POSTGRES_HOST=localhost -e POSTGRES_DATABASE=app \
  -e POSTGRES_USER=agent_ro -e POSTGRES_PASSWORD=change-me \
  -- npx -y @toolbox-sdk/server --prebuilt=postgres/data --stdio
```

Check with `/mcp` inside Claude Code, then restart the session.

**Windows gotcha:** if `npx` fails with "running scripts is disabled on this system", use `npx.cmd` and `npm.cmd`:

```powershell
npx.cmd -y @upstash/context7-mcp
```

**Useful CLI tools to install with winget:**

```powershell
winget install --id Git.Git -e
winget install --id GitHub.cli -e
winget install --id jdx.mise -e
winget install --id BurntSushi.ripgrep.MSVC -e
winget install --id jqlang.jq -e
```

### Security rules (read this)

1. **Read-only by default.** Read-only DB roles, `read_only=true`, `--read-only` flags.
2. **Dev, not prod.** Connect to development data unless the task truly needs production.
3. **Least-privilege tokens.** Fewest scopes possible; keys in a password manager or gitignored `.env`.
4. **Auditability.** Prefer servers that log every tool call.
5. **Vendor-maintained beats community** when possible (GitHub, Grafana, HashiCorp, AWS, Google).
6. **No MCP server is a sandbox.** Scope the credentials, not the prompt.
7. **Remote vs local.** Shared team AI platforms need HTTP/SSE transport; local stdio is fine for desktop agents.

---

**Bottom line:** install **Context7 + GitHub MCP** today; add Playwright, a database server and a deploy server only when the workflow needs them. Every package in Part 1 is already earning its place in one of the four projects.
