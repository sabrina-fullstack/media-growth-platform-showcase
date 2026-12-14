# Media Growth Platform

A full-stack analytics and SEO platform that helps a publisher grow traffic and
ad revenue across several WordPress news sites. It connects to Google data
sources in read-only mode, stores the history in its own database, audits the
sites, and turns findings into proposals that a human validates one by one —
it never changes a site on its own.

## Features

- **Unified dashboard** for search traffic, Discover, audience and ad revenue,
  per site or across all sites.
- **Two data modes**: a deterministic demo mode with synthetic data, and a real-data
  mode backed by Search Console, Google Analytics 4 and AdSense (read-only).
- **Automatic daily synchronisation** with catch-up after downtime, plus a manual
  refresh. Missing data is never invented: a gap stays a gap and is labelled.
- **SEO audit** with a scoring model: crawl, metadata, structured data, robots rules,
  images, speed and Core Web Vitals checks.
- **404 monitoring**: detects not-found pages that real visitors reach, verifies them
  live, separates target audience from other traffic and proposes redirects only when
  a reliable match exists.
- **Layout-shift (CLS) diagnosis**: measured in a local headless browser, with
  before/after testing of fixes on a copy of the page, never on the live site.
- **Ad delivery health report** to spot drops in ad delivery against the audience.
- **Change proposals with history**: every suggested correction is stored, approved or
  rejected explicitly, and traced.
- **Companion WordPress tooling** for image thumbnail optimisation, with backup and
  rollback plans.

## How it works

```mermaid
flowchart LR
  G1[Search Console] --> S[Daily sync]
  G2[Google Analytics 4] --> S
  G3[AdSense] --> S
  S --> DB[(PostgreSQL)]
  W[Site crawler and audits] --> DB
  DB --> API[Node.js / Express API]
  API --> UI[React dashboard]
  API --> P[Change proposals]
  P --> H{Human approval}
  H -- approved --> A[Applied manually, with backup and rollback plan]
  H -- rejected --> R[Recorded in history]
```

## Tech stack

TypeScript, Node.js, Express, React, Vite, Recharts, PostgreSQL, Docker and
Docker Compose, Google OAuth 2.0 (read-only scopes), Search Console / GA4 / AdSense /
PageSpeed APIs, headless-browser measurements (Playwright), PHP (WordPress
tooling), SQL migrations.

## Highlights

- **Safe by design**: read-only access to every external source, and no write action
  without an explicit, traced human approval.
- **Security practices**: OAuth tokens encrypted at rest, secrets kept outside version
  control, services bound to local interfaces only.
- **Automated tests**: 68 test cases across 7 suites, covering the audit engine,
  not-found matching, layout-shift diagnosis, delivery-health computation,
  OAuth handling and the proposal workflow.
- **Pluggable data layer**: the API reads data through an interface, so demo and
  real sources are interchangeable without touching the front end.
- **Data integrity**: no silent fill-in of missing values, with explicit empty states in the UI.
- **Documented engineering**: architecture notes, development plan, backup and
  rollback plans, and a test journal.
- **Versioned database schema** with incremental SQL migrations.

## Screenshots

Dashboard in demo mode (all figures are fictitious; site names replaced by "Site A/B/C"):

![Dashboard](screenshots/01-dashboard-demo.png)

All screenshots are in the [`screenshots/`](screenshots/) folder.

## Private repository – demo on request

The source code of this project is kept in a **private repository**: it is built on
a publisher's real analytics and revenue data, and contains operational details that
cannot be made public. A live walkthrough or a demo is available on request —
contact me through my GitHub profile.

## License

Copyright (c) 2026 sabrina-fullstack. **All rights reserved.**

No permission is granted to use, copy, modify, merge, publish, distribute,
sublicense or sell any part of this repository without prior written consent
from the copyright holder.
