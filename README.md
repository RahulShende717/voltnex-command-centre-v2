# Voltnex Command Centre — Vercel deployment

React + TypeScript + Vite frontend with Supabase Auth/Postgres/Storage and Vercel Node.js functions for GeM tender intelligence.

## Deploy on Vercel

1. Extract the ZIP. The folder `voltnex-netlify-fixed` is the project root; push the contents of that folder to a GitHub repository, or deploy that folder with the Vercel CLI.
2. Import the repository at https://vercel.com/new.
3. Set the Vercel project Root Directory to the folder containing `package.json` (the project root). Framework: `Vite`; Build command: `npm run build`; Output directory: `dist`; Install command: `npm install`.
4. Add the environment variables below to the Vercel project for **Production**, and Preview too if you want preview deployments to use your Supabase project.
5. Redeploy after adding or changing variables. Do not add `SUPABASE_SERVICE_ROLE_KEY` as a `VITE_` variable and do not paste it into frontend source code.

## Environment variables

### Frontend (public/publishable only)
- `VITE_SUPABASE_URL`: Supabase project URL.
- `VITE_SUPABASE_PUBLISHABLE_KEY`: Supabase `sb_publishable_...` key (or legacy anon JWT).

### Server-only (never prefix these with `VITE_`)
- `SUPABASE_URL`: same Supabase project URL.
- `SUPABASE_ANON_KEY`: Supabase anon/public key used to validate the signed-in user's access token.
- `SUPABASE_SERVICE_ROLE_KEY`: Supabase service-role secret. Server-side only; never expose it in browser code.
- `VOLTNEX_OWNER_ID`: UUID of the Voltnex owner account in Supabase Auth; used by the daily scheduled scan.
- `CRON_SECRET`: long random secret used to protect the scheduled scan endpoint. Vercel sends it as `Authorization: Bearer <CRON_SECRET>` to Cron invocations.

## GeM tender schedule

`/api/cron/gem-tenders` is scheduled daily at `00:30 UTC` (around 06:00 India Standard Time; Hobby timing can vary within the scheduled hour). Vercel Cron uses UTC. The on-demand **Fetch open tenders** action calls `/api/gem-tenders` and validates the signed-in Supabase user before scanning.

The GeM integration reads public BidPlus pages; it is not an official GeM API or a guaranteed complete feed. The portal may change its request format or rate-limit requests. Each scan checks a bounded keyword list and one results page per keyword. Verify each opportunity and corrigendum on GeM before deciding to bid. The scanner does not submit bids or contact buyers.

## Database

Apply the SQL migrations in `supabase/migrations/` only if the matching changes have not already been applied to the target Supabase project. In particular, the GeM module requires `202612070001_voltnex_gem_tenders.sql`. The CRM and product gallery migrations are included for reference; check the existing production schema before re-running them.

## Local development

```bash
npm install
npm run dev
npm run build
```

Use a local `.env` file based on `.env.example`. Never commit real secrets.

## Gmail and external actions

Gmail automation is intentionally paused and the application does not initiate Gmail OAuth, sync inboxes, or send email. The Communications screen is for manually recording communication history. Do not enable external messaging until an approval-based workflow is implemented and tested.
