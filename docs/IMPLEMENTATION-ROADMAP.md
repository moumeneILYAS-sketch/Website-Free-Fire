# BlueDrop — Implementation Roadmap

**Approved product direction**
- Market: global, with country-aware availability, pricing and localization.
- Admin: full operations dashboard.
- Design: a new responsive visual identity, while preserving all current storefront behavior and integrations.
- Customer features: loyalty/rewards, coupons, support and order tracking.

## 1. Existing project baseline (repository audit)

The project is currently a vanilla HTML/CSS/JavaScript storefront with a Node.js self-hosted server and Vercel serverless endpoints. It is not a Next.js application.

Existing assets and behavior to preserve:
- Storefront, product catalog, search, category filters, sorting, product details, cart and demo checkout.
- Arabic RTL and translations in Arabic, French, English and German.
- Optional Google Identity Services login and encrypted HTTP-only session handling.
- Country commission policy module.
- SHOP2TOPUP adapter and read-only supplier status/catalog checks.
- Vercel endpoints for health, products, demo orders and supplier checks.
- PostgreSQL schema, local self-hosted admin UI, and admin audit events.

Important current limitations found in source:
- The public Vercel build copies only storefront assets into `public/`; it does not publish the self-hosted `/admin` UI or its admin API.
- Current admin features cover demo overview, product management and demo-order review; they are not yet the approved full admin console.
- The current database schema stores product/order money in DZD and demo orders only.
- The current supplier integration is read-only. Its status explicitly reports payments and fulfillment disabled.
- The Vercel order endpoint is a demo receipt flow, not payment collection or Free Fire item fulfillment.
- No implemented loyalty ledger, coupon engine, customer support/ticket system or customer order-tracking workflow was found.
- The SHOP2TOPUP catalog is read-only and provider product/region mapping still needs verification before any production routing.
- Google sign-in does not by itself create a persistent customer profile or prove a payment.

## 2. Non-negotiable preservation rules

1. Keep the existing catalog IDs/slugs, product categories, cart behavior, product detail flow, current checkout safeguards, language switching, commission logic, Google sign-in, supplier adapter and health endpoints working during the redesign.
2. Do not delete or overwrite existing project files wholesale. Make additive, reviewable changes and keep compatibility adapters where contracts change.
3. Do not expose supplier secrets, payment credentials, admin secrets or customer personal data in browser code, logs or repository files.
4. Never represent a demo order, manual payment claim, supplier connection test or unverified player lookup as a completed top-up.
5. Keep real payment collection and fulfillment disabled until the business owner has verified legal/merchant eligibility, authorized supply, payment-provider approval, signed webhook verification, refund handling and support operations.
6. Treat country, currency, tax/fee and supplier availability as server-validated data; never trust a client-submitted price or country for final settlement.

## 3. Target architecture

Retain the existing lightweight frontend and Node.js/Vercel architecture for now; do not migrate frameworks as part of a visual redesign.

- Storefront: responsive design system, accessible components, RTL/LTR layouts and locale-aware formatting.
- API: versioned server-side services for catalog, pricing, identity, checkout, orders, coupons, loyalty, support and tracking.
- Data: additive PostgreSQL migrations with normalized currencies and integer minor-unit amounts; preserve legacy DZD fields during a compatibility period.
- Suppliers: provider adapter interface, provider/region/product mapping, read-only health/catalog checks first, and explicit disabled fulfillment capability until authorized.
- Admin: protected Vercel-compatible admin application and APIs, role-based access, MFA-ready session policy, audit trail and least privilege.
- Operations: idempotent order state machine, webhook signature verification, reconciliation, retries/dead-letter handling, monitoring, backups and incident procedures.

## 4. Delivery phases and acceptance criteria

### Phase 0 — Baseline and safety
- Run `npm run check`, `npm test` and `npm run vercel-build` before feature work.
- Record current production deployment, current API response contracts and current catalog IDs.
- Confirm PostgreSQL migration state and Vercel environment variable names without printing secret values.
- Add a staging/preview validation path.
**Accept when:** baseline tests pass or existing failures are documented; no production payment or fulfillment is enabled.

### Phase 1 — New storefront design
- Create a fresh design system: typography, spacing, color tokens, buttons, cards, forms, navigation, dialogs, status states and responsive breakpoints.
- Redesign home/hero, category navigation, product cards, product details, cart and checkout.
- Preserve product IDs, cart storage compatibility, API payloads, translations, keyboard accessibility and reduced-motion behavior.
- Support Arabic RTL plus French/English/German LTR and mobile/desktop layouts.
**Accept when:** existing shopping flows work end-to-end in preview and all supported locales render without overflow or broken controls.

