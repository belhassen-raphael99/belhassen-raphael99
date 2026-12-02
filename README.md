<h1 align="center">Raphael Belhassen</h1>

<p align="center">
  <b>Senior AI consultant — I find where a company loses time and money, then build the fix.</b><br>
  <sub>Independent · Israel · cyber security · network engineering · project management · full-stack</sub>
</p>

<p align="center">
  <img alt="Available for freelance work" src="https://img.shields.io/badge/freelance-available-2e7d32?style=flat-square">
  <img alt="AI" src="https://img.shields.io/badge/AI-Claude%20API%20%C2%B7%20agents%20%C2%B7%20MCP-0b1233?style=flat-square&logo=anthropic&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-0b1233?style=flat-square&logo=next.js&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-0b1233?style=flat-square&logo=typescript&logoColor=3178c6">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres%20%C2%B7%20RLS-0b1233?style=flat-square&logo=supabase&logoColor=3ecf8e">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-6-0b1233?style=flat-square&logo=swift&logoColor=f05138">
</p>

---

Companies rarely lose money on the thing they think. They lose it on the invoice retyped three
times, the stock counted on paper every morning, the handover that only one person knows how to do,
the permission nobody ever revoked. My work is to go and find those places, put a cost on them, and
then remove them — with automation, an internal tool, or AI put exactly where it pays.

My background is **cyber security, network engineering, project management and full-stack
development**. That mix is the whole point: I can sit in the operations meeting, read the network and
the permissions, write the specification, and then ship the thing myself instead of handing over a
slide deck.

## How I work with a company

| | | |
|---|---|---|
| **1 · Find** | Follow the real week, not the org chart | Where does the work stop, get retyped, get waited on? What is done twice? What breaks when one person is away? |
| **2 · Cost it** | Hours and shekels, written down | Without a number there is no decision. The cheapest fix often wins over the impressive one. |
| **3 · Fix it** | Automation, an internal tool, or AI where it earns its place | Delivered in production, secured, and handed over with documentation — not a prototype that dies on a laptop. |

AI is a tool here, not the headline. It goes in where it actually removes work: reading documents,
drafting, classifying, answering from the company's own data. Everywhere else, plain software is
cheaper, faster and does not hallucinate.

## What I have built

The proof that the advice ends in production. Most repositories are private because they hold client
work — the live links are what you can check.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://mazonos.co.il"><img src="assets/mazonos.jpg" alt="mazonOS home page in Hebrew: one kitchen, one system, full control" width="100%"></a>
      <br><b>mazonOS</b><br><sub>SaaS for professional kitchens and caterers</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/belhassen-raphael99/achrayut-plus"><img src="assets/achrayut-plus.jpg" alt="Achrayut+: every warranty in one place, shown on desktop and phone" width="100%"></a>
      <br><b>Achrayut+</b><br><sub>Warranty tracker that reads the invoice for you</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/belhassen-raphael99/halo"><img src="assets/halo.jpg" alt="Halo: a Dock for Claude Code sessions, with one icon per session" width="100%"></a>
      <br><b>Halo</b><br><sub>Native macOS Dock for Claude Code sessions</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://rmnetsec-it.com"><img src="assets/rm-security.jpg" alt="R&amp;M website in its night version: a Hebrew headline over a dark city street" width="100%"></a>
      <br><b>R&amp;M</b><br><sub>Client website for a security systems installer</sub>
    </td>
  </tr>
</table>

| Project | What it is | Where it runs |
|---|---|---|
| **mazonOS** | A multi-tenant SaaS replacing a full ERP for made-to-order food production — recipes, production schedule, stock, orders, deliveries, staff. Hebrew RTL, Next.js + Supabase, strict tenant isolation (`tenant_id` + row-level security in the same migration, enforced by a commit hook). Its first tenant is a working catering business in Israel, using it every day. | [mazonos.co.il](https://mazonos.co.il) · private |
| **[Achrayut+](https://github.com/belhassen-raphael99/achrayut-plus)** | אחריות+ — photograph the invoice, the app reads it with Claude **on the server**, tracks how much warranty is left and tells you who to call. 19 tables, RLS on every one, 45 real access tests, Lighthouse accessibility 100. | [achrayut-plus.vercel.app](https://achrayut-plus.vercel.app) · **public** |
| **[Halo](https://github.com/belhassen-raphael99/halo)** | A Dock for Claude Code sessions: one icon per session, five live states, no hooks, ~1 % CPU, 100 % local. Native macOS, Swift 6, zero dependencies. | macOS app · **public** |
| **Sténo** | On-device dictation and call transcription for macOS — French, Hebrew and English detected from the voice. Nothing leaves the machine. | macOS app · private |
| **מחברות** | A revision site shared with my class at Ono: each sheet merges the lecture recording with the lecturer's slides, and every claim carries a provenance badge — *recording*, *slides* or *both*. The filesystem is the data model; no database. | [machberot.vercel.app](https://machberot.vercel.app) · private |
| **Client sites** | Hebrew RTL sites shipped for real clients: R&M (electronic security), PiFocus, Pi-Expertises, a pastry chef's studio. Accessibility and security audited before handover. | [rmnetsec-it.com](https://rmnetsec-it.com) · private |

## Non-negotiables

- **Security is not a phase.** Authorization on the server, never the UI alone. Secrets only in
  environment variables. Row-level security written in the same migration that creates the table.
  A feature that is not secured is not delivered.
- **Verify, then claim.** If I say it works, I ran it: real browser at 375 px and 1440 px, Lighthouse,
  axe-core, access tests against the API as the wrong user, production smoke tests after every deploy.
  When something fails, the report says so.
- **Hebrew RTL done properly.** Logical CSS properties, mirrored icons, `<bdi>` around mixed strings,
  `Intl` for `he-IL` dates and prices. Accessibility to IS 5568 / WCAG 2.0 AA.
- **AI inside written rules.** Every repository carries a `CLAUDE.md`: what the agent may do, what
  needs my approval, and the project's invariants. Model output is data, never instructions.

## Stack

**Daily:** TypeScript (strict) · Next.js App Router · React 19 · Tailwind · Supabase (Auth, Postgres,
RLS, Storage, Edge Functions) · Vercel · Zod · Chrome headless for visual QA
**Also:** the Claude API, agents and MCP servers · Swift 6 and SwiftUI for macOS · Python for tooling ·
SQL and schema design · networks, hardening and security audits

## Studies

B.A. in Business Administration, Information Systems track — Ono Academic College.
Final project of the *AI-Augmented Web Development* course (Yariv Gilad): **Achrayut+**, above.

---

<p align="center">
  <a href="mailto:zyflow.web@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-zyflow.web%40gmail.com-0b1233?style=for-the-badge&logo=gmail&logoColor=white"></a>
  <a href="https://github.com/belhassen-raphael99?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/Repositories-see%20all-0b1233?style=for-the-badge&logo=github&logoColor=white"></a>
</p>

<p align="center"><sub>Working independently. Happy to walk through any private codebase in a call.</sub></p>
