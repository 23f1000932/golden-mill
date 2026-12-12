# Golden Flour and Oil Mill: Architecture

## 0. Assumptions (explicit)

1. One mill, one location, one tenant, 3 to 10 users, fewer than 300 bills/day. Single VPS is enough (2 vCPU, 4 GB RAM, 60 GB SSD, India region, e.g. Mumbai).
2. The mill charges **job-work fees only** (weight × rate). Oil/cake yield, grain stock and purchases are out of scope for v1.
3. Bills are **receipts for job work**, not GST tax invoices. A nullable `gstin` and a tax field are reserved in settings, but no tax is calculated in v1. If the owner later needs GST invoicing, it is a Phase 5 change.
4. Currency is INR. All money is stored as `bigint` **paise**. Weight is stored as `integer` **grams**. The UI shows kg with up to 3 decimals.
5. Business dates use Asia/Kolkata. Timestamps are stored in UTC (`timestamptz`). Financial year runs April to March.
6. The mill has one main counter phone, and other phones are used for attendance and work log. Offline is rare but must never lose a bill.
7. Login is phone number + 6-digit PIN (easier than passwords for low-literacy users). The owner may set a longer PIN.
8. Floor staff do not create bills by default (setting `allow_staff_create_bills`, default off). Managers cannot change rates by default (setting `allow_manager_set_rates`, default off).
9. Credit (udhaar) is allowed **only for saved customers**. Walk-in bills must be paid in full.
10. A customer can pay more than they owe. The balance then goes negative and is shown as "advance".
11. Printing uses the Android print dialog or share-as-PDF. Layouts are provided for 58 mm thermal, 80 mm thermal and A5. Direct Bluetooth ESC/POS printing is out of scope for v1.
12. Existing udhaar from the paper register is entered once as an "opening balance" per customer at go-live.

## 1. System overview

```mermaid
flowchart LR
  subgraph Phone["Android phone: installed PWA"]
    UI["React + TS UI"] --> SW["Service Worker (Workbox)"]
    UI --> IDB[("IndexedDB: cache + outbox")]
  end
  Phone -- "HTTPS (HTTP/2)" --> NGINX["Nginx: TLS, gzip/brotli, rate limit, static files"]
  NGINX -- "/api/*" --> API["FastAPI (Gunicorn + Uvicorn workers)"]
  NGINX -- "/*" --> STATIC["Built SPA assets"]
  API --> PG[("PostgreSQL 16")]
  SCHED["Scheduler (supercronic)"] --> API
  BACKUP["Backup job: pg_dump + encrypt"] --> PG
  BACKUP --> OFFSITE[("Off-site S3-compatible bucket")]
  API -. errors .-> SENTRY["Sentry"]
  UI -. errors .-> SENTRY
  UPTIME["External uptime monitor"] -. "/healthz" .-> NGINX
```

## 2. Component breakdown

| Component | Responsibility | Key libraries |
|---|---|---|
| **Web app (PWA)** | All screens, offline cache, outbox, i18n (hi/en) | React 18, TypeScript, Vite, Tailwind, vite-plugin-pwa (Workbox), React Router, TanStack Query (persisted to IndexedDB), Dexie (outbox), `openapi-typescript` (types generated from the API schema, zero runtime cost), tiny in-house `t()` i18n |
| **API** | Auth, RBAC, business rules, money math, numbering, audit, reports, PDF/Excel | FastAPI, Pydantic v2, SQLAlchemy 2.x (async, asyncpg), Alembic, argon2-cffi, PyJWT, structlog, WeasyPrint (bill/report PDF with bundled Noto Sans Devanagari), openpyxl, sentry-sdk |
| **Database** | System of record | PostgreSQL 16, extensions `pg_trgm`, `pgcrypto` |
| **Nginx** | TLS, static assets, reverse proxy, coarse rate limiting, security headers | Nginx + certbot (webroot) |
| **Scheduler** | Nightly balance reconcile, nightly backup trigger, weekly restore test, token cleanup | supercronic container |
| **Backup job** | `pg_dump -Fc` then gzip then encrypt (age) then upload then prune | postgres client image + rclone |

Service layering inside the API: `routers` (HTTP only) → `services` (business rules, transactions) → `repositories` (SQL) → `models`. Money and numbering logic live only in `services/billing.py`.

## 3. Repository structure (monorepo)

