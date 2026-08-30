# 360 Pura Vida

Production-oriented bilingual website foundation for a private Costa Rica travel, relocation and property concierge. The public experience is complete; external business systems remain safely configuration-gated.

## What is included

- English and Spanish routes with persistent language choice and hreflang metadata
- Homepage, Private Travel, Relocation, Properties, property detail, About and Contact
- Client Login handoff and clearly marked My 360 demonstration dashboard
- Contextual WhatsApp links driven by one environment variable
- Consultation scheduling boundary, contact form states and analytics event contract
- PayPal-ready payment capability contract; card and bank transfer intentionally provider-neutral
- Draft Privacy, Terms and Cookie pages marked for legal review
- Responsive layouts, semantic structure, keyboard focus, reduced-motion support and sample-content disclosures
- Sitemap, robots, canonical metadata and Open Graph/X preview

## Local setup

1. Use Node.js 22.13 or later.
2. Run `npm install`.
3. Copy `.env.example` to `.env.local` and add only verified values.
4. Run `npm run dev` and open the Local URL printed by the server.

Quality commands:

```sh
npm run lint
npm run typecheck
npm test
npm run build
```

## Architecture

- `app/[locale]/[[...slug]]` is the localized route boundary. Adding a language does not require duplicating page components.
- `components/site-pages.tsx` holds composable narrative surfaces and interaction states.
- `lib/site-config.ts` centralizes public configuration and contextual WhatsApp URLs.
- `lib/domain.ts` defines the strict core model for future persistence.
- `lib/payments.ts` exposes provider boundaries without collecting card data.
- `lib/analytics.ts` provides one typed event vocabulary for GA4, Meta Pixel or another consent-aware layer.

## External integrations

WhatsApp, scheduling, analytics and PayPal are disabled or degrade safely until their environment variables are present. PayPal order creation/capture must be server-side and authenticated. Never expose `PAYPAL_CLIENT_SECRET`. Credit-card processing must be delegated to a PCI-compliant provider and must not store full card numbers or CVV.

The contact UI validates and demonstrates success locally. Before launch, connect it to a server endpoint with schema validation, CSRF/origin checks, rate limiting, abuse protection and privacy-compliant retention.

## Authentication and My 360

The portal is a public **demo only** and is excluded from indexing. Before real client data exists, connect a maintained identity provider or the deployment platform's supported auth mechanism. Enforce authorization server-side for every project, document and payment record; do not rely on hidden navigation. Sensitive files should use private object storage with short-lived signed URLs and an audit trail.

## CMS and data

For the MVP, keep public content in a headless CMS and operational/client data in a transactional database. Preserve `sample | verified | archived` editorial statuses so invented content cannot accidentally become public. D1/R2 can be added through the Sites capability configuration when real persistence and uploads are approved.

## Deployment

1. Replace `NEXT_PUBLIC_SITE_URL` and update the generated `public/robots.txt` / `public/sitemap.xml` domain.
2. Configure verified WhatsApp, scheduling, analytics and payment values in the hosting environment.
3. Replace all SAMPLE/DEMO properties and testimonials or keep the disclosures visible.
4. Complete legal entity details and obtain qualified Costa Rican legal review.
5. Connect secure authentication and contact delivery before accepting real client data.
6. Run the full quality commands, then deploy through OpenAI Sites.

## Launch checklist

- Replace temporary editorial photography and record its licensing/attribution.
- Verify business name, address, phone, social profiles and authorized professional wording.
- Verify every property record, availability, price, map privacy and Property ID.
- Add consent mode before enabling analytics or non-essential cookies.
- Run WCAG 2.2 AA audit with keyboard, screen reader and real devices.
- Run dependency and application security review; configure CSP for final image and integration domains.
