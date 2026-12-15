# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary users are prospective clients, collaborators, and employers evaluating Glenn's work and deciding whether to initiate contact.

## Product Purpose

This site presents Glenn Sheppard's software and web development capabilities through concise profile context and concrete project examples, then makes direct outreach simple and immediate.

Success means qualified visitors can quickly understand fit and confidently start a conversation.

## Positioning

A concise, real-project portfolio that proves capability through shipped work examples and direct contact rather than marketing claims.

## Operating Context

Visitors evaluate Glenn via one scrolling page with clear sections (About, Projects, Contact), inspect linked public work, and decide whether to reach out by email or social profile.

## Capabilities and Constraints

- Single-page flow combining About, Projects, Contact, and footer/social links.
- Data-driven content authored in `src/content/` rather than hardcoded page copy.
- Real project entries and direct contact email are core content, not placeholders.
- Google Analytics 4 runs only in production when `PUBLIC_GA_MEASUREMENT_ID` is set; local development analytics are disabled.
- The site does not send personally identifiable information to GA4.
- Existing repository and deployment setup (Astro static generation with Netlify) is an operational constraint for ongoing changes.

## Brand Commitments

- Personal developer identity: "Glenn Sheppard | Developer".
- Voice should stay direct, concise, and professional.
- Existing social profile links (X/Twitter, LinkedIn, GitHub) are part of the public identity footprint.

## Evidence on Hand

- Site-level purpose and privacy statements: `README.md`.
- Deployed domain and sitemap integration: `astro.config.mjs`.
- Production hosting and build contract: `netlify.toml`.
- Core page structure: `src/pages/index.astro`.
- Authoritative user-facing copy and contact details: `src/content/**`.
- Project proof artifacts and links: `src/content/projects/*.json`.

No testimonials, pricing, quantified outcome metrics, or third-party endorsements are currently documented in-repo.

## Product Principles

1. Prove with real work: prioritize concrete shipped examples over claims.
2. Minimize friction to contact: keep the path from evaluation to outreach obvious and immediate.
3. Keep content truthful and maintainable: preserve data-driven source-of-truth content in `src/content/`.
4. Preserve trust through privacy clarity: maintain explicit analytics boundaries and no-PII handling.
5. Optimize for fast comprehension: structure information so visitors can assess fit quickly.

## Accessibility & Inclusion

WCAG 2.2 AA is required.