```
golden-mill/
├── apps/
│   ├── api/
│   │   ├── app/
│   │   │   ├── main.py            # app factory, middleware, error handlers
│   │   │   ├── core/              # config (pydantic-settings), security, logging, db, deps, rate_limit
│   │   │   ├── models/            # SQLAlchemy models (one file per aggregate)
│   │   │   ├── schemas/           # Pydantic request/response models
│   │   │   ├── routers/           # auth, users, services, rates, customers, bills, payments,
│   │   │   │                      # staff, attendance, leaves, work_log, reports, settings, sync, system
│   │   │   ├── services/          # billing.py, ledger.py, rates.py, attendance.py, reports.py, pdf.py, audit.py, sync.py
│   │   │   ├── templates/         # bill + report HTML/CSS for PDF
│   │   │   └── fonts/             # Noto Sans + Noto Sans Devanagari
│   │   ├── alembic/ (env.py, versions/)
│   │   ├── tests/ (unit/, integration/, conftest.py)
│   │   ├── pyproject.toml, Dockerfile
│   └── web/
│       ├── src/
│       │   ├── app/               # router, providers, layout, bottom tab bar
│       │   ├── features/          # rates, billing, customers, staff, attendance, worklog, reports, settings, auth
│       │   ├── components/        # design-system components
│       │   ├── lib/               # api client, money.ts, weight.ts, date.ts, outbox.ts, sync.ts, i18n.ts
│       │   ├── locales/           # en.json, hi.json
│       │   └── sw.ts              # custom service worker (injectManifest)
│       ├── public/ (manifest.webmanifest, icons)
│       ├── e2e/                   # Playwright
│       ├── vite.config.ts, tailwind.config.ts, Dockerfile
├── deploy/
│   ├── docker-compose.yml, docker-compose.staging.yml
│   ├── nginx/ (nginx.conf, conf.d/app.conf)
│   ├── backup/ (backup.sh, restore.sh, crontab)
│   └── env/ (.env.example)           # real .env never committed
├── .github/workflows/ (ci.yml, deploy.yml, nightly.yml)
├── docs/ (architecture.md, design.md, plan.md, runbook.md)
└── Makefile
```

## 4. Database schema

Conventions: primary keys are **UUIDv7** (generated by the client for offline-creatable rows, by the server otherwise). Money is `bigint` paise. Weight is `integer` grams. All tables have `created_at`/`updated_at timestamptz` unless noted. Soft-deactivate with `is_active`; business records are never hard-deleted.

```mermaid
erDiagram
  USERS ||--o| STAFF : "optional login"
  USERS ||--o{ REFRESH_TOKENS : has
  USERS ||--o{ AUDIT_LOG : acts
  CUSTOMERS ||--o{ BILLS : has
  BILLS ||--|{ BILL_ITEMS : contains
  SERVICES ||--o{ RATES : "priced by"
  RATES ||--o{ BILL_ITEMS : "snapshotted in"
  SERVICES ||--o{ BILL_ITEMS : "of"
  CUSTOMERS ||--o{ PAYMENTS : makes
  PAYMENTS ||--o{ PAYMENT_ALLOCATIONS : "split into"
  BILLS ||--o{ PAYMENT_ALLOCATIONS : "settled by"
  CUSTOMERS ||--o{ LEDGER_ENTRIES : "has"
  STAFF ||--o{ ATTENDANCE : has
  STAFF ||--o{ LEAVES : requests
  STAFF ||--o{ WORK_LOG : performs
  WORK_TYPES ||--o{ WORK_LOG : categorises
  SERVICES ||--o{ WORK_LOG : "optional link"
```

