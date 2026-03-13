# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **AI**: Google Gemini (gemini-2.5-flash) via free API key — zero cost
- **Frontend**: React + Vite + TailwindCSS + shadcn/ui

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── web/                # React + Vite frontend (ATS Resume Generator)
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   ├── db/                 # Drizzle ORM schema + DB connection
│   ├── integrations-openai-ai-server/   # OpenAI server integration
│   └── integrations-openai-ai-react/    # OpenAI React integration
├── scripts/                # Utility scripts (single workspace package)
├── pnpm-workspace.yaml     # pnpm workspace
├── tsconfig.base.json      # Shared TS options
├── tsconfig.json           # Root TS project references
└── package.json            # Root package with hoisted devDeps
```

## Application: ATS Resume Generator

A web app that helps students generate ATS-friendly resumes tailored to specific companies.

### Features
- Multi-step guided form (11 questions, one at a time with suggestion chips)
- Single AI call per resume generation (Google Gemini gemini-2.5-flash, free tier)
- ATS-optimized HTML resume output
- Resume preview with watermark overlay (pay-to-download model)
- Razorpay payment integration (₹99 per resume download)
- No authentication, no database required

### API Endpoints
- `GET /api/healthz` — Health check
- `POST /api/resume/generate` — Generate resume (accepts form data, returns HTML + download ID)
- `GET /api/resume/download/:id?token=` — Download resume (requires valid payment token)
- `GET /api/payment/config` — Returns Razorpay key ID and price
- `POST /api/payment/create-order` — Creates a Razorpay order for a download ID
- `POST /api/payment/verify` — Verifies Razorpay payment signature and returns download token

### User Flow
1. Student fills guided 11-question form (one question at a time with suggestion chips)
2. Student clicks "Generate Resume"
3. Backend sends single prompt to Google Gemini
4. AI returns structured resume content (JSON with summary, skills, projects, experience, education)
5. Backend fills ATS-friendly HTML template
6. Resume displayed in preview pane with "PREVIEW ONLY" watermark
7. Student clicks "Download PDF — ₹99" button
8. Razorpay checkout popup opens (UPI, cards, wallets, net banking)
9. After successful payment, clean PDF download triggers automatically

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references.

- **Always typecheck from the root** — run `pnpm run typecheck`
- **`emitDeclarationOnly`** — we only emit `.d.ts` files during typecheck

## Root Scripts

- `pnpm run build` — runs `typecheck` first, then recursively runs `build` in all packages
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly` using project references

## Packages

### `artifacts/api-server` (`@workspace/api-server`)

Express 5 API server. Routes live in `src/routes/`.

- `src/routes/health.ts` — `GET /healthz`
- `src/routes/resume.ts` — `POST /resume/generate` and `GET /resume/download/:id`
- `src/routes/payment.ts` — Razorpay order creation, payment verification, and token management
- `src/lib/resume-template.ts` — ATS-friendly HTML resume template
- Depends on: `@workspace/db`, `@workspace/api-zod`, `@google/genai`, `razorpay`
- Requires `GEMINI_API_KEY` env secret (free from https://aistudio.google.com/apikey)
- Requires `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` env secrets (from https://dashboard.razorpay.com)

### `artifacts/web` (`@workspace/web`)

React + Vite frontend with multi-step form, resume preview, and PDF download.

- Uses `@workspace/api-client-react` for generated React Query hooks
- shadcn/ui components + TailwindCSS
- Framer Motion for animations

### `lib/api-spec` (`@workspace/api-spec`)

OpenAPI 3.1 spec (`openapi.yaml`) and Orval config. Run codegen: `pnpm --filter @workspace/api-spec run codegen`

### `lib/api-zod` (`@workspace/api-zod`)

Generated Zod schemas from OpenAPI spec.

### `lib/api-client-react` (`@workspace/api-client-react`)

Generated React Query hooks from OpenAPI spec.

### `lib/db` (`@workspace/db`)

Database layer (not actively used for resume generation).

### `lib/integrations-openai-ai-server`

OpenAI SDK client with Replit AI Integrations (no API key needed).

### `scripts` (`@workspace/scripts`)

Utility scripts package.
