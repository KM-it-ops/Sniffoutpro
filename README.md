# SniffOutPro

Authorized, local-first vulnerability assessment: a **Tauri desktop scanner** for your own machine or a target you are allowed to test, plus a **Next.js dashboard** for history, reports, and organizations.

**Rules that are built into the product:** the desktop app runs with no account and keeps its database on your computer; the website never scans a network; scans never exploit a target; every scan stores an authorization record (targets + consent + timestamp).

[![CI](https://github.com/KM-it-ops/Sniffoutpro/actions/workflows/ci.yml/badge.svg)](https://github.com/KM-it-ops/Sniffoutpro/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6)
![Tauri](https://img.shields.io/badge/Tauri-desktop-24C8DB)
![Next.js](https://img.shields.io/badge/Next.js-app-000000)

---

## What it does

- **Desktop scanner (Tauri).** Pick authorized targets, confirm consent, and run a scan. A built-in **lab fixture** gives a safe sample scan with no Nmap and no account; turn it off for a live scan (requires [Nmap](https://nmap.org/) installed). Optional `nuclei` uses only safe `cve`/`misconfig` templates. No exploitation.
- **Findings.** Hosts, services, TLS/cipher probes, CVE correlation, risk scoring, and scan-to-scan diffs. Three intensity levels: light, standard, deep (mapped to nmap profiles in [`docs/SCANNING.md`](docs/SCANNING.md)).
- **Schedules with consent.** Scheduled jobs run only when a stored consent record covers their targets; private/loopback ranges require the explicit override.
- **Web dashboard (Next.js).** Scan history, reports (client, template, PNG logo, PDF export), and organizations (admin invites members by email; each org sees only its own scans). Cloud sync is optional and uses Supabase auth.
- **Local database.** `pnpm local` starts Postgres (Docker) and applies migrations — no connection string to fill in.

## Run it

```bash
pnpm install
pnpm turbo run typecheck lint test

# desktop scanner (http://127.0.0.1:1420/)
pnpm --filter @sniffoutpro/desktop dev

# local web dashboard (http://127.0.0.1:3000/) — starts Postgres + migrations
pnpm local

# package an unsigned Windows installer
pnpm package:desktop
```

Read [`docs/USER-GUIDE.md`](docs/USER-GUIDE.md) for consent, schedules, sync, reports and organizations, and [`docs/SCANNING.md`](docs/SCANNING.md) before any live scan. A signed installer is waiting on a Windows code-signing certificate.

## Architecture

| Layer | Location | Responsibility |
| --- | --- | --- |
| Desktop agent | `apps/desktop` + `packages/scan-rust` | Run scans, local SQLite storage, UI |
| Scan engine | `packages/scan-engine` | Target parsing, nmap XML parsing, CVE correlation, risk scoring, diffs, progress events |
| API | `packages/api` | tRPC routers and subscriptions |
| Web | `apps/web` | History, topology, reports, organizations |
| Data | `packages/db` | Drizzle schema and migrations |

Dependency direction is `apps/* → packages/*` only, enforced by `eslint-plugin-boundaries` in CI. See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and the ADRs in [`decisions/`](decisions/).

## Tests and CI

- `pnpm turbo run typecheck lint test` — TypeScript/Vitest across packages.
- **Coverage thresholds on the scan engine:** lines ≥ 85%, branches ≥ 80% (enforced in CI).
- Playwright end-to-end tests for the web app.
- Rust job: `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test`.
- CI uses fixture XML/JSON — never a real network scan.

## Repository layout

```
apps/desktop        Tauri scanner, local database, no account
apps/web            Next.js dashboard: history, reports, organizations
packages/scan-engine  parsing, correlation, scoring, diffs
packages/scan-rust    nmap/nuclei subprocess + probes
packages/api        tRPC routers
packages/db         Drizzle schema + migrations
docs/               user guide, scanning rules, architecture
decisions/          ADRs (scan engine, tier flags, agent model)
```

## Limits and known gaps

- Desktop is **single-user, local-first**; multi-user organizations need a Supabase project (steps in the user guide).
- A signed installer is not available yet.
- Paid checkout and public cloud sign-up are intentionally not part of the base app.
- Nuclei integration is optional and limited to safe templates.
- Reports are PDF-oriented; no scheduled email delivery.

## Author

Mahmoud Al Kurdi — [Portfolio](https://km-it-ops.github.io/) · [LinkedIn](https://www.linkedin.com/in/mahmoud-al-kurdi-it/) · CompTIA Security+ · B.S. in Information Technologies, Cybersecurity concentration, SNHU