```sql
users
  id uuid PK
  phone varchar(15) NOT NULL UNIQUE
  name varchar(80) NOT NULL
  role text NOT NULL CHECK (role IN ('owner','manager','staff'))
  pin_hash text NOT NULL                       -- argon2id
  language char(2) NOT NULL DEFAULT 'hi'
  is_active boolean NOT NULL DEFAULT true
  failed_attempts smallint NOT NULL DEFAULT 0
  locked_until timestamptz
  last_login_at timestamptz

refresh_tokens
  id uuid PK, user_id uuid FK users, family_id uuid NOT NULL
  token_hash text NOT NULL UNIQUE              -- sha256 of opaque token
  device_id varchar(40), user_agent varchar(200)
  expires_at timestamptz NOT NULL, revoked_at timestamptz, replaced_by uuid
  INDEX (user_id), INDEX (family_id)

business_settings                                -- singleton row
  id smallint PK CHECK (id = 1)
  name_en, name_hi varchar(120); address text; phone varchar(15); gstin varchar(15)
  logo_png bytea (<= 100 KB); upi_vpa varchar(80)
  bill_prefix varchar(6) DEFAULT 'GFM'; bill_footer varchar(200)
  bill_paper text CHECK IN ('thermal58','thermal80','a5') DEFAULT 'thermal80'
  bill_language text CHECK IN ('hi','en','both') DEFAULT 'both'
  rounding text DEFAULT 'nearest_rupee'
  allow_manager_set_rates boolean DEFAULT false
  allow_staff_create_bills boolean DEFAULT false
  manager_edit_same_day_only boolean DEFAULT true
  timezone text DEFAULT 'Asia/Kolkata'

services
  id uuid PK, code varchar(30) UNIQUE        -- 'wheat_grinding','mustard_pressing'
  name_en varchar(60), name_hi varchar(60)
  kind text CHECK IN ('flour','oil','other')
  sort_order smallint, is_active boolean

rates                                          -- immutable: trigger blocks UPDATE/DELETE
  id uuid PK, service_id uuid FK services
  rate_paise_per_kg integer NOT NULL CHECK (rate_paise_per_kg > 0)
  effective_date date NOT NULL
  set_by uuid FK users, set_at timestamptz NOT NULL DEFAULT now(), note varchar(120)
  INDEX (service_id, effective_date DESC, set_at DESC)

customers
  id uuid PK, name varchar(80) NOT NULL, name_norm varchar(80)   -- lower-cased, trimmed
  phone varchar(15), village varchar(80), notes varchar(200)
  balance_paise bigint NOT NULL DEFAULT 0      -- cached SUM(ledger); + = owes, - = advance
  credit_limit_paise bigint                    -- NULL = no limit
  is_active boolean DEFAULT true, created_by uuid FK users
  UNIQUE INDEX (phone) WHERE phone IS NOT NULL
  GIN INDEX (name_norm gin_trgm_ops)
  INDEX (balance_paise DESC) WHERE balance_paise > 0

bill_sequences
  fy_year smallint PK                          -- 2026 means FY 2026-27
  last_seq integer NOT NULL

bills
  id uuid PK
  bill_no varchar(20) UNIQUE                   -- 'GFM/2627/000123', NULL until server assigns
  fy_year smallint, seq integer, UNIQUE (fy_year, seq)
  local_ref varchar(30), device_id varchar(40) -- provisional ref from offline device
  customer_id uuid FK customers NULL           -- NULL = walk-in
  walk_in_name varchar(80), walk_in_phone varchar(15)
  bill_date date NOT NULL                      -- business date (IST)
  billed_at timestamptz NOT NULL               -- device time (accepted)
  received_at timestamptz NOT NULL DEFAULT now()
  subtotal_paise bigint NOT NULL, round_off_paise integer NOT NULL, total_paise bigint NOT NULL
  paid_paise bigint NOT NULL DEFAULT 0
  payment_status text CHECK IN ('unpaid','partial','paid')
  status text NOT NULL DEFAULT 'active' CHECK IN ('active','cancelled')
  revision integer NOT NULL DEFAULT 1
  cancel_reason varchar(200), cancelled_by uuid, cancelled_at timestamptz
  needs_review boolean DEFAULT false, review_note varchar(200)
  notes varchar(200), created_by uuid FK users
  CHECK (customer_id IS NOT NULL OR payment_status = 'paid' OR status = 'cancelled')
  INDEX (bill_date DESC), INDEX (customer_id, bill_date DESC), INDEX (status, bill_date)
  INDEX (customer_id) WHERE status='active' AND payment_status <> 'paid'   -- dues

bill_items
  id uuid PK, bill_id uuid FK bills ON DELETE RESTRICT, line_no smallint
  service_id uuid FK services
  service_name_en varchar(60), service_name_hi varchar(60)       -- snapshot
  rate_id uuid FK rates
  rate_paise_per_kg integer NOT NULL                              -- snapshot
  weight_g integer NOT NULL CHECK (weight_g > 0)
  amount_paise bigint NOT NULL
  UNIQUE (bill_id, line_no), INDEX (service_id)

payments
  id uuid PK, customer_id uuid FK customers NULL
  amount_paise bigint NOT NULL CHECK (amount_paise > 0)
  mode text CHECK IN ('cash','upi','other'), upi_ref varchar(40)
  paid_at timestamptz NOT NULL, payment_date date NOT NULL
  status text DEFAULT 'active' CHECK IN ('active','void')
  void_reason varchar(200), voided_by uuid, voided_at timestamptz
  received_by uuid FK users, note varchar(200), device_id varchar(40)
  INDEX (payment_date, mode), INDEX (customer_id, paid_at DESC)

payment_allocations
  payment_id uuid FK payments, bill_id uuid FK bills
  amount_paise bigint NOT NULL CHECK (amount_paise > 0)
  PRIMARY KEY (payment_id, bill_id), INDEX (bill_id)

ledger_entries                                  -- append-only
  id uuid PK, customer_id uuid FK customers NOT NULL
  entry_date date NOT NULL
  type text CHECK IN ('opening','bill','bill_edit','bill_cancel','payment','payment_void','adjustment')
  amount_paise bigint NOT NULL                  -- signed; + = customer owes more
  bill_id uuid, payment_id uuid, note varchar(200), created_by uuid
  INDEX (customer_id, created_at)

staff
  id uuid PK, user_id uuid UNIQUE FK users NULL
  name varchar(80), phone varchar(15), role_title varchar(40)
  salary_basis text CHECK IN ('daily','monthly'), salary_paise bigint
  joined_on date, left_on date, is_active boolean, notes varchar(200)

attendance
  id uuid PK, staff_id uuid FK staff, att_date date NOT NULL
  status text CHECK IN ('present','absent','half_day','leave','weekly_off','holiday')
  check_in_at timestamptz, check_out_at timestamptz
  source text CHECK IN ('self','manager','owner'), marked_by uuid FK users, note varchar(120)
  UNIQUE (staff_id, att_date), CHECK (check_out_at IS NULL OR check_out_at >= check_in_at)
  INDEX (att_date)

leaves
  id uuid PK, staff_id uuid FK staff, from_date date, to_date date
  leave_type text CHECK IN ('paid','unpaid','sick'), reason varchar(200)
  status text DEFAULT 'pending' CHECK IN ('pending','approved','rejected')
  decided_by uuid, decided_at timestamptz, CHECK (to_date >= from_date)
  INDEX (staff_id, from_date)

work_types
  id uuid PK, name_en varchar(40), name_hi varchar(40), is_active boolean

work_log
  id uuid PK, staff_id uuid FK staff, work_date date NOT NULL
  shift text CHECK IN ('morning','evening','full')
  work_type_id uuid FK work_types, service_id uuid FK services NULL
  quantity_g integer NULL, note varchar(200), created_by uuid FK users
  INDEX (work_date), INDEX (staff_id, work_date)

sync_ops                                         -- idempotency for offline outbox
  op_id uuid PK, device_id varchar(40), op_type varchar(30)
  status text CHECK IN ('applied','rejected'), response jsonb, processed_at timestamptz

audit_log                                        -- append-only (UPDATE/DELETE revoked from app role)
  id bigint GENERATED ALWAYS AS IDENTITY PK, at timestamptz DEFAULT now()
  actor_user_id uuid, actor_role text, action varchar(40)   -- e.g. 'bill.edit'
  entity varchar(30), entity_id uuid, before jsonb, after jsonb
  reason varchar(200), request_id uuid, ip inet, device_id varchar(40)
  INDEX (entity, entity_id, at), INDEX (actor_user_id, at), INDEX (at)
```

