# CLAUDE.md Starter Pack

> 25 production-ready CLAUDE.md templates for Claude Code — one for every major tech stack.

---

## Why this exists

Every project built with Claude Code needs a `CLAUDE.md`. Without one, Claude guesses your conventions and writes generic code you have to rewrite. With a good one, Claude acts like a senior developer who knows your stack.

The problem: writing a great CLAUDE.md takes 2-4 hours per project.

This repo solves that with 25 battle-tested templates, each dense with real conventions, architecture rules, and the anti-patterns that actually hurt.

---

## Free Templates (use these right now)

### 1. Next.js SaaS → [View Full Template](templates/01-nextjs-saas.md)

```markdown
## Critical Rules

- Server Components by default; add "use client" only for event handlers and hooks
- Never use `useEffect` to fetch data — use Server Components or React Query  
- All DB calls via server-side Supabase client — never expose service key to client
- Protect routes in middleware.ts, not inside page components
- Stripe: sync subscription state via webhooks only — never trust client-sent data
- Never skip Zod validation on API inputs
```

### 2. FastAPI Python → [View Full Template](templates/02-fastapi-python.md)

```markdown
## Separation of Concerns

- `api/endpoints/`: HTTP parsing + calling services only
- `services/`: All business logic — no HTTP concerns here
- `repository/`: All DB queries — none in handlers or services
- `schemas/`: Separate schemas for Create, Update, and Response

## Error Handling

- Wrap errors with context: `raise HTTPException(status_code=404, detail="User not found")`  
- Custom exception classes in `core/exceptions.py`
- All DB mutations wrapped in `transaction.atomic()`
```

### 3. AI Agent / LLM App → [View Full Template](templates/16-ai-agent-python.md)

```markdown
## Safety & Reliability

- Set max iterations on agent loops — 10 is a sensible default
- 30s timeout on individual tool executions
- Human-in-the-loop for destructive actions (delete, send email, payment)
- Never trust LLM output as safe input to SQL or shell — always sanitize
- Log every LLM call with input/output for debugging and cost tracking
- Temperature 0 for extraction/classification, >0 for creative tasks
```

---

## All 25 Templates

| # | Template | Stack |
|---|----------|-------|
| [01](templates/01-nextjs-saas.md) | Next.js SaaS | App Router + Supabase + Stripe |
| [02](templates/02-fastapi-python.md) | FastAPI Python | async + Pydantic v2 + Alembic |
| [03](templates/03-react-native.md) | React Native | Expo + Zustand + Supabase |
| [04](templates/04-python-data-pipeline.md) | Python Data Pipeline | Prefect + dbt + BigQuery |
| [05](templates/05-chrome-extension.md) | Chrome Extension | MV3 + React + TypeScript |
| [06](templates/06-nodejs-cli-tool.md) | Node.js CLI | Commander.js + tsup + npm |
| [07](templates/07-shopify-app.md) | Shopify App | Remix + Polaris + Prisma |
| [08](templates/08-t3-stack.md) | T3 Stack | tRPC + Prisma + NextAuth |
| [09](templates/09-django-rest.md) | Django REST | DRF + Celery + PostgreSQL |
| [10](templates/10-electron-app.md) | Electron App | React + electron-builder |
| [11](templates/11-golang-api.md) | Go REST API | chi + pgx + golang-migrate |
| [12](templates/12-react-vite-spa.md) | React SPA | Vite + React Query + Zustand |
| [13](templates/13-supabase-edge-functions.md) | Supabase Edge Functions | Deno + RLS |
| [14](templates/14-aws-lambda-typescript.md) | AWS Lambda | CDK + DynamoDB + TypeScript |
| [15](templates/15-stripe-saas-billing.md) | Stripe Billing | Subscriptions + Webhooks |
| [16](templates/16-ai-agent-python.md) | AI Agent (Python) | Anthropic SDK + tool use |
| [17](templates/17-nextjs-ecommerce.md) | Next.js E-commerce | Stripe + Sanity + ISR |
| [18](templates/18-monorepo-turborepo.md) | Monorepo | Turborepo + pnpm workspaces |
| [19](templates/19-rust-cli.md) | Rust CLI | Clap v4 + tokio + anyhow |
| [20](templates/20-n8n-automation.md) | n8n Automation | Workflow patterns + Code nodes |
| [21](templates/21-vue-nuxt.md) | Vue + Nuxt | Nuxt 3 + Pinia + Drizzle |
| [22](templates/22-docker-compose-dev.md) | Docker Compose | Multi-service dev environment |
| [23](templates/23-svelte-sveltekit.md) | SvelteKit | Lucia Auth + Drizzle |
| [24](templates/24-python-scraper.md) | Python Scraper | Playwright + httpx + proxies |
| [25](templates/25-claude-code-general.md) | General Template | Fill-in-the-blank for any stack |

---

## How to Use

1. Copy the template for your stack into the root of your project
2. Rename it `CLAUDE.md`
3. Follow the [customization guide](GUIDE.md) to tailor it to your project in ~10 minutes
4. Start a Claude Code session — the difference is immediate

---

## Get the Full Pack

The full pack ($47) includes all 25 templates + the customization guide as a ZIP, ready to use.

**[→ Get it on Gumroad](https://alfredolance.gumroad.com/l/uxwvom)**

At $100/hr, one saved hour pays for this 2x over.

---

## Contributing

Found a bug in a template or want to suggest an improvement? Open an issue or PR.

---

*Built by [@alfredolab](https://dev.to/alfredolab)*
