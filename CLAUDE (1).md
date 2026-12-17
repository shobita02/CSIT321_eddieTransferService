# CLAUDE.md: CSIT321 EDDIE transfer service

Final-year project (CSIT321, UOW) for Bored Owl Pty Ltd. Client contact: Jonathan Masters (Managing Director). Team: Shobita, Ayan, Araf, Masaki, Chris/Wai Hin. Code lives in `kat-transfer/`; its README and `docs/` are the source of truth for details.

## What this is

KAT (K4 Application Terminal, an Eclipse desktop app) records experiments into a local SQLite DB. We build the "CSIT321 Transfer Client" that ships that data to a remote PostgreSQL archive, plus an authenticated API and UI on top.

Current path:

`KAT SQLite -> transfer client (katxfer) -> NGINX -> authenticated API (katgateway) -> PostgreSQL (experimentaldata)`

- `katxfer/`: SQLite transfer loop and HTTP sink. `katgateway/`: FastAPI-style gateway, auth, validated models, the only code that touches PostgreSQL. `katapp/`: Windows desktop app (sign-in, background transfer, Credential Manager token). `tools/`, `schema/`, `deploy/`, `tests/`, `docs/`.
- The original design (client wrote straight to Postgres, see the project doc `transfer-service-design.md`, dated 01/10/26) is **superseded**: clients now only use HTTP and hold no DB credentials. Its reasoning on `xfer` and 0MQ still holds.

## Design decisions to preserve

- **`xfer` column is the whole state.** `xfer IS NULL` means not yet transferred. The service queries what is pending rather than trusting messages, so rows written while it was down are still found.
- **`xfer` is stamped only after the remote commits and the full acknowledgement (`committed`, `sent`, `applied`) arrives.** A crash in between causes a duplicate send absorbed by upserts, never a silent gap.
- **0MQ is an optimisation, the periodic sweep is the correctness mechanism.** PUB/SUB drops messages by design. Turning 0MQ off must leave the service fully working, only slower to react. See `docs/zeromq.md`.
- Identity keys: measurement `(systemid, run, row_no)`; environment `(systemid, timestamp)` (repeat keys keep the last sample). Original KAT schema is kept verbatim (Experiment / ExperimentalData / Environment). `data` is opaque JSON text, stored as PostgreSQL `json`. KAT epoch-ms timestamps become timezone-aware ISO 8601.
- Each table batch is atomic with its token-attributed audit record; parent, measurement and environment requests are separate transactions.
- Auth: per-user read/write tokens (SHA-256 hashed, 1 to 90 day expiry, revocable), sign-in via `POST /v1/auth/login` (scrypt passwords, rate-limited, HTTPS only except loopback). A 401/403 during transfer stops the service instead of retrying. Token creation uses a separate issuer DB login; the ingest role cannot create tokens or read password hashes.
- Postgres chosen over MySQL (meeting 11/09/26): comparable performance, and MySQL needs renaming `row`. Transfer service built as a separate program first, possibly a KAT plug-in later.

## Environment

- Dev server `192.168.40.100` (BoredOwl) via OpenVPN (personal `.ovpn`, never commit). Postgres on 5432, archive DB is **`experimentaldata`** (no space; `Skywards` is only the pgAdmin label, `boredowl` is the maintenance DB). Shared dev login `csit`.
- Team Linux accounts: SSH/VNC, Python 3.12, no sudo. Use a venv.
- **Credentials are in `VPN_2_email.pdf` in the claude.ai project. Never put them in this repo, a commit, or a doc.** This repo is public.
- Live URL `https://192.168.40.100/csit321` is a template. The HTTPS hostname, certificate, NGINX route and persistent service are not confirmed yet.
- Other repos: `boredowl-public/KAT` (was empty at last check).

## Commands (from `kat-transfer/`, Python 3.12+)

```
python -m pip install -r requirements.txt -r requirements-dev.txt
python tools/demo.py                    # local Docker stack + transfer from ~/katdata.db
docker compose -f docker-compose.yml -f docker-compose.test.yml up -d --build --wait
KAT_REQUIRE_PG=1 python -m pytest tests -q   # PowerShell: $env:KAT_REQUIRE_PG='1'
python -m katxfer.service --doctor | --status | --once
python tools/verify_transfer.py
python -m katapp -c config.toml         # desktop app
python tools/build_app.py               # dist/EddieTransfer.exe (pyinstaller==6.16.0)
python tools/package_server.py          # server-only source archive
```

Tests need PostgreSQL (docker test override publishes it on 127.0.0.1:25432) and only touch `kat_gateway_test`. CI: `.github/workflows/gateway-tests.yml`. Never drop or reset the live archive; migrations (`schema/migrations/002`, `003`) are additive and re-runnable.

## Open items

1. Live server checklist (`docs/per-user-auth-summary.md`): owner applies migrations 002/003 to `experimentaldata`; apply `deploy/grants.example.sql`; configure issuer login; add users and passwords; add NGINX `limit_req` lines.
2. Get Jonathan to confirm the HTTPS hostname, certificate and NGINX route, and a persistent service for the API (no sudo, so he installs it).
3. Questions still open for Jonathan: writing `xfer` back into KAT's SQLite (is WAL on? else use a sidecar DB); approval of the two partial indexes on `xfer IS NULL`; real 0MQ endpoint, topics and publish granularity; real `data` column format; whether `Environment` should get `UNIQUE (systemid, timestamp)`.
4. Swap the simulator for Jonathan's k4 fake-data generator; use real KAT once its source is available. Meeting also asked for `transferred`, real/fake and source columns (now `xfer`, `origin`, `src_host`).
5. Still to build: user sign-in/token UI, per-rig permissions, approved public-data policy, the web UI with authenticated frontend for API calls. `origin` and `src_host` are client-supplied, not verified identity. Backups and monitoring are deployment responsibilities.