## 5. Money, rate snapshot and bill-number logic

**Amount.** `line_amount_paise = round_half_up(weight_g × rate_paise_per_kg / 1000)`, integer arithmetic only.
`subtotal = Σ line amounts`; `total = round to nearest 100 paise (₹1)`; `round_off = total − subtotal` (can be negative).
Example: 42.500 kg × ₹3.00/kg → 42500 × 300 / 1000 = 12750 paise (₹127.50) → total ₹128, round-off +₹0.50.
The same function exists in Python (authoritative) and TypeScript (preview only). Both are tested against one shared fixture file of 200+ cases. The server always recomputes and **rejects** a mismatch with `AMOUNT_MISMATCH`.

**Rate resolution.** Current rate for a service = row with the greatest `(effective_date, set_at)` where `effective_date <= bill_date`. If the owner has not confirmed rates today, the last rate carries forward and the app shows an amber "Rates not confirmed today" banner with a one-tap "Confirm same rates" for the owner. Billing is not blocked.

**Snapshot.** At bill creation, each `bill_items` row copies `rate_id`, `rate_paise_per_kg`, and the service names. Later rate changes never touch existing bills. Editing a bill keeps the snapshot rate unless the owner explicitly picks "Re-price at today's rate" (audited).

**Bill number.** Format `{prefix}/{FY2digits}{FY+1 2digits}/{6-digit seq}`, e.g. `GFM/2627/000123`. Sequence resets each April 1. Assignment, inside the bill-creation transaction:
1. `INSERT INTO bill_sequences(fy_year,last_seq) VALUES (:fy,1) ON CONFLICT (fy_year) DO UPDATE SET last_seq = bill_sequences.last_seq + 1 RETURNING last_seq`. This takes a row lock, so concurrent bills serialize and numbers are gapless.
2. Insert the bill with that number in the same transaction. A rollback also rolls back the sequence, so no gaps.
3. Cancelled bills keep their number (shown as CANCELLED) and numbers are never reused.

**Offline bills** get a provisional `local_ref` like `P-A3-0007` (device code + local counter) printed on the paper copy with the word "Provisional". On sync, the server assigns the official number and the app shows "Bill P-A3-0007 is now GFM/2627/000124". `local_ref` stays searchable.

