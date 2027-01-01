# AutoSource AI — Sourcing & Commerce Operations SaaS

AutoSource AI is a multi-tenant workspace for product discovery, supplier offer matching, inventory visibility, pricing estimates, listing drafts, manual order records and human-reviewed operational approvals.

**Current delivery status:** expanded development MVP. The local product workflows are implemented, but external supplier/marketplace connections, billing, email verification, password recovery, distributed queues and production deployment are not yet enabled. Do not interpret a connector record or an approval as a successful external action.

## 1. Stack

- Web: React 18, Vite 6, TypeScript
- API: Express 5, TypeScript, Zod
- Data: PostgreSQL 16, Prisma 6
- Authentication: signed JWT in HttpOnly cookie, SameSite=Lax, CSRF double-submit token
- Security: Helmet CSP, CORS allowlist, request-size limits, auth endpoint rate limiting, server-side workspace scoping
- Tests: Node test runner via `tsx`

## 2. Requirements

- Node.js 20.19+ or 22.12+
- npm 10+
- Docker Desktop with Docker Compose
- 2 GB+ RAM available to the local services; more recommended for development

## 3. Windows PowerShell — local setup

Run from the project root:

```powershell
Copy-Item .env.example .env
```

Generate a strong JWT secret:

```powershell
$bytes = New-Object byte[] 48
[System.Security.Cryptography.RandomNumberGenerator]::Fill($bytes)
$secret = [Convert]::ToBase64String($bytes)
(Get-Content .env) -replace '^JWT_SECRET=.*$', "JWT_SECRET=$secret" | Set-Content .env
```

Start PostgreSQL and install dependencies:

```powershell
docker compose up -d
npm install
npm run db:generate
npm run db:push
npm run dev
```

Open:
- Web app: http://localhost:5173
- API health: http://localhost:4000/api/health

Register a new workspace through the sign-up screen. Registration creates an OWNER membership.

> `db:push` is for local development only. Production deployments must use reviewed Prisma migrations (`npm run db:migrate:deploy`) and a managed PostgreSQL service. This archive does not include a production migration history; create and review the initial migration before the first production deployment.

## 4. Main workflows

### Product discovery
1. Add products or load the synthetic sample catalogue.
2. Add supplier records and supplier offers.
3. Run candidate matching.
4. Review the match explanation, confidence, GTIN and product attributes.
5. Approve or reject candidates manually.

Matching is deterministic and heuristic. Different known GTINs are treated as identity conflicts. Matching GTINs still require human checks for pack size, model variant, condition and regional differences. A score is not proof of equivalence.

### Inventory
- Review supplier offer stock levels.
- See low/out-of-stock and stale-data warnings.
- Record a manual stock snapshot.
- This is not a live BigBuy stock sync.

### Pricing
- Estimate landed cost, VAT, marketplace/payment fees, profit, target margin, break-even and recommended price.
- The model assumes VAT-inclusive retail price and estimates fees on VAT-exclusive revenue.
- Actual marketplace fee bases, VAT treatment, shipping, returns, duties, payment fees and tax registrations vary. Configure and verify these assumptions before commercial use.

### Listings
- Create drafts for Germany, France and the Netherlands.
- Capture manufacturer and EU responsible-person details, product warnings and local language.
- Submit a draft for internal review.
- Approval does not publish a marketplace listing. No marketplace connector is active.

### Orders
- Record a manual order and line items.
- Request approval for supplier fulfilment.
- Approval only changes the local order workflow state. It does not send a purchase order or transfer money.

### Approvals
- Owners and admins can approve or reject requests.
- Listing and fulfilment workflows create audit events.
- A reviewed request cannot be reviewed again.

### Integrations
- Register BigBuy, Shopify, WooCommerce, Amazon or eBay connector records.
- Credentials, API calls, webhooks and live synchronisation are not implemented in this release.

### Settings
- View recent audit events for the workspace.

## 5. Useful commands

```powershell
npm run dev
npm run build
npm test
npm run db:generate
npm run db:push
npm run db:migrate
npm run db:migrate:deploy
npm run db:studio
npm audit
```

## 6. Environment variables

See `.env.example`. Never commit `.env`, supplier credentials, marketplace tokens or production secrets. Production requires:
- `NODE_ENV=production`
- `JWT_SECRET` at least 48 characters, generated randomly
- `DATABASE_URL` for a managed PostgreSQL database
- `WEB_ORIGIN` set to one or more HTTPS origins separated by commas
- `TRUST_PROXY=true` only when the API is behind a trusted reverse proxy

The development compose file binds PostgreSQL to loopback only.

## 7. Documentation

- [Agent instructions](AGENT.md)
- [Product requirements](docs/PRODUCT_REQUIREMENTS.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Database guide](docs/DATABASE.md)
- [Upgrade guide](docs/UPGRADE_0.2.md)
- [API reference](docs/API_REFERENCE.md)
- [Security](docs/SECURITY.md)
- [Privacy and GDPR](docs/PRIVACY_AND_GDPR.md)
- [EU product safety](docs/EU_PRODUCT_COMPLIANCE.md)
- [Integrations](docs/INTEGRATIONS.md)
- [Deployment](docs/DEPLOYMENT.md)
- [Backup and recovery](docs/BACKUP_AND_RECOVERY.md)
- [Testing](docs/TESTING.md)
- [Operations runbook](docs/OPERATIONS_RUNBOOK.md)
- [Billing and plans](docs/BILLING_AND_PLANS.md)
- [Terms of Service template](docs/TERMS_OF_SERVICE_TEMPLATE.md)
- [Privacy notice template](docs/PRIVACY_NOTICE_TEMPLATE.md)
- [SLA template](docs/SLA_TEMPLATE.md)
- [Subprocessor register](docs/SUBPROCESSORS.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributing](CONTRIBUTING.md)

## 8. Important limitations

This is not yet a production-certified SaaS. The rate limiter is in-memory and only protects one API process. There is no distributed job queue, marketplace OAuth, live BigBuy connector, payment provider, subscription billing, email verification, password reset, multi-factor authentication, customer support console, data export/deletion automation or external penetration-test report. Review `docs/SECURITY.md` and `docs/ROADMAP.md` before any public launch.
