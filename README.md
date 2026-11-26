# THE HUSTLERS — team platform

A full-stack team platform and public website for **THE HUSTLERS**, an amateur basketball team in Athens.
Live at **https://the-hustlers-athens.vercel.app** (Greek interface).

The source code is private; this page describes the project. The screenshots use demo players.

| Matchday (team area) | Player profile (public) |
|---|---|
| ![Matchday: attendance with a 12-player cap and a waiting list](images/matchday.jpg) | ![A player's profile with season averages](images/player-profile.jpg) |

## What it does

- **Public site:** roster and player profiles, fixtures and results with box scores, team and player stats split by
  competition (League, Cup), league standings and our Cup group, all read from the league's public pages.
- **Matchday:** members answer each game; the first 12 are in, the rest queue on a waiting list that promotes in order
  when someone drops out, with email when a place opens. Reminders go out on a schedule outside quiet hours.
- **Hustlers Lab:** team analytics from published box scores (ratings, shooting and rebounding rates, trends, home/away,
  last-game comparison) and per-player tables, every number with the number of games behind it.
- **Playbook:** plays drawn on an SVG half court and animated step by step; an admin editor with drafts, export and import.
- **Stats pipeline:** import from the league site (no API: HTML parsing), review, then publish; post-match sync,
  history import wizard, manual entry, rule-based match reports.
- **Finances:** an append-only ledger with monthly fees for players who played that month, extra charges, payments
  allocated oldest-first, reversals, a player view and an admin dashboard with an audited CSV export.
- **Admin:** players and invitations (no public sign-up), roles, matches, announcements with attachments, trainings,
  automations, audit log.

## Stack

Next.js 16 (App Router, Cache Components) · TypeScript strict · React 19 · Tailwind CSS 4 · Supabase (Postgres, Auth,
Storage, RLS, pg_cron) · Recharts · Zod · Vitest + PGlite · Playwright · Vercel + Supabase, both on free plans.

## Architecture

```
Browser ──► Next.js on Vercel
             ├─ Server Components → Supabase with the member's JWT (row-level security enforced)
             ├─ Server Actions → Zod validation → Postgres functions (SECURITY DEFINER, explicit role checks)
             └─ /api/jobs/tick (shared secret) → service-role client, server-only
Supabase
  ├─ Postgres: RLS on every table, atomic SQL functions, append-only audit log
  ├─ pg_cron + pg_net: a tick every 15 minutes runs due jobs (reminders, sync, standings, monthly fees)
  ├─ Auth: invitations, set password, recovery
  └─ Storage: public player photos, private attachments behind signed URLs
```

## Security and correctness

- **Authorization lives in the database.** Every table has row-level security; anonymous visitors read only `public_*`
  views with whitelisted columns; a hidden button is never the protection. A documented security review lists every
  finding and accepted risk.
- **Races are settled in SQL.** Attendance capacity and waiting-list promotion, ledger postings and stat imports each run
  in one Postgres function, in one transaction, with row or advisory locks. Tests fire 20 answers at once and check that
  exactly 12 get in.
- **Money is exact.** `numeric(10,2)` in SQL, integer cents in TypeScript, no floats; corrections are reversal entries,
  never updates or deletes.
- **Missing stats stay missing.** `NULL` is never `0`; each average counts only the games that recorded it.
- **Defence in depth on the edge:** a strict CSP, HSTS, framing denied, rate-limited sign-in and job endpoints.

## Testing

- **Vitest** for pure logic: parsers, metrics, finance math, attendance rules, i18n.
- **PGlite** (Postgres in WebAssembly) runs every migration and tests RLS, functions and the ledger in-process: no
  Docker needed in CI.
- **Real Supabase** (local stack) for true concurrency, PostgREST and Auth.
- **Playwright** end-to-end on five projects: 1440, 768, 390 and 375 in Chromium, plus WebKit at 390 for every iPhone
  browser; every test fails on a console error or a sideways scroll, and an axe-core scan checks WCAG 2.1 AA.
- **Production smoke tests** after each deploy, read-only.

## How we worked

Every change started from a card on a Trello board, went through a branch and a pull request titled with the card
number, and left a changelog entry, a test record and, for a decision, a decision record. Releases go from `develop` to
`main` with a merge commit; Vercel deploys `main`.

## Who built what

- **Nikos Pagidas** ([@Trapilaos](https://github.com/Trapilaos)): automations (job runner, reminders, email), finances
  (ledger, monthly fees, dashboard and export), competitions and standings, and the release work: test suite on every
  viewport, accessibility, performance, production deploy and smoke tests.
- **Agis Betsis** ([@Agis24](https://github.com/Agis24)): the public site and team area, players and Matchday, the stats
  pipeline and the Lab, the Playbook, trainings, and the security review.

Both of us worked across the whole stack.