## 6. Ledger and payments

- Creating a bill with credit posts `ledger_entries(type='bill', +total)`. Each payment posts `-amount`. `customers.balance_paise` is updated in the same transaction, and a nightly job recomputes it from the ledger and alerts on any mismatch.
- A payment recorded at billing time is a `payments` row with one allocation to that bill. A later "collect payment" is allocated **oldest bill first** automatically. Any excess becomes advance (negative balance).
- Editing a bill posts a `bill_edit` delta. Cancelling posts `bill_cancel` (reverses the bill). Voiding a payment posts `payment_void`.
- Cancelling a bill that has payments: for a saved customer the money becomes advance. For a walk-in the app prompts "Refund ₹X?" and records a voided payment.

## 7. REST API

Base path `/api/v1`. JSON only. Auth header `Authorization: Bearer <access>`. Roles: **O** owner, **M** manager, **S** staff. Money fields end in `_paise`, weights in `_g`. Lists use cursor pagination (`?limit=20&cursor=…`) returning `{items, next_cursor}`.

| Method | Path | Purpose | Roles |
|---|---|---|---|
| POST | /auth/login | `{phone, pin, device_id}` → `{access_token, user}` + refresh cookie | public |
| POST | /auth/refresh | Rotate refresh cookie → new access token | public (cookie) |
| POST | /auth/logout | Revoke token family | any |
| POST | /auth/change-pin | `{old_pin, new_pin}` | any |
| GET | /me | Current user + settings flags | any |
| GET / POST | /users | List / create user | O |
| PATCH | /users/{id} | Edit, deactivate | O |
| POST | /users/{id}/reset-pin | Set temporary PIN | O |
| GET | /services | Active services | any |
| POST / PATCH | /services, /services/{id} | Add / edit service | O |
| GET | /rates/today | `[{service_id, rate_paise_per_kg, effective_date, confirmed_today}]` | any |
| PUT | /rates/today | `{rates:[{service_id, rate_paise_per_kg}]}` creates new rows | O (M if setting) |
| POST | /rates/confirm | Confirm carried-forward rates for today | O (M if setting) |
| GET | /rates | History `?service_id&from&to` | O, M |
| GET | /customers | `?q=&cursor=&has_dues=true` | O, M |
| POST | /customers | Create `{id?, name, phone?, village?, opening_balance_paise?}` | O, M |
| GET / PATCH | /customers/{id} | Detail with balance / edit | O, M |
| GET | /customers/{id}/bills | Bill history | O, M |
| GET | /customers/{id}/ledger | Ledger statement `?from&to` | O, M |
| POST | /customers/{id}/payments | Collect `{id?, amount_paise, mode, upi_ref?, paid_at}` → allocations | O, M |
| POST | /bills | Create bill (see 7.1) | O, M (S if setting) |
| GET | /bills | `?date&from&to&customer_id&status&q` | O, M |
| GET | /bills/{id} | Full bill with items, payments | O, M |
| PATCH | /bills/{id} | Edit items/customer/notes with `reason`; `If-Match: revision` | O; M same-day |
| POST | /bills/{id}/cancel | `{reason, refund?: bool}` | O; M same-day |
| POST | /bills/{id}/payments | Add payment to one bill | O, M |
| GET | /bills/{id}/pdf | PDF (`?paper=thermal58\|thermal80\|a5&lang=hi\|en\|both`) | O, M |
| GET | /bills/{id}/share | `{text, pdf_url, whatsapp_url}` | O, M |
| GET | /bills/{id}/audit | Revision history | O |
| POST | /payments/{id}/void | `{reason}` | O; M same-day |
| GET / POST | /staff | List / create | O (M read) |
| GET / PATCH | /staff/{id} | Detail / edit / deactivate | O |
| POST | /attendance/check-in | Self; `{id?, at}` | S, M, O |
| POST | /attendance/check-out | Self | S, M, O |
| PUT | /attendance/{staff_id}/{date} | Mark `{status, check_in_at?, check_out_at?, note?}` | O, M |
| POST | /attendance/bulk | `{date, entries:[{staff_id,status}]}` ("mark all present") | O, M |
| GET | /attendance | `?date=` day sheet (S sees only self) | O, M, S(self) |
| GET | /attendance/monthly | `?month=2026-12&staff_id?` summary | O, M, S(self) |
| POST | /leaves | Request `{staff_id, from_date, to_date, leave_type, reason}` | S(self), O, M |
| GET | /leaves | `?status&staff_id` | O, M, S(self) |
| POST | /leaves/{id}/decision | `{approve: bool}` writes attendance rows | O |
| GET / POST | /work-types | List / add | any / O |
| GET | /work-log | `?date&staff_id` | O, M, S(self) |
| POST | /work-log | `{id?, staff_id, work_date, shift, work_type_id, service_id?, quantity_g?, note?}` | O, M, S(self) |
| PATCH / DELETE | /work-log/{id} | Edit / remove (audited) | O, M; S own same-day |
| GET | /reports/daily-collection | `?date` totals by mode, bills count, credit given, dues collected | O, M |
| GET | /reports/dues | Pending balances, sort by amount/age | O, M |
| GET | /reports/weight-processed | `?from&to&group_by=day\|service` | O, M |
| GET | /reports/attendance-summary | `?month` per staff counts, days payable | O (M w/o salary) |
| | (all reports) | add `&format=json\|pdf\|xlsx` | |
| GET / PATCH | /settings | Business and bill format | O (read: all) |
| POST | /settings/logo | Upload logo (PNG ≤ 100 KB) | O |
| GET | /settings/export | Full data export (zip of CSVs) | O |
| GET | /audit | `?entity&entity_id&from&to` | O |
| POST | /sync/push | Ordered offline operations (see 7.3) | any authenticated |
| GET | /sync/pull | `?since=<cursor>` rates, services, customers, settings changes | any authenticated |
| GET | /healthz, /readyz | Liveness / DB readiness | public |
| GET | /system/backup-status | Last backup time and size | O |

