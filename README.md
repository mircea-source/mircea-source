# Hi, I'm Mircea 👋

I'm a QA Automation Engineer. Most of my work is end-to-end test automation
with **Playwright and TypeScript**: suites for web apps with several user roles,
run in parallel and in CI, with reports the whole team can read.
I also write manual QA reports for tickets, and I build small tools
when the testing workflow needs one.

## 🧰 Tech I work with

**Testing**
- Playwright Test (E2E, multi-role projects with setup and saved sessions, parallel workers)
- API checks with Playwright's request context, Postman collections
- Test data with Faker, sign-in flows with email OTP (Gmail API) and TOTP (otplib)
- Reporting: Playwright HTML report

**Languages**
- TypeScript, JavaScript (Node.js)
- PHP
- HTML, CSS

**CI/CD**
- GitHub Actions: install, run the Playwright suite, upload the HTML report as an artifact
- npm, dotenv-based environment config (local / CI)

**Web & tools**
- React, Vite, Next.js, Tailwind CSS, shadcn/ui, Vitest
- Node.js with Express and Fastify, SQLite
- PHP with Composer, WordPress themes
- Firefox WebExtensions
- Git, GitHub, ClickUp

## ✨ Highlights

- **E2E suite for a healthcare web app.** Playwright + TypeScript tests for a
  practitioner portal and a patient portal: email OTP sign-in read through the
  Gmail API, page-level helpers, parallel workers, API checks, and a GitHub
  Actions workflow that publishes the HTML report.
- **Multi-role test suites for several other web apps.** Separate Playwright
  projects per role (admin, provider, practitioner and others), shared sign-in
  setup, CSV-driven test data and TOTP-based two-factor sign-in.
- **[playwright-report-viewer](https://github.com/mircea-source/playwright-report-viewer)**:
  a small Node.js/Express web app that lists Playwright reports, charts monthly
  results (passed / failed / flaky / skipped) and opens any report, trace and
  attachment from any device on the local network.
- **[Playwright-In-Run-Asset-Cache](https://github.com/mircea-source/Playwright-In-Run-Asset-Cache)**:
  an opt-in, in-memory cache for static assets during a local Playwright run,
  giving tests the caching a real browser would do. Off by default and never on in CI.
- **[search-site-excluder](https://github.com/mircea-source/search-site-excluder)**:
  a Firefox extension (desktop and Android) that removes chosen sites from
  search results on Google, Bing, DuckDuckGo and others.
