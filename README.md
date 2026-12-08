<div align="center">

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="hybrid/hero-m-light.svg">
  <source media="(max-width: 600px)" srcset="hybrid/hero-m-dark.svg">
  <source media="(prefers-color-scheme: dark)" srcset="hybrid/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="hybrid/hero-light.svg">
  <img alt="Raghavan Arumugam, full-stack developer. JavaScript, TypeScript and Python. Available now in India." src="hybrid/hero-dark.svg" width="936">
</picture>

[**LinkedIn**](https://www.linkedin.com/in/raghavan772k/) &nbsp;·&nbsp; [**Email**](mailto:raghavan772k@gmail.com)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hybrid/d1-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="hybrid/d1-light.svg">
  <img alt="" src="hybrid/d1-dark.svg" width="936">
</picture>

## About

Full-stack developer, strongest on the backend (TypeScript, Fastify, Next.js), with about 3 years of experience. Over the past year I worked on a media and product-directory platform, including its rebuild: typed APIs on DynamoDB, Redis caching, Typesense search and SEO-ready Next.js, with automated tests. I am looking for full-stack or backend roles at product companies and startups, based in Coimbatore, India and open to remote, where I can keep building hands-on. Available to join immediately. My employer's code is private, so the work below is summarised without internal detail.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="hybrid/term-m-light.svg">
  <source media="(max-width: 600px)" srcset="hybrid/term-m-dark.svg">
  <source media="(prefers-color-scheme: dark)" srcset="hybrid/term-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="hybrid/term-light.svg">
  <img alt="Terminal: whoami prints raghavan-arumugam, full-stack developer. cat focus.txt prints typescript, fastify, next.js, tests." src="hybrid/term-dark.svg" width="936">
</picture>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="hybrid/stats-m-light.svg">
  <source media="(max-width: 600px)" srcset="hybrid/stats-m-dark.svg">
  <source media="(prefers-color-scheme: dark)" srcset="hybrid/stats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="hybrid/stats-light.svg">
  <img alt="Home page rebuild results, lab measurements: Lighthouse mobile 43 to 93, LCP 13.2 to 1.96 seconds, total blocking time 956 to 96 milliseconds." src="hybrid/stats-dark.svg" width="936">
</picture>

<sub>Home page, Lighthouse lab test (mobile), 3-run median on one machine. A team rebuild: the old site was measured on production, the new one on a test host.</sub>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hybrid/d2-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="hybrid/d2-light.svg">
  <img alt="" src="hybrid/d2-dark.svg" width="936">
</picture>

## Experience

### Software Developer, a home-improvement technology company
Dec 2025 to Dec 2026 · Fastify, TypeScript, DynamoDB, Redis, Typesense, Next.js
- Built Fastify and TypeScript API modules (magazine, product, media, company) and contributed to the Next.js web and admin apps of a platform rebuild.
- Wrote or first added about 260 test files across the backend and web repos, and the web repo's CI quality gate: format, lint, type check, tests and build on every push and pull request.
- Set up the web repo's documentation: 14 architecture decision records and the deploy and rollback runbooks. Reviewed pull requests for a small team.

### Graduate Engineer Trainee, then Associate Software Engineer, Hexaware
Mar 2022 to Jun 2024 · Spryker (PHP/Symfony), Vue.js, Java with Adobe Experience Manager
- Built search, filter and CSV export features for a B2B dealer portal on Spryker, and contributed to a Python AWS Lambda API that served its frontend.
- Contributed Vue.js UI components built from Figma designs, including reusable and sort/filter components.
- Built Adobe Experience Manager dialogs, Sling Models and components in Java for an enterprise brand website.

Jul 2024 to Nov 2025: full-time study for an ME in Applied Electronics (completed Aug 2026).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hybrid/d3-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="hybrid/d3-light.svg">
  <img alt="" src="hybrid/d3-dark.svg" width="936">
</picture>

## Selected work

> ### Platform rebuild: performance and SEO
> **Result:** home page mobile Lighthouse 43 → 93, LCP 13.2 s → 1.96 s, total blocking time 956 ms → 96 ms (lab tests, home page, team rebuild).
> - Worked on page performance: per-page JavaScript budgets, enforced by an automated test.
> - Contributed to faster server-side data loading and lighter pages, with less unused JavaScript sent to the browser.
> - Worked on technical SEO: sitemaps, robots rules and JSON-LD.
>
> `Next.js` `TypeScript` `SSR` `SEO` `Vitest`

> ### Search, caching and data access
> **Result:** district and city product search, cached reads and rate-limited APIs on Fastify, DynamoDB and Redis.
> - Created the Typesense product index, with district and city facets and location URL resolution.
> - Set up Redis (ioredis) and contributed to the shared cache and rate-limit plugin, and added a 503 response when Redis is down on the assistant API routes.
> - Replaced an N+1 lookup with batch reads, and closed a race condition with atomic DynamoDB transactions.
>
> `Fastify` `DynamoDB` `Redis` `Typesense`

> ### Admin access control and audit trail
> **Result:** role-based permissions and audit logging for an admin API, designed and implemented end to end but not shipped.
> - DynamoDB-backed roles with a short cache and invalidation, and role guards on 29 admin routes.
> - Audit log of table changes, soft delete with a recovery area, and the matching admin screens.
> - Related security work: per-account login locking on a learning-platform API, and a magazine front end moved from local-storage tokens to httpOnly cookies.
>
> `Fastify` `DynamoDB` `Next.js`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hybrid/d4-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="hybrid/d4-light.svg">
  <img alt="" src="hybrid/d4-dark.svg" width="936">
</picture>

## Skills

- **Languages:** TypeScript, JavaScript, Python (PCAP-certified)
- **Backend:** Node.js, Fastify, REST APIs
- **Frontend:** Next.js (SSR, SEO), React, Tailwind CSS
- **Data and search:** DynamoDB, Redis, Typesense
- **AWS:** DynamoDB, S3 and CloudFront, SES, Lambda; Terraform for DynamoDB tables
- **Testing and tools:** Vitest, Git, CI quality gate (GitHub Actions)
- **Also familiar with:** Vue.js, Docker

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hybrid/grille-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="hybrid/grille-light.svg">
  <img alt="" src="hybrid/grille-dark.svg" width="936">
</picture>