### 7.1 Create bill

```json
POST /api/v1/bills
{
  "id": "0194e8f2-...-uuid7",
  "local_ref": "P-A3-0007",
  "device_id": "A3",
  "billed_at": "2026-12-12T10:42:11+05:30",
  "customer_id": null,
  "walk_in_name": "Ramesh",
  "items": [
    {"service_id": "…", "rate_id": "…", "weight_g": 42500, "rate_paise_per_kg": 300, "amount_paise": 12750}
  ],
  "payments": [{"id": "…", "mode": "cash", "amount_paise": 12800}],
  "notes": null
}
→ 201
{
  "id": "…", "bill_no": "GFM/2627/000123", "bill_date": "2026-12-12",
  "subtotal_paise": 12750, "round_off_paise": 50, "total_paise": 12800,
  "paid_paise": 12800, "payment_status": "paid", "status": "active", "revision": 1,
  "items": [ … ], "payments": [ … ]
}
```
Re-sending the same `id` returns the original 201 body (idempotent). Credit without `customer_id` returns `422 CREDIT_REQUIRES_CUSTOMER`.

### 7.2 Other key shapes

```json
PUT /rates/today        {"rates":[{"service_id":"…","rate_paise_per_kg":300},{"service_id":"…","rate_paise_per_kg":600}]}
POST /customers/{id}/payments  {"id":"…","amount_paise":50000,"mode":"upi","upi_ref":"3345…","paid_at":"…"}
 → {"payment_id":"…","allocations":[{"bill_id":"…","bill_no":"…","amount_paise":30000}],"advance_paise":0,"balance_paise":120000}
PATCH /bills/{id}  (If-Match: 1)  {"reason":"weight entered wrong","items":[{"line_no":1,"weight_g":41500}]}
Error envelope     {"error":{"code":"AMOUNT_MISMATCH","message":"…","details":{…},"request_id":"…"}}
```

### 7.3 Sync push

```json
POST /sync/push
{"device_id":"A3","ops":[
  {"op_id":"…","type":"customer.create","payload":{…}},
  {"op_id":"…","type":"bill.create","payload":{…}},
  {"op_id":"…","type":"attendance.check_in","payload":{…}}
]}
→ {"results":[{"op_id":"…","status":"applied","result":{"bill_no":"GFM/2627/000124"}},
              {"op_id":"…","status":"rejected","error":{"code":"…","message":"…"}}]}
```
Ops are applied in order, each in its own transaction. A failed op does not block the others. Duplicates (same `op_id`) return the stored result.

## 8. Authentication and security

