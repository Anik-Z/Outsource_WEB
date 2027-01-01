# AGENT.md — AutoSource AI

This file is the operating contract for coding agents and developers working in this repository.

## Mission
Build a reliable, multi-tenant SaaS for marketplace-independent product sourcing and commerce operations, initially focused on Germany, France and the Netherlands. Keep external and financial actions human-approved.

## Repository layout
- `apps/web`: React + Vite + TypeScript frontend
- `apps/api`: Express 5 + TypeScript API
- `packages/database`: Prisma schema and generated database client
- `docs`: product, architecture, security, privacy, compliance and operations documentation

## Commands
- `npm install`
- `docker compose up -d`
- `npm run db:generate`
- `npm run db:push` (local development only)
- `npm run dev`
- `npm run build`
- `npm test`
- `npm audit`
- `npm run db:migrate` (create development migration)
- `npm run db:migrate:deploy` (apply reviewed migrations in deployment)

## Non-negotiable engineering rules
1. Inspect the existing implementation before editing. Preserve useful code and avoid unrelated rewrites.
2. Treat `organizationId` from the verified server-side session as the tenant boundary. Never accept tenant IDs from request bodies or query strings.
3. Scope every product, supplier, offer, order, listing, approval, integration and audit query to the authenticated workspace.
4. Validate every external input with Zod. Bound strings, arrays, numeric values and request bodies.
5. Never expose passwords, JWTs, supplier tokens, marketplace credentials or raw webhook secrets in logs or API responses.
6. Use parameterized Prisma operations. Never construct SQL from user input.
7. Keep supplier/marketplace calls behind connector adapters. No fake "connected" status or synthetic live data.
8. Never publish listings, place supplier orders, alter live marketplace prices, or spend money without explicit approval and a verified external response.
9. Approval is not execution. Persist a separate execution result only after the external provider confirms success.
10. Preserve idempotency for external create/update operations; design retry-safe background jobs.
11. Treat AI output as untrusted. Validate structured output, verify identifiers and prices against source data, and keep a human review step.
12. Do not call a match score proof of product identity. Conflicting GTINs must not be suggested as equivalent.
13. Do not claim legal, tax or GPSR compliance based only on populated fields. These fields are evidence collection, not certification.
14. Add unit tests for business logic and integration tests for tenant boundaries, authentication, authorization, approval and failure cases.
15. Update documentation and `.env.example` whenever environment variables, endpoints, workflows or architecture change.
16. Keep the UI usable at 320px mobile width and on laptop/desktop. Include keyboard focus, labels, loading, empty, success and error states.
17. Do not commit `.env`, generated secrets, `node_modules`, `dist`, database dumps or personal data.

## Architecture conventions
- API routes are under `/api`.
- Prisma access comes from `apps/api/src/lib/prisma.ts`.
- Authentication middleware populates `req.auth`.
- Auth uses HttpOnly session cookie and a CSRF double-submit token for state-changing authenticated requests.
- `writeAudit` records important workspace actions.
- Business logic belongs in `apps/api/src/services`, not React components or route handlers.
- Use Express 5 async error propagation and the shared error handler.
- Use Prisma migrations for production; `db:push` is local-only.

## Security and privacy
Read `docs/SECURITY.md` and `docs/PRIVACY_AND_GDPR.md` before changing auth, session, user data or integrations. Legal templates in `docs/` are placeholders and must be reviewed by counsel before publication. Current rate limiting is process-local; use a shared store such as Redis before horizontal scaling. Do not store integration secrets until an encryption/key-management design is approved.

## Test before handoff
Run:
```powershell
npm test
npm run build
npm audit
```
If database schema changed:
```powershell
npm run db:generate
```
For API integration tests, use an isolated test database and verify cross-tenant access returns 404/403. Record commands, actual results and any environment limitation. Never say tests passed if they were not run.

## Current release boundaries
Working local workflows: authentication, product/supplier catalogue, heuristic matching, match approval, inventory snapshots, pricing calculation, listing drafts, approval queue, manual order records, fulfilment approval requests, integration registry and audit history.

Not active: live BigBuy API, marketplace publishing, supplier purchase-order submission, shipment tracking, AI model execution, payments, subscription billing, background workers, email verification, password reset, MFA, distributed rate limiting and production observability.