### Phase 2 — Global commerce foundation
- Introduce country/region configuration, supported currency table, exchange-rate source and timestamp, rounding rules, country availability and localized payment-method configuration.
- Migrate money to currency + integer minor units; add explicit FX snapshots to each order so historical totals do not change.
- Make commission/fees configurable by country, merchant and payment method with server-side precedence and audit logs.
- Add shipping/top-up eligibility rules by country and supplier mapping.
**Accept when:** totals are deterministic, explainable and tested for currency rounding; unsupported regions cannot proceed to checkout.

### Phase 3 — Customer identity and orders
- Add persistent customer profiles linked to verified sign-in identities; keep game Player ID separate from authentication credentials.
- Create order records with immutable item/price snapshots and states: pending, awaiting_payment, paid, processing, fulfilled, failed, cancelled, refunded.
- Add secure customer order history and tracking page with status timeline and reference lookup requiring a secure ownership check.
- Add notifications for state changes.
**Accept when:** customers can see only their own orders; transitions are validated server-side and every transition is auditable.

### Phase 4 — Coupons and loyalty
- Coupon rules: fixed/percentage discounts, start/end dates, usage limits, per-customer limits, eligible products/countries, minimum basket and stacking rules.
- Loyalty ledger: earn/redeem entries, expiry, reversal on refunds/cancellations, configurable earn rates and fraud limits.
- Calculate both features on the server and persist the applied rule snapshot on the order.
**Accept when:** coupon/points cannot be forged by editing browser requests; concurrent redemption cannot exceed limits; refunds reverse rewards consistently.

### Phase 5 — Customer support
- Add support tickets linked to a customer/order, category, priority, status, messages and attachments with strict size/type limits.
- Admin and customer views with notifications and response history.
- Add FAQs and contact channels as fallbacks; do not imply 24/7 live chat unless staffed.
**Accept when:** ticket access is owner-scoped, attachments are safely handled, and every admin action is audited.

### Phase 6 — Full administration
- Publish a protected admin app/API on Vercel (not the current self-host-only admin page).
- Roles: owner, administrator, support agent, catalog manager, finance reviewer; least-privilege permissions.
- Modules: overview, orders, customers, catalog, pricing/FX, coupons, loyalty, support, suppliers, payments, refunds, audit log, settings.
- Add filters, pagination, export with privacy controls, confirmation for sensitive actions and immutable audit events.
**Accept when:** admin APIs reject unauthenticated/unauthorized requests; role tests and audit tests pass; secrets remain server-only.

### Phase 7 — Supplier and payment production gates
- Expand supplier adapters only after written authorization and provider documentation review.
- Verify product IDs, region coverage, price changes, balance/limits, timeouts, idempotency and provider-side order status.
- Add real payment providers only after merchant approval, signed webhook verification, refund/reconciliation flows and compliance review.
- Fulfillment must use one provider per order attempt with deduplication and controlled failover; never submit duplicate top-ups.
**Accept when:** sandbox and reconciliation tests pass; production feature flags remain off until all evidence and approvals are recorded.

### Phase 8 — Launch and global rollout
- Load, security, accessibility, localization and disaster-recovery tests.
- Gradual country rollout with per-country feature flags and rollback.
- Monitor checkout conversion, failed payments, fulfillment latency, supplier errors, support backlog and refund rates.
**Accept when:** launch checklist is signed off and rollback/incident owners are defined.

## 5. Immediate implementation sequence

1. Establish baseline tests and deployment preview.
2. Build the new storefront design system and migrate the existing storefront section by section.
3. Add additive database migrations for customers, multi-currency pricing, orders and order events.
4. Build customer order history/tracking, then coupons and loyalty ledger.
5. Build support tickets and the Vercel-protected full admin application.
6. Only then integrate approved payment and fulfillment providers.

## 6. Current production status

Until the relevant phase acceptance criteria are met:
- Catalog prices are reference/demo values, not guaranteed live offers.
- Supplier connectivity/catalog checks are read-only.
- Payments, deposits, refunds and fulfillment are disabled.
- No player-name lookup should be claimed unless an authorized, reliable provider endpoint is integrated and verified.