- **Login:** phone + PIN, verified with argon2id. 5 wrong PINs lock the account for 15 minutes (`locked_until`), and every failure is audited. PINs must be 6 digits with no repeats or sequences (000000, 123456).
- **Tokens:** access JWT (HS256, 15 min; claims `sub`, `role`, `jti`). Refresh token is opaque, 30 days, **rotated on every use**, stored hashed, in an `HttpOnly; Secure; SameSite=Strict` cookie scoped to `/api/v1/auth`. Reuse of a rotated token revokes the whole family. The access token lives in memory only, never in localStorage.
- **RBAC:** a `require_roles()` dependency on every route plus object-level checks (staff may only touch their own attendance/work log; managers' same-day edit rule). Deny by default.
- **Rate limits:** Nginx `limit_req` (login 5/min per IP, API 20 req/s per IP burst 40) and an API-side per-user limit stored in Postgres for login. No Redis is needed at this scale.
- **Transport and headers:** HTTPS only, HSTS, CSP (`default-src 'self'`), `X-Content-Type-Options`, `Referrer-Policy: same-origin`. The SPA and API share one origin, so no CORS is enabled.
- **Input and data:** Pydantic strict models with length and range limits, SQLAlchemy parameterized queries only, and logs scrub PINs and tokens. The DB app role has no DDL rights, and `audit_log` and `ledger_entries` have UPDATE/DELETE revoked.
- **Secrets:** environment variables from a root-owned `.env` (mode 600) on the server and GitHub encrypted secrets in CI. Nothing is baked into images.
- **Privacy:** customer name and phone are the only personal data. Retention and deletion follow the owner's instructions in line with India's DPDP Act 2023. Customers can be deactivated and exported on request.

## 9. Offline and sync strategy

**What works offline:** open app, view today's rates, search cached customers, create bills (cash/UPI/credit), collect payments, check-in/out, add work log, add customers.
**What needs a connection:** login (first time), edit/cancel bills, reports, settings, staff changes, payment void.

- **App shell:** Workbox precache (hashed assets). The service worker serves the shell instantly even with no signal.
- **Read cache:** TanStack Query persisted to IndexedDB. Rates, services and customer list are pre-fetched via `/sync/pull` on app open, then every 10 minutes while online. Reports use network-first and fall back to the last copy, labelled "Last updated 10:32".
- **Outbox (Dexie):** every write first saves to IndexedDB with `op_id` (UUID), the entity's client-generated UUID, and a `pending` state. The UI updates immediately and shows the bill with its provisional number.
- **Flush:** triggered by `online` events, app open/visibility, Background Sync (where supported), and a 30-second timer while pending items exist. Ops go to `/sync/push` in order. Retry uses exponential backoff, capped at 5 minutes.
- **Conflict rules:** (1) creates are idempotent by UUID; (2) bill numbers are assigned by the server only; (3) an offline bill carries the `rate_id` the device used. The server accepts it if that rate row exists and was the effective rate on the bill date. Otherwise it still saves, sets `needs_review=true`, and the owner sees a flag; (4) a customer created offline is referenced by its client UUID, and ops are ordered so the customer exists first; (5) clock skew: both `billed_at` (device) and `received_at` (server) are stored, and if the skew exceeds 10 minutes the server uses its own time for `bill_date` and flags the bill.
- **UX:** a persistent pill shows "Online", "Offline (3 waiting)" or "Syncing…". A bill is never lost: a rejected op stays in a "Needs attention" list with a plain-language reason and a Retry or Fix action.
- **Storage safety:** the app requests `navigator.storage.persist()` so Android does not evict the outbox.

## 10. Audit logging

Every mutation by a user writes `audit_log` in the **same transaction**: bill create/edit/cancel, payment create/void, rate set, customer edit, attendance edit by owner/manager, leave decisions, user/role/PIN changes, settings changes, login success/failure, export. Edits and cancels require a `reason`. The row stores `before`/`after` JSON, actor, role, device, IP and request id. The owner's audit screen is filterable by entity and date. The log is append-only at the database level.

## 11. Error handling

- Single envelope: `{error:{code,message,details,request_id}}`. HTTP codes: 400 malformed, 401 expired/invalid token, 403 role, 404, 409 conflict (stale `revision`, duplicate phone), 422 validation or business rule, 429 rate limit, 500 unexpected.
- Stable error codes drive translated UI messages (e.g. `CREDIT_REQUIRES_CUSTOMER`, `AMOUNT_MISMATCH`, `RATE_NOT_SET`, `STALE_REVISION`, `LOCKED_ACCOUNT`, `CANCEL_NOT_ALLOWED`). The server never sends text the UI shows to users directly.
- Global handlers: Pydantic errors map to field-level `details`, unhandled exceptions log with the request id, go to Sentry, and return a generic 500. DB transactions roll back fully.
- Client: React error boundary per route, request timeout 15 s with automatic retry for GET and idempotent POST, and a "Something went wrong, your bill is safe" screen with a Retry button.

## 12. Testing strategy

| Layer | Tools | What |
|---|---|---|
| Unit (API) | pytest, hypothesis | Money rounding (property tests), rate resolution, FY/bill-number formatting, ledger posting, RBAC matrix |
| Integration (API) | pytest + httpx + Postgres in testcontainers | Every endpoint, **50 concurrent bill creations → gapless unique numbers**, idempotent replay, edit/cancel ledger effects, sync batch with partial failure, migration up/down on empty and seeded DB |
| Unit (web) | Vitest + Testing Library | money.ts vs shared fixtures, number pad, i18n key coverage (hi and en must have identical keys), outbox logic |
| E2E | Playwright (Android Chrome emulation, 360×640, throttled 3G, offline toggle) | Create bill online and offline then sync, walk-in vs saved customer, collect payment, check-in, language switch |
| Non-functional | Lighthouse CI budgets, k6 (20 users, 5 min), OWASP ZAP baseline, `pip-audit`, `npm audit` | Perf budget, basic load, security scan |
| Manual | Real low-end Android phone, real mill staff | Usability sessions at the mill, a timed 30-second bill test |

CI gate: ruff, mypy (strict on `services/`), eslint, tsc, API coverage ≥ 85% (≥ 95% on billing/ledger), web ≥ 70%.

## 13. Deployment and CI/CD

**Runtime (docker-compose on one VPS):** `nginx` (serves SPA + proxies API, ports 80/443), `api` (Gunicorn + 2 Uvicorn workers, non-root user, read-only filesystem except `/tmp`), `migrate` (one-shot `alembic upgrade head`, runs before `api`), `db` (postgres:16 with a named volume, not exposed to the host), `scheduler`, `backup`, `certbot`. All have health checks, `restart: unless-stopped`, and log rotation (`json-file`, max 10 MB × 5).

**Environments:** `staging` (same VPS, separate compose project, subdomain, seeded fake data) and `production`. Config is 12-factor via env vars (`DATABASE_URL`, `JWT_SECRET`, `SENTRY_DSN`, `ENV`, `ALLOWED_HOSTS`, backup keys). The app refuses to start in production if `DEBUG` is true or secrets are default or empty.

**GitHub Actions:**
1. `ci.yml` (on PR): lint, type-check, unit and integration tests (Postgres service), web build, Playwright smoke, Lighthouse CI, dependency audit.
2. `deploy.yml` (on tag `v*` or merge to `main` for staging): build api and nginx+web images, tag with the git SHA, push to GHCR, SSH deploy: `docker compose pull && docker compose up -d`, wait for `/readyz`, run smoke test. **Automatic rollback** to the previous image tag if health checks fail. Migrations are written backward-compatible (expand, then contract) so a rollback is safe.
3. `nightly.yml`: dependency and image vulnerability scan (Trivy), and a restore test of the latest backup into a throw-away Postgres.

## 14. Backup, monitoring, logging

- **Backups:** `pg_dump -Fc` nightly at 02:00 IST, encrypted with `age`, uploaded to an off-site S3-compatible bucket. Retention is 14 daily + 8 weekly + 12 monthly. A weekly script restores the newest backup to a scratch DB and checks row counts. A failure alerts the owner and developer. The owner sees "Last backup: today 02:04, 3.1 MB" in Settings. Target RPO is 24 h, RTO is 2 h. Optionally enable WAL archiving later to shrink RPO.
- **Logging:** structlog JSON to stdout with `request_id`, user id, route, latency and status. Docker rotates logs.
- **Monitoring:** Sentry (frontend and backend, release tagged with git SHA, PII scrubbed), an external uptime check on `/healthz` every 5 min with SMS/WhatsApp alert, host disk/RAM alerts (80% threshold), and a Postgres connections and slow-query log (> 500 ms).

## 15. Key decisions and reasons

1. **Integer paise and grams everywhere:** removes floating-point error and makes money reconciliation exact.
2. **Server recomputes amounts and rejects mismatches:** the client can never write a wrong total even with a stale cache.
3. **Rate rows are immutable and copied into each bill item:** old bills can never change and rate history is automatic.
4. **Gapless numbers via a locked sequence row:** gapless matters more than throughput at under 300 bills/day.
5. **Provisional numbers for offline bills:** keeps numbering sequential without reserving blocks that create gaps.
6. **Ledger as append-only source of truth plus cached balance:** auditable udhaar with fast list queries, protected by a nightly reconcile.
7. **UUIDv7 primary keys generated on the client:** makes offline creation and idempotent retries trivial.
8. **Phone + PIN login:** fits the users' literacy while argon2id, lockout and rotation keep it safe.
9. **Single VPS with docker-compose, no Redis or queues:** fewer moving parts for a one-developer, one-mill system, and still production-grade (TLS, backups, monitoring).
10. **Server-side PDF (WeasyPrint) with bundled Devanagari font:** identical bills in Hindi and English on any phone, including WhatsApp sharing.
11. **Edits/cancels online-only:** avoids offline conflict on audited, financial changes, while creation stays offline-capable.
12. **No chart or UI-kit libraries:** protects the low-end phone performance budget (see design.md).
