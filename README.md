# Voltnex Command Centre — CRM & Daily Operations

A React + TypeScript + Vite application for Voltnex's resistor sourcing/trading workflow. Uses Supabase Auth, Postgres with owner-scoped RLS, private Storage, CRM activity tracking, daily follow-ups, sourcing, sales and approvals.

## Environment variables (Vercel)

Set in **Project Settings → Environment Variables** (see `.env.example`):

- `VITE_SUPABASE_URL` = `https://hyrkpvwtaojtghsibtig.supabase.co`
- `VITE_SUPABASE_PUBLISHABLE_KEY` = your current Supabase `sb_publishable_...` key (or legacy anon key for compatibility)

Never put a Supabase secret/service-role key in the browser bundle.

## Build settings

- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`
- Node version: 20+
- SPA rewrite, API functions and the daily cron are configured in `vercel.json`.

## Main screens

- **Daily Tracker:** live CRM/operations KPI cards, today's and upcoming tasks, overdue items, approvals, sales month-to-date, recent interaction timeline.
- **Customers & Suppliers:** searchable directories, lead/supplier status, contact details, source and follow-up dates.
- **Products:** industrial resistor catalogue and technical characteristics.
- **Supplier Price Offers:** supplier unit price, MOQ, freight, packing, tax, lead time and verification status.
- **Quotations:** customer quote header and multiple priced/taxed line items.
- **Purchase Orders:** supplier PO header and multiple line items.
- **Sales Orders:** customer order, fulfilment and payment tracking.
- **Tasks & Follow-ups:** due date, priority, completion and linked record.
- **CRM Activity Timeline:** calls, emails, WhatsApp, meetings, notes, outcomes and next-follow-up creation.
- **Documents:** metadata plus private Supabase Storage uploads and signed downloads.
- **Approvals:** owner approval/rejection queue with recorded decision history.
- **Communications:** communication index for future mailbox sync and manually recorded communication status.
- **Automation Runs:** daily scheduled CRM maintenance history.
- **Marketing Drafts & Business Settings.**

## Database changes

The production Supabase project already received the CRM extension migration. The matching idempotent SQL is in `supabase/migrations/202612010001_voltnex_crm_command_centre.sql` for reference/reproducibility. Do not re-run against another project without checking the base Voltnex schema first.

Daily database maintenance is scheduled with Supabase `pg_cron` at **02:30 UTC / 08:00 Asia/Kolkata** (the project cron timezone was verified as GMT). It records a daily run, raises overdue open tasks to high priority and captures CRM summary counts. A trigger creates/reschedules a task whenever a customer or supplier's `next_follow_up_at` is set/changed.

## Important automation boundaries

- The browser app does not contain privileged credentials.
- CRM activity and follow-up task tracking are live database workflows.
- Daily database maintenance is scheduled in Supabase.
- Gmail OAuth sync is not yet wired into this browser app. The Communications screen is its CRM destination/index, not proof of mailbox synchronization. A Google OAuth client and refresh-token configuration are required before enabling Gmail sync.
- The separate ChatGPT daily Voltnex research automation is configured to research prospects and prepare outreach drafts. Do not treat an email as sent unless it appears as sent in Gmail.
- The app never automatically sends emails, LinkedIn messages, quotations or purchase orders. Owner approval is required before external actions.

## Security

- Supabase Auth session required.
- RLS enabled on CRM and operational tables with owner-scoped policies.
- Anonymous table grants revoked; authenticated role retains CRUD grants subject to RLS.
- Documents are stored in the private `voltnex-private` bucket (50 MB limit); downloads use short-lived signed URLs.
- Supabase security review currently reports one remaining warning: leaked-password protection is disabled in Auth settings. Enable it in Supabase Dashboard → Authentication → Security and Protection.

## Local development

```bash
npm install
npm run dev
npm run build
```

## Product Catalogue update (3 Dec 2026)

A dedicated **Product Catalogue** screen has been added. It reads product master records and their `supplier_products` mappings from Supabase. Product cards show the image, model/SKU and quick ratings; hovering over the image reveals the recorded technical fields, linked supplier names/contact email, supplier part number, mapping status and the official source-page link. Search supports product name/model/category and common rating fields.

The Products form now includes:
- Applications (manufacturer-stated only)
- Official product image URL (direct image URL)
- Official product page / catalogue URL

To enable these fields, apply `supabase/migrations/202612030001_voltnex_product_catalogue.sql` in the Supabase SQL Editor. This migration is additive and does not delete or rewrite existing records. The existing `supplier_products` table is reused; the catalogue's **Link supplier** action creates an `unverified` supplier-product mapping and avoids duplicate links.

Product records and official images are not automatically fabricated or populated by this UI. Add only models/specifications supported by the manufacturer's official page or document, and use a genuine official image URL where available. A supplier mapping is not confirmation of stock, current pricing, reseller authorisation or availability. If no official image URL is available, the card displays an image placeholder.

## HTR document pack (4 Dec 2026)

The deployable `public/catalogues/` directory includes the HTR 2025-26 product catalogue supplied for Voltnex research and an official-document index with HTR product-category and datasheet links. After deployment, the catalogue is available at `/catalogues/HTR_Product_Catalogue_2025-26.pdf` and the reference index at `/catalogues/HTR_Official_Document_Index.md`. The catalogue is a reference only; confirm exact ordering type and current commercial terms directly with HTR.

### Product gallery upgrade (4 Dec 2026)
- The **Products** navigation now opens a visual card gallery instead of the old data table. The separate Product Catalogue opens the same gallery.
- Hovering a product photo reveals a glass-style information panel with available specifications and all linked manufacturers/suppliers.
- Equivalent entries are grouped by exact SKU, or exact product name + category, so one product family can display manufacturers linked to matching product records. Review matches before relying on them commercially.
- Product cards support a primary image URL plus additional image URLs stored in `products.image_gallery` (JSON array). Run `supabase/migrations/20261204_product_image_gallery.sql` once in Supabase SQL Editor before entering additional photos. Existing rows are preserved; add only official/genuine product photo URLs. On the Products page, enter one URL per line in “Additional product photo URLs”.
- The gallery only displays images actually stored in product records; it does not fabricate missing product photographs or claim unverified manufacturer equivalence.


## GeM Tender Intelligence (7 Dec 2026)

- New **GeM Tenders** pipeline stores public open GeM BidPlus listings separately from customer leads.
- Search terms cover resistors, braking/wire-wound/aluminium-housed/ceramic/NGR resistors, load banks, shunt resistors and related electrical components.
- Use **Fetch open tenders** for an on-demand scan. Results are deduplicated by GeM bid number and retain the official bid-document URL, buyer/category, dates, matched terms and raw public listing data.
- The scheduled scan runs as a Vercel Cron Job (`/api/gem-tenders-scheduled`, `30 0 * * *` = **06:00 Asia/Kolkata**, 00:30 UTC). On the Hobby plan, daily crons are allowed but may fire at any time within the scheduled hour.
- Apply `supabase/migrations/202612070001_voltnex_gem_tenders.sql` in the Supabase SQL Editor before using the module.
- Add these Vercel environment variables (server-side; never expose the service-role key as a `VITE_` variable):
  - `SUPABASE_URL` = your Supabase project URL
  - `SUPABASE_ANON_KEY` = your Supabase anon/public key (for signed-in manual scan validation)
  - `SUPABASE_SERVICE_ROLE_KEY` = Supabase service-role key (server-side only)
  - `VOLTNEX_OWNER_ID` = your authenticated Supabase user UUID (for scheduled scans)
  - `CRON_SECRET` = any long random string; Vercel sends it to authorise the cron call
- GeM public search is accessed via the public BidPlus listing/session endpoint; this is not an official GeM API or a guaranteed complete feed. The portal may change its request format or rate-limit requests. Each scan uses a bounded keyword list and one results page per keyword. Verify every opportunity and corrigendum on GeM before deciding to bid.
- Tender matching is an initial keyword screen, not a technical/eligibility decision. Review tender documents, EMD, turnover/experience, delivery location, certifications and bid conditions before marking a tender relevant. The app never submits bids or communicates externally.
