# El Corral y la Huerta — app scaffold

Mobile-first React + Vite PWA, with Supabase/PostgreSQL backend scaffold.


## Local development
1. Install Node.js 20+.
2. Run `npm install`.
3. Copy `.env.example` to `.env` and add Supabase URL + anon key.
4. Apply SQL migration `supabase/migrations/0001_initial.sql` in Supabase SQL editor.
5. Run `npm run dev`.

No sample farm records are seeded. Forms are designed to accept real user entries.ut backend connection is required for cloud persistence/authentication.

## Status / limitations
This is the first code scaffold, not a production-ready deployed service. It includes a basic UI, table CRUD inserts/listing for core modules, a database schema draft and Supabase client setup. It still needs form validation, module-specific workflows and production security review, storage policies, backups, offline queue/sync, tests, deployment and phone installation.

## Movimientos de almacén

Los movimientos se registran en `inventory_movements`. La migración incorpora un trigger que actualiza el stock al insertar movimientos: `purchase` suma; `consumption`, `sale` y `loss` restan; `adjustment` suma o resta según el signo de la cantidad. En movimientos `transfer` no se altera stock en esta versión inicial. Antes de usarlo en producción, completar pruebas con un proyecto Supabase real.
