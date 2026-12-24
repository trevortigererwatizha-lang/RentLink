# RentLink - a rental marketplace with a tamper-evident ledger, analytics and machine learning

Django + PostgreSQL. Tenants search homes, book viewings and apply online. Landlords list properties and can also browse "wanted" ads that tenants post, and offer a matching property. Both sides can message each other and tenants rate their landlord.

> **Status:** verified by running it: Django 5.2 + PostgreSQL 16 (and SQLite) - `scripts/setup_local.py --seed`, migrations, seed data, ledger verification, all 64 tests, and a crawl of ~300 pages as visitor/tenant/landlord/admin with no server errors. Not verified: Windows specifically, real photo uploads in a browser, the optional ledger anchoring webhook, and the Docker image.

## The three "intelligence" layers

### 1. Blockchain-style ledger (`ledger`, `leases`)
A permissioned, append-only **hash chain**: every lease signature and every rent receipt is sealed into a block. Each entry is SHA-256 hashed, entries in a block are combined in a **Merkle tree**, and each block commits to the previous block's hash. Editing or deleting any past record changes its hash and breaks every later link, so `python manage.py verify_ledger` (or `/ledger/` for staff, `/api/v1/ledger/head/`) detects tampering.

What you get on top of it:
- **Digital lease signing**: landlord drafts, signs (password re-entry), tenant signs. The signed document hash covers rent, deposit, dates and terms, and the tenant step re-checks it, so terms cannot change after the landlord signed. Printable agreement included.
- **Rent receipts** recorded by the landlord and sealed on the ledger; late = more than 5 days after the due date.
- **Public verification** at `/verify/` : paste a receipt code to prove a record exists and is intact. No names or addresses are shown.
- **Rental passport**: a tenant opts in to share an aggregated, ledger-backed history (months rented, share paid on time) by private link, so good tenants can prove it. It shows no names, homes or amounts.
- Ledger entries use **pseudonymous ids** (HMAC of the user id), never names, emails or addresses.

Honest limits: this is a *permissioned ledger run by one operator*, not a public blockchain. It proves the records were not altered **after the fact** to anyone who holds an earlier head hash, but the operator could rebuild the whole chain. To close that gap set `LEDGER_ANCHOR_URL` and schedule `python manage.py anchor_ledger`: it posts the head hash to an HTTPS endpoint you control (a notary service or a script that writes it to a public chain). That hook is written but untested. The signature is "password re-entered while logged in", not a legally qualified e-signature; check local law.

### 2. Big-data analytics (`analytics`)
- **Privacy-first event tracking**: views, saves, viewing requests and applications, with no IP address and no user id stored (a salted daily-rotating session hash). Do-Not-Track / Global Privacy Control, bots and a landlord viewing their own listing are ignored; repeat views are de-duplicated for 30 minutes.
- `aggregate_analytics` rolls events into daily stats, snapshots the market and purges raw events after 90 days.
- `export_datalake --out datalake` writes **Hive-partitioned JSON Lines** (`events/dt=YYYY-MM-DD/events.jsonl`) ready for Spark, DuckDB or BigQuery.
- Dashboards: per-listing performance with a conversion funnel (`/insights/listing/<id>/`), a public **market** page (`/market/`, medians and quartiles per city and bedroom count, hidden when fewer than 5 listings so no landlord can be singled out), and staff platform insights.
- Charts are dependency-free server-side SVG (escaped, dark-mode aware).
- Scale note: this is ordinary Django + PostgreSQL with a batch roll-up. It is built so the data can move to a warehouse (the export) rather than pretending to be a streaming platform.

### 3. Machine learning (`intelligence`)
All models are small, transparent and implemented in plain Python (no pickles, no heavy dependencies); weights are stored as JSON in the `MLModel` table. `python manage.py train_models` trains and activates a new version (schedule it weekly).
- **Rent advisor / fair-price badges**: ridge regression on log-rent (bedrooms, bathrooms, type, city, furnished, pets, amenities). Reports **cross-validated** MAE, MAPE and R² next to a guess-the-average baseline, gives an 80% price range, and lists the main price drivers. Landlords see advice on their insights page; tenants see "Great / Fair / Above typical" badges (only when the city is known to the model).
- **Matched for you**: tenants' wanted ad and saved homes are scored against listings (budget, area, bedrooms, type, move-in, amenities) and **the reasons are shown**.
- **Applicant fit checklist** for landlords: move-in timing, lease length, completeness, and verified history *only if the tenant shared a passport*. It never uses income, age, nationality, gender, family status or similar traits, no history is neutral, and it is advisory only.
- **Scam screening**: rule-based risk score (scam phrases, off-platform contact, price far below the model, duplicated text, brand-new unverified account, reports). A high score only **holds the listing for a human moderator** (admin action "Release hold"); nothing is banned automatically and the landlord is told it is not an accusation.
- Demand **forecast** (seasonal exponential smoothing) helper and a median days-to-let metric.

Accuracy depends on data: with the seeded synthetic listings the model is meaningless as a statement about real markets. It needs at least 40 real listings to train and improves with more.

## Run it in VS Code with PostgreSQL

