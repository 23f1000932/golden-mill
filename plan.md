# Golden Flour and Oil Mill: Delivery Plan

**Assumptions:** one full-stack developer, ~6 productive hours/day, 5-day weeks, access to the mill owner for 2 to 3 short sessions per phase, and one real low-end Android phone for testing. Estimates are in **working days** (d). Each phase ends in a deployable build on staging, and Phases 1 and 4 involve real mill use.

| Phase | Scope | Estimate |
|---|---|---|
| 0 | Foundations: repo, infra skeleton, auth | 6 d |
| 1 | **MVP:** rates + billing + customers + offline | 30 d |
| 2 | Staff, attendance, leave, work log | 14 d |
| 3 | Reports, settings, polish, Hindi completion | 18 d |
| 4 | Hardening, pilot and launch | 19 d |
| | **Total** | **87 d ≈ 17.5 weeks; plan ~21 weeks with a 20% buffer** |

## Phase 0: Foundations (6 d)

**Tasks, in order**
1. Monorepo scaffold, tooling (ruff, mypy, eslint, prettier, pre-commit), Makefile (0.5 d)
2. Docker + docker-compose (api, db, nginx, migrate), `.env.example`, config via pydantic-settings, structured logging, `/healthz` `/readyz` (1 d)
3. SQLAlchemy base, Alembic, first migration (users, refresh_tokens, business_settings, audit_log), audit helper (1 d)
4. Auth: PIN hashing, login, refresh rotation with reuse detection, lockout, RBAC dependencies, `/me` (1.5 d)
5. Web scaffold: Vite + Tailwind + PWA plugin, app shell, bottom tab bar, i18n `t()`, API client with token refresh, generated types, login screen (1.5 d)
6. CI (lint, tests, build) + staging deploy over SSH + TLS via certbot + Sentry wired (0.5 d)

**Depends on:** VPS, domain, GitHub repo.
**Acceptance:** login works end-to-end on a phone over HTTPS on staging; wrong-PIN lockout works; the CI pipeline is green; staging deploys from `main`; the owner user is seeded via a one-off command.
**Testing:** auth unit and integration tests (rotation, reuse, lockout, role denial), Playwright login smoke test.

## Phase 1: MVP: rates + billing + customers (30 d)

