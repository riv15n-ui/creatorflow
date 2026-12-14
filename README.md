# CreatorFlow

CreatorFlow is a multi-platform creator and agency operations workspace for teams managing OnlyFans, Fanvue, Fansly and MYM accounts.

## Stack
- Next.js App Router + TypeScript
- Tailwind CSS
- Supabase (authentication, PostgreSQL, storage)
- Vercel deployment

## Getting started

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

## Environment variables
See `.env.example`. The dashboard currently runs with demo data. Platform integrations must use official APIs or explicitly authorized partner access; no password scraping or session-cookie collection is supported.

## Deploy
Import this repository into Vercel. Add the environment variables from `.env.example` when Supabase is configured.
