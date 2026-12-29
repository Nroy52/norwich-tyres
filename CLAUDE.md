# Norwich Tyres

Website and staff system for a new tyre garage in Norwich, UK, with one shop and one van.
"Norwich Tyres" is a placeholder name. Keep all business details in one config file.

The code started as the open-source JC Tire Shop project (MIT). Keep the LICENSE file.

## Who uses it
- Customer: searches for tyres and books, mostly on a phone.
- Fitter: sees today's jobs and taps "Job done".
- Driver: sees the van list, taps "Loaded" and "Job done".
- Shop staff: receive deliveries and add walk-in jobs.
- Owner: everything, including prices, profit and reports.

## Tech
- The app is in `app/`. Run npm commands from there.
- Next.js 14 App Router, TypeScript, Tailwind, Prisma, PostgreSQL, NextAuth.
- Admin pages: `app/src/app/admin/(protected)/`
- API routes: `app/src/app/api/`
- Database schema: `app/prisma/schema.prisma`

Commands:
- `npm run dev` starts the site at http://localhost:3000
- `npm run lint` and `npm run build` must pass before work is finished
- Local database: Docker container `tyres-db`

## How stock works (most important rule)
Stock moves because of deliveries and jobs. Barcodes are optional.

1. Supplier invoice creates a draft delivery.
2. Staff check it and tap "Received": shop stock goes up.
3. Customer books: tyres are reserved. Physical stock does not change.
4. Driver taps "Loaded": tyres move from Shop to Van.
5. Fitter or driver taps "Job done": tyres leave stock.

Rules:
- Free to sell = physical stock minus reserved.
- Never edit a quantity directly. Every change creates a stock movement with tyre, quantity, from, to, reason, user, time, and job or delivery.
- Update the movement and the stock count in one database transaction.
- Stock can never go below zero. Two customers can never reserve the same tyre.
- Tapping a button twice, or resending after lost signal, must not move stock twice.
- Undo creates a reverse movement. Never delete history.
- Everything must work for tyres with no barcode.
- One tyre can have several codes (EAN, supplier code, our own code).
- Tyres need brand, model, width, profile, rim, load rating, speed rating, XL and season. 91V and 94W are different products.
- Each part-worn tyre has its own record, with tread depth and age.

## Known problems in the original code
- Marking a supplier order "Received" does not add stock.
- Tyre import writes a `location` field that no longer exists.
- The + and - buttons and Edit change stock without a log.
- The camera can count the same barcode twice.
- An unknown barcode in Remove mode adds stock instead of removing it.
- There is only one shared admin login and no roles.
- The Dockerfile runs `prisma db push --accept-data-loss` on start. Replace it with migrations before going live.

## Design
- Design for phones first. Staff buttons are large, at least 48px high.
- On the customer home page, tyre search comes first.
- At most two brand colours and one font. No gradients, glows or emoji.
- Short, factual UK English: "tyre", not "tire", in visible text. Use £ and UK dates.
- Never invent reviews, ratings, prices, photos or accreditations. Use clear placeholders.
- Do not copy text, images or layout from other garage websites.

## Security
- Never read, print or commit `.env` or any password or key.
- Check login and role on the server for every admin API route.
- Fitters and drivers must not see cost prices or profit.
- Validate all input with zod.
- Collect only the customer data that is needed, and keep it out of logs.

## How to work
- Read the relevant code first. Then show a short plan and wait for approval before editing.
- Build one feature at a time. Keep changes small and reuse existing components.
- Do not rename existing database tables or fields unless asked.
- Use Prisma migrations for schema changes. Never run a command that can delete data without asking.
- Ask before adding a package.
- Never commit or push unless asked.
- Add automated tests for stock, bookings, payments and roles.
- If something is unclear, ask. Do not guess business rules.

## Finished means
1. Tests, lint and build pass.
2. It works at phone width (390px).
3. You list what changed, how to test it by hand, and anything not done.
   Never say something works if you did not run it.

## Build order
1. Rebrand and remove the old shop's content
2. Stock movements, Shop and Van locations, extra tyre fields
3. Deliveries that add stock when received
4. Jobs, "Job done", walk-in jobs, undo
5. Roles, and fitter and driver phone screens
6. Customer tyre search and booking with reservations
7. Reading invoices with AI, always checked by a person
8. Supplier stock feeds, once Bond or Sky Tyres provide them

Work only on the step asked for.