1. Install **Python 3.11+**, **PostgreSQL 14+** (or use `docker compose up -d db`) and **VS Code** with the Python extension.
2. Open the `rentlink` folder in VS Code (File -> Open Folder).
3. Open a terminal (Ctrl+`) and run:

   ```
   python -m venv .venv
   .venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
   pip install -r requirements.txt
   python scripts/setup_local.py --seed
   ```
   The script creates `.env` (with a fresh secret key), creates the `rentlink` database, creates and applies migrations, and loads demo data. If PostgreSQL asks for a password, put yours in `.env` as `POSTGRES_PASSWORD` and run the script again. `--reset` drops and recreates the database.
4. Press **F5** and choose **Django: run server**, then open http://127.0.0.1:8000/. (Or run `python manage.py runserver`.)
5. Select the `.venv` interpreter if VS Code asks (Ctrl+Shift+P -> "Python: Select Interpreter").

### Demo accounts (password `Demo@12345`)

| Username | Role |
|---|---|
| `landlord` (Peter M., Harare), `landlord2` ... `landlord5` | landlords |
| `tenant` (Rufaro M.), `tenant2` ... `tenant5` | tenants |
| `admin` | superuser, `/admin/` (verify landlords, review reported listings) |

Demo properties have no photos. Sign in as a landlord, open **My properties -> Edit** and upload some.

## What it does

**Tenants find homes:** search by city, keyword, type, bedrooms, rent range, furnished, pets and move-in date; save favourites; book a viewing from the landlord's real free slots (shown in your own timezone); apply with your move-in date, household and a message; message the landlord; review them once accepted; report a suspicious listing.

**Landlords find tenants:** list properties with photos, set weekly viewing times, confirm or decline viewings, shortlist/accept/reject applications, and browse tenants' wanted ads. The dashboard shows wanted ads that match your areas and rent levels, and you answer one with an offer of one of your own properties.

**Flow:** `application submitted -> shortlisted -> accepted` (the property becomes *Reserved* and all other open applicants are told). A landlord marks it *Rented*, or re-opens it (the accepted applicant is released).

**Privacy and safety:** the street address is hidden until a viewing is confirmed or an application is accepted. Users only see each other's first name and last initial, never email or phone. Landlords can't cold-message tenants (only those with a wanted ad, application or viewing). Listings can be reported. Uploaded photos are limited to JPG/PNG/WebP, 5 MB, 10 per property, and stored under random file names.

## What is not included

- **No rent or deposit payments and no credit/background checks.** Rent *receipts* are recorded by the landlord, but money moves outside the app.
- **"Verified" landlords** are marked by staff in the admin after checking documents; there is no automated identity check.
- No map search, e-mail notifications (alerts are in-app; e-mail prints to the console), password-reset e-mails, write access in the API, or mobile apps.
- Photos are served by Django only while `DJANGO_DEBUG=True`; in production serve `media/` from your web server or object storage.

## Layout

| App | Purpose |
|---|---|
| `accounts` | custom `User` (tenant/landlord role, timezone), profiles, registration, throttled login |
| `listings` | properties, photos, saved homes, reports, search, address-privacy rule |
| `board` | tenants' wanted ads and landlords' offers |
| `viewings` | landlord viewing times, viewing requests, scheduling rules (`rules.py`) |
| `applications` | rental applications and the accept/reserve workflow |
| `messaging` | conversations and messages |
| `reviews` | tenant reviews of landlords (after an accepted application) |
| `notifications` | in-app alerts |
| `ledger` | hash-chained ledger, Merkle proofs, verification pages, anchoring hook |
| `leases` | lease drafting/signing, rent schedule and receipts, rental passport |
| `analytics` | privacy-first events, roll-ups, market stats, data-lake export, dashboards |
| `intelligence` | rent model, matching, applicant fit, scam screening, forecasting |
| `api` | read-only public JSON API under `/api/v1/` |
| `core` | home page, dashboards, timezone middleware, `seed_demo` command |

## Scheduled jobs (cron / Task Scheduler)

```
python manage.py aggregate_analytics    # daily
python manage.py train_models           # weekly
python manage.py verify_ledger          # daily, alert on a non-zero exit code
python manage.py anchor_ledger          # optional, daily
python manage.py export_datalake --out datalake
```

## JSON API (read-only, 60 requests/min per client, never returns addresses)

`GET /api/v1/listings/?city=&type=&bedrooms_min=&page=` · `/api/v1/listings/<id>/` · `/api/v1/market/` · `/api/v1/ledger/head/` · `/api/v1/ledger/verify/<code>/` · `/api/v1/health/`. The rate limit uses Django's cache; with several server processes set `REDIS_URL`.

## Security

Strict Content-Security-Policy (no inline scripts), secure cookies/HSTS when `DJANGO_DEBUG=False`, throttled login and signing passwords, private addresses, escaped SVG charts, `select_for_update` on bookings, acceptances and ledger appends. Production: `docker build .` (gunicorn + WhiteNoise, `requirements-prod.txt`), pass secrets as environment variables, serve `media/` from storage you control. CI is in `.github/workflows/ci.yml`.

## Tests

```
pytest tests/test_rules.py tests/test_engines.py   # pure logic, no database needed
pytest                          # everything (needs pytest-django and PostgreSQL or SQLite)
```

## Troubleshooting

- `password authentication failed` -> fix `POSTGRES_PASSWORD` in `.env`.
- `could not connect to server` -> start PostgreSQL (Windows: Services -> postgresql-x64-NN) and check `POSTGRES_PORT`.
- Leave `POSTGRES_DB=` blank in `.env` to run on SQLite instead.
- After changing a model, run `python scripts/init_migrations.py` then `python manage.py migrate`.
