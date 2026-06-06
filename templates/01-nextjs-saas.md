# CLAUDE.md — Next.js SaaS

## Project Overview
Full-stack SaaS application built with Next.js App Router, TypeScript, Tailwind CSS, and Supabase.

## Tech Stack
- **Framework:** Next.js 14+ (App Router)
- **Language:** TypeScript (strict mode)
- **Styling:** Tailwind CSS + shadcn/ui
- **Database:** Supabase (PostgreSQL)
- **Auth:** Supabase Auth
- **Payments:** Stripe
- **Email:** Resend
- **Deployment:** Vercel

## Project Structure
```
src/
├── app/                    # Next.js App Router pages
│   ├── (auth)/             # Auth routes (login, signup, reset)
│   ├── (dashboard)/        # Protected routes
│   ├── api/                # API routes
│   └── layout.tsx
├── components/
│   ├── ui/                 # shadcn/ui primitives
│   └── [feature]/          # Feature-specific components
├── lib/
│   ├── supabase/           # Supabase client (server + client)
│   ├── stripe.ts           # Stripe helpers
│   └── utils.ts
├── hooks/                  # Custom React hooks
└── types/                  # TypeScript types and interfaces
```

## Code Conventions

### TypeScript
- Always use strict TypeScript — no `any`, no `as unknown`
- Define types in `src/types/` for shared types, colocate for component-specific
- Use `interface` for object shapes, `type` for unions and primitives
- Always type API route request/response bodies

### Components
- Server Components by default; add `"use client"` only when needed (event handlers, hooks, browser APIs)
- One component per file; filename matches export name (PascalCase)
- Props interface defined above the component, named `[ComponentName]Props`
- No inline styles — Tailwind classes only

### API Routes
- All API routes at `src/app/api/[resource]/route.ts`
- Always validate request body with Zod before processing
- Return consistent JSON: `{ data, error }` shape
- Handle errors explicitly — never let unhandled promises reach the client

### Database (Supabase)
- All DB calls go through server-side Supabase client — never expose service key to client
- Use Row Level Security (RLS) on all tables — assume it's always on
- Prefix table names with app namespace (e.g., `saas_users`, `saas_subscriptions`)
- Never do N+1 queries — batch or join

### Authentication
- Auth state via `createServerClient` in Server Components and middleware
- Protect routes in `middleware.ts` — not inside page components
- Never trust client-sent user IDs — always derive from session

## Environment Variables
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
RESEND_API_KEY=
NEXT_PUBLIC_APP_URL=
```

## Testing
- Unit tests with Vitest for utility functions and business logic
- Integration tests for API routes using `supertest`
- No tests needed for UI components unless they contain logic
- Test files colocated: `[file].test.ts`
- Always test the happy path + at least one error case

## Common Pitfalls to Avoid
- Never use `useEffect` to fetch data — use Server Components or React Query
- Never store sensitive data in `localStorage` — use httpOnly cookies
- Never skip Zod validation on API inputs
- Never commit `.env.local` — double-check `.gitignore`
- Always handle Stripe webhook idempotency (check event already processed)

## Stripe Patterns
- Sync subscription state via webhooks only — never trust client-sent subscription data
- Store `stripe_customer_id` on user record at first payment
- Use Stripe Checkout for payment flows — don't build custom card forms

## Deployment Checklist
- [ ] All env vars set in Vercel dashboard
- [ ] Supabase RLS enabled on all tables
- [ ] Stripe webhook endpoint registered and secret set
- [ ] `NEXT_PUBLIC_APP_URL` set to production URL
- [ ] Error monitoring (Sentry or similar) configured
