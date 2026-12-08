# SupplyFlow

SupplyFlow is a multi-supplier ordering and distribution app. Suppliers run a private workspace for products, customers, orders, picking, and delivery trips. Each supplier has a public ordering page. Customers browse that page, place an order with an access code, and track it. They do not get a dashboard login.

## Stack

- Next.js 16, React 19, TypeScript
- Tailwind CSS 4
- Supabase Auth and PostgreSQL, with row-level security

## Setup

1. Create a Supabase project.
2. In the SQL editor, run `supabase/migrations/20261208120000_supplyflow_mvp.sql`.
3. Copy `.env.example` to `.env.local` and set:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLISHABLE_KEY
```

The legacy anon key also works if you set `NEXT_PUBLIC_SUPABASE_ANON_KEY` instead. Do not put the service role key in this app.

4. In Supabase Authentication, email confirmation blocks workspace creation until the user confirms. For local development, turn confirmation off, or confirm the email and finish the workspace at `/setup`.
5. Install and run:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Set the environment variables before `npm run build` as well. Next.js inlines `NEXT_PUBLIC_` values at build time.

There is no demo data. The screens stay empty until a supplier creates records.

## What the app does

- Supplier registration, sign-in, and one workspace per account
- Profile and public storefront link `/s/{slug}`
- Product catalog with availability and prices
- Customers, per-supplier access codes, and a share code so the same customer can be linked to another supplier
- Cart and order submission that snapshots product name, unit, and price
- Order list, status changes, and an append-only status history
- Daily product totals computed from order lines, with the source orders listed beside them
- Picking quantities stored next to the ordered quantity
- Delivery areas, trips, and assignment of one supplier's orders
- Customer tracking at `/s/{slug}/orders/{token}`

Authorization is checked in server actions and again in Postgres. Anonymous clients can call the public catalog, order, and tracking functions only.

## Layout

- `app/` routes and screens
- `app/actions/` server mutations
- `components/` shared interface pieces
- `lib/domain/` status rules, money formatting, and validation
- `lib/auth/` and `lib/supabase/` session and database clients
- `types/` shared record shapes
- `supabase/migrations/` schema, policies, and functions

Out of scope: GPS tracking, route optimization, payments, and inventory accounting.
