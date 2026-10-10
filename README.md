<h1 align="center">Raphael Belhassen</h1>

<p align="center">
  <b>I ship production software for real businesses — in Hebrew, right-to-left, on a deadline.</b><br>
  <sub>Full-stack web · Next.js · Supabase · Vercel · Israel</sub>
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-0b1233?style=flat-square&logo=next.js&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-0b1233?style=flat-square&logo=react&logoColor=61dafb">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-0b1233?style=flat-square&logo=typescript&logoColor=3178c6">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres%20%C2%B7%20RLS-0b1233?style=flat-square&logo=supabase&logoColor=3ecf8e">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-6-0b1233?style=flat-square&logo=swift&logoColor=f05138">
  <img alt="Vercel" src="https://img.shields.io/badge/Vercel-deployed-0b1233?style=flat-square&logo=vercel&logoColor=white">
</p>

---

Most of what I build runs in Hebrew, right-to-left, for people who are not developers: a caterer
scheduling tomorrow's production, a household looking for a warranty, a class revising for an exam.
That constraint shapes everything — logical CSS properties instead of `left`/`right`, accessibility
to IS 5568 / WCAG 2.0 AA, row-level security on every table, and interfaces that have a real empty
state, loading state and error state, not just the happy path.

## What I'm building

| Project | What it is | Where it runs |
|---|---|---|
| **mazonOS** | A multi-tenant SaaS that replaces a full ERP for made-to-order food production — recipes, production schedule, stock, orders, deliveries, staff. Hebrew RTL, Next.js + Supabase, strict tenant isolation (`tenant_id` + RLS in the same migration, enforced by a commit hook). Its first tenant is a working catering business in Israel, using it every day. | [mazonos.co.il](https://mazonos.co.il) · private repo |
| **[Achrayut+](https://github.com/belhassen-raphael99/achrayut-plus)** | אחריות+ — photograph the invoice, the app reads it with Claude on the server, tracks how much warranty is left and tells you who to call. 19 tables, RLS on every one, 45 real access tests, Lighthouse accessibility 100. | [achrayut-plus.vercel.app](https://achrayut-plus.vercel.app) · **public** |
| **[Halo](https://github.com/belhassen-raphael99/halo)** | A Dock for Claude Code sessions: one Apple-style icon per session, five live states, no hooks, ~1 % CPU, 100 % local. Native macOS, Swift 6, zero dependencies. | macOS app · **public** |
| **Sténo** | On-device dictation and call transcription for macOS — French, Hebrew and English detected from the voice. A Handy fork, nothing leaves the machine. | macOS app · private repo |
| **מחברות** | A revision site I share with my class at Ono: each sheet merges the lecture recording with the lecturer's slides, and every claim carries a provenance badge — *recording*, *slides* or *both*. Filesystem as the data model, no database. | [machberot.vercel.app](https://machberot.vercel.app) · private repo |
| **Client sites** | Hebrew RTL marketing sites shipped for real clients: R&M (electronic security), PiFocus, Pi-Expertises, a pastry chef's studio. Accessibility and security audited before handover. | [rmnetsec-it.com](https://rmnetsec-it.com) · private repos |

## How I work

- **Security is not a phase.** Authorization on the server, never the UI alone. Secrets only in
  environment variables. RLS on every business table, written in the same migration that creates it.
  A feature that is not secured is not shipped.
- **Verify, then claim.** If I say it works, I ran it: real browser at 375 px and 1440 px, Lighthouse,
  axe-core, access tests against the API as the wrong user, production smoke tests after every deploy.
- **Hebrew RTL properly.** Logical properties only, mirrored icons, `<bdi>` around mixed strings,
  `Intl` for `he-IL` dates and prices. Not a `direction: rtl` on the body and hope.
- **AI inside written rules.** Every repository carries a `CLAUDE.md`: what the agent may do, what
  needs my approval, and the project's invariants. Model output is data, never instructions.

## Stack

**Daily:** TypeScript (strict) · Next.js App Router · React 19 · Tailwind · Supabase (Auth, Postgres,
RLS, Storage, Edge Functions) · Vercel · Zod · Playwright/Chrome headless for visual QA
**Also:** Swift 6 and SwiftUI for macOS · Python for tooling · SQL and schema design · the Claude API

## Studies

B.A. in Business Administration, Information Systems track — Ono Academic College.
Final project of the *AI-Augmented Web Development* course (Yariv Gilad): **Achrayut+**, above.

---

<p align="center">
  <a href="mailto:zyflow.web@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-zyflow.web%40gmail.com-0b1233?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://github.com/belhassen-raphael99?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/Repositories-see%20all-0b1233?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

<p align="center"><sub>Most repositories here are private because they hold client work. The live links above are the proof — and I am happy to walk through any codebase in an interview.</sub></p>
