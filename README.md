# HAYDEE CALLEJAS

Website for **HAYDEE CALLEJAS**, a Nicaraguan luxury handbag and accessories brand (`https://haydeecallejas.com`).

## Status

| | |
|---|---|
| Status | Paused — "Muy pronto" holding page at `/` (`app/page.tsx`) |
| Preview | Full site at `/preview` (`noindex`, excluded from sitemap) |
| Deploy | Vercel (`haydeecallejas`, team `tekguyz`; push to `master` deploys) |

## What it does

- Presents Haydee Callejas's story and handmade leather and exotic-skin pieces.
- Routes bag inquiries directly to WhatsApp (no cart, checkout, CMS, or sign-in).

## Stack

- Next.js 16 (App Router), React 19, Tailwind CSS 4, TypeScript
- Vitest for unit tests (`lib/site.test.ts`)

## Run it locally

```bash
npm install
npm run dev
```

Optional environment variable (configured in Vercel for production):

- `NEXT_PUBLIC_WHATSAPP_NUMBER` — WhatsApp destination number for inquiry links.

## Tests

```bash
npm run test:unit
npm run lint
npm run build
```

Never run `npm test` (it exits with an error by design; use `npm run test:unit`).

## Docs

- [`CLAUDE.md`](CLAUDE.md) — project rules, copy constraints, and open items
- [`PRODUCT.md`](PRODUCT.md) — product purpose and principles
- [`DESIGN.md`](DESIGN.md) — visual design spec (Portada)
- [`docs/PRD.md`](docs/PRD.md) — product requirements