**Tasks, in order**
1. Services, rates models/migrations/API (immutable rates trigger, today's rate resolution, carry-forward, confirm), seed services (2 d)
2. Rates screen (view, edit sheet, confirm, history) (1.5 d)
3. Customers: models, API, trigram search, opening balance, ledger entries, balance cache (3 d)
4. Billing core: money functions with shared fixtures, bill sequence, `POST /bills`, payments + allocations, ledger posting, walk-in credit rule, idempotency (4 d)
5. New Bill screen: service tiles, `NumberPad`, live amount, customer picker, payment chips, save (4 d)
6. Bill preview, print CSS (58/80/A5), PDF endpoint with Devanagari font, WhatsApp share (3 d)
7. Bills list, edit (with revision/If-Match), cancel (with refund rules), audit view for a bill (3 d)
8. Customer list, detail, ledger, collect payment with oldest-first allocation, add/edit customer (2.5 d)
9. Offline: service worker, read cache, outbox, `/sync/push` `/sync/pull`, provisional numbers, sync pill, needs-attention list (4 d)
10. i18n for all MVP screens (Hindi translation first pass) (1.5 d)
11. MVP E2E suite, staging data seed, usability session #1 with the owner (1.5 d)
12. Fixes from the session (buffer, included in the above estimates) (0 d)

**Depends on:** Phase 0 done. Task 4 depends on 1 and 3. Task 5 depends on 4. Task 9 depends on 4 to 8.
**Acceptance criteria**
- A walk-in cash bill is created in **under 30 s** by a new user in the usability test, and a credit bill for a saved customer in under 45 s.
- The server rejects wrong amounts, and a rate change never alters an old bill (automated test).
- 50 parallel bill creations produce 50 unique gapless numbers.
- A customer's balance always equals the ledger sum, and part-payment and later collection allocate correctly.
- Bills made in airplane mode appear after reconnect with real numbers, with no duplicates after repeated retries.
- Edit and cancel require a reason and appear in the audit trail with before/after.
- Bill prints correctly on thermal 58/80 and A5, and shares on WhatsApp in Hindi.
**Testing needs:** property tests for money, concurrency test, idempotent replay, ledger scenarios (part pay, advance, cancel with payment), sync partial failure, Playwright offline E2E at 3G throttle, manual print on a real printer.
**Estimate:** 30 d.

## Phase 2: Staff and attendance (14 d)

**Tasks, in order**
1. Staff and users linking (optional app login), staff API + screens (1.5 d)
2. Attendance API: self check-in/out, owner/manager mark, bulk "all present", unique-per-day rules (3 d)
3. Attendance UI: staff big-button view, owner day sheet with P/½/A toggles (2.5 d)
4. Monthly summary API and UI (payable days, daily-wage amount) (1.5 d)
5. Leaves: request, approve/reject, auto-fill attendance (2 d)
6. Work types and work log API + UI (2.5 d)
7. Offline queue for attendance and work log + Hindi strings + E2E (1 d)

**Depends on:** Phase 1 (auth, sync infrastructure). Task 3 depends on 2. Task 4 depends on 2 and 5.
**Acceptance criteria**
- A staff member checks in with one tap (under 5 s) including offline, and a duplicate tap never creates a second record.
- The owner marks 8 staff in under 20 s ("all present" + 1 exception).
- The monthly summary matches a hand-calculated month for a test fixture (including half days, approved leave, weekly offs).
- Staff can only see and edit their own records, with role tests proving it.
- Work log entries link to staff, date and shift, and the daily total kg per service is correct.
**Testing needs:** RBAC matrix tests, date-boundary tests (IST midnight, month ends), leave-overlap tests, offline attendance E2E.
**Estimate:** 14 d.

## Phase 3: Reports and polish (18 d)

**Tasks, in order**
1. Report queries and APIs: daily collection, dues (with aging), weight processed, attendance summary; indexes reviewed with `EXPLAIN` (4 d)
2. Report screens, `BarList`, period selector (2 d)
3. PDF and Excel exports (WeasyPrint templates, openpyxl) and share (3 d)
4. Settings: business details, logo, bill format with live preview, permissions toggles, users and roles, backup status, full-data export (3 d)
5. WhatsApp dues reminder messages, customer statement share (1 d)
6. Hindi completion and native-speaker review of every string and bill layout (2 d)
7. Performance pass against the budget (bundle analysis, lazy routes, Lighthouse CI gate) (2 d)
8. UX polish from usability session #2 at the mill (empty/error states, copy, large-text checks) (1 d)

**Depends on:** Phase 1 and 2 data. Task 3 depends on 1. Task 7 depends on all screens.
**Acceptance criteria**
- Daily collection totals equal the sum of bills and payments for the day in a reconciliation test (cash + UPI + credit given − refunds).
- Dues report equals the sum of all customer balances.
- PDF and Excel open correctly on Android and a laptop with Hindi text intact.
- Lighthouse CI passes the budget (≤ 120 KB critical JS gzip, LCP ≤ 3.5 s on throttled 3G).
- Hindi and English key parity is enforced in CI, and the owner signs off Hindi text.
**Testing needs:** report reconciliation tests on a seeded 3-month dataset (~5,000 bills), export snapshot tests, performance regression CI, accessibility checks at 200% font scale.
**Estimate:** 18 d.

## Phase 4: Hardening and launch (19 d)

**Tasks, in order**
1. Security review: threat-model walkthrough, ZAP baseline, header/CSP check, dependency audit, secrets audit, DB role privileges, rate-limit tests (2 d)
2. Load and soak tests (k6), slow-query review, connection pool tuning, Nginx limits (2 d)
3. Backups: nightly encrypted dump to off-site, retention, **restore drill into scratch DB**, backup-status in Settings, alerts (2 d)
4. Monitoring and alerts: Sentry releases, uptime monitor, disk/RAM alerts, log rotation, runbook (2 d)
5. Production pipeline: tag-based deploy, health-check gating, automatic rollback, migration safety check (2 d)
6. Data onboarding: import customer list and opening udhaar balances from the paper register (CSV importer script + owner check) (1 d)
7. Training: Hindi one-page picture guide and a 3-minute screen-recorded video per role; one on-site training session (2 d)
8. **Pilot:** 5 working days running the app alongside the paper register; daily reconciliation of both (5 d)
9. Fix pilot findings, final regression, go-live (3 d, includes the buffer)

**Depends on:** Phases 1 to 3 complete. Task 8 depends on 3, 5, 6, 7.
**Acceptance criteria**
- A full backup restore completes and passes row-count and balance checks (target RTO ≤ 2 h, demonstrated).
- A forced bad deploy is rolled back automatically in under 5 minutes.
- No high or critical findings open from ZAP and dependency scans.
- Load test: 20 concurrent users, p95 bill create ≤ 500 ms, zero errors.
- Pilot: during 5 days, paper register and app totals match daily (± ₹0), the owner and manager complete their daily tasks unaided, and no data loss is reported.
**Testing needs:** disaster-recovery drill, chaos tests (kill the api container mid-bill, network drop mid-sync), full regression, real-device checks on at least two low-end phones.
**Estimate:** 19 d.

## Launch checklist

- [ ] Production domain, DNS, TLS issued and auto-renewing (HSTS on)
- [ ] `.env` set on server (mode 600), no default secrets, `DEBUG=false` verified by startup guard
- [ ] Owner, manager, staff accounts created; owner PIN changed from the temporary one
- [ ] Services, today's rates, business details, logo, bill format and UPI ID entered
- [ ] Customers and opening balances imported and signed off by the owner
- [ ] Test bill printed on the mill's actual printer (58/80 mm or A5), and WhatsApp share tested in Hindi
- [ ] PWA installed on the counter phone and staff phones, with notifications/storage persistence granted
- [ ] First nightly backup completed, restored successfully, and the off-site copy verified
- [ ] Sentry receiving events, uptime alert delivers a test alert to owner and developer
- [ ] Rollback procedure tested, and the previous image retained
- [ ] Paper picture guide and training video handed over, and a support WhatsApp number shared
- [ ] Paper register kept as fallback for the first 2 weeks, with a defined cut-off date
- [ ] Owner signs "go-live" acceptance

## Risk list

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | Staff find the app slower than paper and revert | Med | High | Enforce the 30 s bill target in testing, defaults for the common case, on-site training, and a pilot with the paper fallback |
| 2 | Weak or no connectivity at the mill | High | Med | Offline-first outbox, provisional numbers, a visible sync pill, and a needs-attention list |
| 3 | Low-end phone performance (jank, memory) | Med | High | Performance budget in CI, testing on a real 2 GB phone, no heavy libraries |
| 4 | Wrong rate or weight entered, disputes | Med | Med | Live amount shown before save, rate-change sanity prompt, edit/cancel with audit trail |
| 5 | Data loss (disk failure, bad deploy, phone cleared) | Low | Critical | Encrypted off-site backups with restore drills, outbox persistence request, migrations backward-compatible |
| 6 | Bill-number gaps or duplicates | Low | High | Locked sequence row, concurrency tests, offline provisional scheme |
| 7 | Owner/staff forget or share PINs | Med | Med | Lockout, per-user accounts, audit trail, easy PIN reset by owner |
| 8 | Single-developer bottleneck or illness | Med | Med | Runbook, documented architecture, simple infra (one VPS, compose), scripted deploy |
| 9 | Hindi text errors or print layout problems | Med | Med | Native-speaker review, real-printer tests, bundled fonts for PDF |
| 10 | Scope creep (stock, GST, yield tracking) | High | Med | Fixed v1 scope in assumptions, a backlog with explicit Phase 5 candidates |
| 11 | VPS or provider outage | Low | Med | Off-site backups plus a documented rebuild (target 2 h), and the paper fallback |
| 12 | WhatsApp sharing differs across Android versions | Med | Low | Web Share with fallback to a `wa.me` text link, and a Download PDF option |

## Post-launch maintenance plan

**Daily (automated):** nightly backup and a restore-test result email, uptime checks, Sentry alert triage within one working day, and a balance-reconcile job that alerts on any mismatch.
**Weekly (30 min):** review Sentry and slow queries, check disk and backup size trends, review `needs_review` and rejected-sync items with the owner, and apply critical OS security updates.
**Monthly (2 h):** dependency updates (Dependabot PRs, run CI, deploy to staging then production), a restore drill from off-site storage, check TLS expiry margin, review the audit log for unusual edits/cancels with the owner, and export the month's reports for the accountant.
**Quarterly:** a security scan (ZAP and Trivy), review user accounts and roles (deactivate leavers), a performance check on the real phone, and a review of the backlog with the owner (candidates: grain stock, GST invoices, SMS/WhatsApp API reminders, thermal Bluetooth printing, multi-counter).
**Yearly:** financial-year rollover check (bill sequence resets April 1, verified on staging the week before), PostgreSQL minor/major version plan, and renewal of the domain, VPS and Sentry plan.
**Support:** a single WhatsApp contact for the owner, with a 4-hour response target in business hours and 1-hour for "cannot bill". Production changes go only through tagged releases, with the rollback tested before every release. Keep a changelog in plain Hindi/English for the owner.
**Cost expectation (approx.):** VPS ₹800 to 1,500/month, domain ₹800/year, off-site storage under ₹100/month, and Sentry free tier. Total is roughly ₹1,200 to 2,000/month.
