# reliable-invoice-delivery

Invoice delivery to a deliberately unreliable ERP, with no lost and no duplicate invoices, verified by seeded chaos testing under load.

[![Invoice service tests](https://github.com/metinkaryagdi/reliable-invoice-delivery/actions/workflows/invoice-service-tests.yml/badge.svg)](https://github.com/metinkaryagdi/reliable-invoice-delivery/actions/workflows/invoice-service-tests.yml)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4)

Detailed documentation is in Turkish.

## Headline results

- **Tests:** 829 automated tests, all passing: 623 in the invoice service (143 of them integration tests against real PostgreSQL and
  Keycloak containers), 167 in the ERP simulator, 39 in the operations UI. [Commands and output](docs/results/2026-12-tests.md).
- **Load** (single machine, Docker Compose): 50 invoices/s for 5 minutes; 14,994 requests, all accepted. `POST /api/v1/invoices`
  p50 / p95 / p99: 3.7 / 6.0 / 13.0 ms. Queue drained after 39 min 37 s; 0 lost, 0 recorded twice. [Details](docs/results/2026-12-load.md).
- **Chaos** (same machine): 2 runs, random seeds 41933 and 281028, all 8 fault types under load. Both GREEN: every guarantee held,
  settled ~11 min after the last fault. Invoices accepted after the last 5-minute backup are lost with the database in the
  database-loss fault (664 and 949) and are counted separately. [Details](docs/results/2026-12-chaos.md).

## The problem

A real ERP does not always answer cleanly. It can say it is busy, return an error, or answer late. It can return an error and still
record the invoice. The webhooks that report the outcome can be lost, delivered twice or arrive out of order. Under those conditions
it is hard to make sure every invoice reaches the ERP and none is recorded twice.

## Guarantees

- No invoice that received `202 Accepted` is lost.
- No invoice is recorded twice in the ERP.
- A cancellation never reaches the ERP before the invoice it cancels.
- Once the faults stop and the queue drains, no invoice or cancellation is left stuck, and a final reconciliation finds nothing to
  fix or report.

## How it works

```mermaid
flowchart LR
    S["Order system"] -- "1. invoice (POST)" --> IS["Invoice Service<br/>invoice and outbox row<br/>written together"]
    IS -- "2. delivers in the background,<br/>retries on failure" --> ERP["ERP Simulator<br/>(deliberately faulty)"]
    ERP -- "3. signed webhook<br/>received / approved / rejected / cancelled" --> IS
    IS -- "4. reconciliation:<br/>compares both sides" --> ERP
    OP["Operations UI"] -- "monitors, intervenes" --> IS
    KC["Keycloak"] -. "login and roles" .-> OP
    IS -. "metrics and traces" .-> MON["Prometheus · Grafana<br/>Alertmanager · Jaeger"]
```

1. **Accept.** The invoice and its outbox row are written in one database transaction (transactional outbox), and the request gets
   `202` at once. The invoice is safe even if the ERP is down.
2. **Deliver.** Workers claim due rows with `FOR UPDATE SKIP LOCKED` under a lease (`locked_until` plus a `claim_token`), so two
   workers never send the same row and a late result from an expired lease is discarded. On `429` the worker waits for
   `Retry-After`; on errors and timeouts it uses exponential backoff with jitter, up to 10 attempts. Before any resend it asks the
   ERP whether it already has the invoice. A cancellation is not claimed while its invoice's delivery is still pending, so it
   cannot overtake the invoice.
3. **Webhooks.** Every ERP webhook is HMAC-verified. A duplicate is only counted, and an out-of-order webhook cannot move an invoice
   back to an earlier status.
4. **Reconciliation.** Every hour, or on demand, one service copy (holding a PostgreSQL advisory lock) compares its records with the
   ERP's. It fixes what it safely can and reports the rest to the operator.

## How it's verified

- **Chaos automation** ([`chaos/kaos.ps1`](chaos/kaos.ps1)): 8 fault types, each once per run, under load: ERP crash, ERP slowdown,
  network partition, worker kill, service copy kill, lost and duplicated webhooks, database loss with restore from backup, and an
  ERP v1→v2 switch. The plan comes from a seed, so a run can be repeated. Faults start in random order, at most 3 overlap, and
  cancellations are requested throughout. After the system settles, all guarantees are checked together.
- **Integration tests on real infrastructure:** Testcontainers starts PostgreSQL 17 and Keycloak; the authentication tests run the
  service's full HTTP pipeline with real tokens. Examples: two workers claiming at the same moment never take the same outbox row
  (`OutboxClaimTests`); the same webhook arriving 10 times at once is processed once (`WebhookEventTests`);
  after Keycloak rotates its signing key, new tokens are accepted and tokens signed with the removed key are rejected, without
  restarting the service (`KeyRotationTests`).
- **Load test:** k6 at a constant arrival rate; the run fails if `POST /api/v1/invoices` p95 exceeds 200 ms. Full test list and how
  to read a chaos result: [docs/testler.md](docs/testler.md).

## A bug the chaos run found

During a network partition, a POST could time out on the service side while its bytes were still waiting in the kernel. The service
gave up, later asked the ERP whether it had the invoice, got "no", and sent it again. When the network came back, the old POST
arrived too, and the ERP recorded the invoice twice. The fix: on timeout the ERP connection is closed with a TCP RST, so the kernel
drops the data it has not delivered yet. The edge case that remains, and why it is only possible while ERP v1 is enabled, is
described under "Çift kayıt" in [docs/invoice-service.md](docs/invoice-service.md#outbox-worker).

## Also included

- [Security review](docs/SECURITY-REVIEW.md): findings by severity (OWASP Top 10:2025), fixed or kept as recommendations.
- [Disaster recovery runbook](docs/FELAKET-KITAPCIGI.md): operator steps to restore the invoice database from backup.
- [ERP v1→v2 migration](docs/ERP-GECIS.md): a gradual, reversible switch by percentage of traffic.
- [Monitoring](docs/izleme.md): Prometheus metrics, a Grafana dashboard, Alertmanager alerts, Jaeger traces of each delivery.

## Tech stack

.NET 10, ASP.NET Core, EF Core, PostgreSQL, React + TypeScript (Vite), Keycloak, OpenTelemetry, Prometheus, Grafana, Alertmanager, Jaeger, k6, Testcontainers, Docker Compose.

## Quick start

Requirements: Docker with Compose, and bash with `openssl` (Git Bash on Windows has both). The tests also need the .NET 10 SDK and Node.js 22; the chaos and measurement scripts are Windows PowerShell and expect Git Bash in `C:\Program Files\Git`.

1. Create `.env` (no passwords are kept in the repository; this fills every empty value in `.env.example` at random):
   ```bash
   awk -F= '/^[A-Z_]+=$/{ cmd = ($1=="MONITORING_COOKIE_SECRET") ? "openssl rand -hex 16" : "openssl rand -hex 24"; cmd | getline v; close(cmd); print $1"="v; next } {print}' .env.example > .env
   ```

2. Start everything:
   ```bash
   docker compose up -d --build
   ```

3. Open the operations UI at http://localhost:5100 and log in as `operator` with `TEST_OPERATOR_PASSWORD` from `.env` (read-only
   user: `izleyici`, `TEST_IZLEYICI_PASSWORD`).

4. Send invoices. The load test sends 50 invoices/s for 5 minutes; watch them move through the UI:
   ```bash
   docker compose run --rm k6
   ```

| Service | Address |
|---|---|
| Operations UI | http://localhost:5100 |
| Invoice Service API | http://localhost:5090 (needs a Keycloak token; sample requests in the [`.http` file](invoice-service/src/InvoiceService.Api/InvoiceService.Api.http)) |
| ERP Simulator API (Swagger) | http://localhost:5080/swagger |
| Grafana | http://localhost:3000 (`admin` / `GRAFANA_ADMIN_PASSWORD`) |
| Prometheus, Alertmanager, Jaeger | http://localhost:9090, http://localhost:9093, http://localhost:16686 (log in through Keycloak as `operator`) |
| Keycloak admin console | http://localhost:8080 (`admin` / `KEYCLOAK_ADMIN_PASSWORD`) |

Setup details (volumes created before `.env`, migrations, a second service copy): [docs/kurulum.md](docs/kurulum.md).

## Repository layout

| Folder | Contents |
|---|---|
| [`invoice-service/`](invoice-service/) | The main service (.NET 10, PostgreSQL): Domain / Application / Infrastructure / Api layers and their tests |
| [`erp-simulator/`](erp-simulator/) | ERP simulator that misbehaves on purpose (.NET 10, PostgreSQL) |
| [`operations-ui/`](operations-ui/) | Operations UI (React + TypeScript, Vite, nginx) |
| [`keycloak/`](keycloak/) | Realm definition: roles, clients and test users |
| [`monitoring/`](monitoring/), [`alert-receiver/`](alert-receiver/) | OpenTelemetry Collector, Prometheus, alert rules and Grafana dashboard; a receiver that logs alerts |
| [`load-test/`](load-test/) | k6 load test |
| [`chaos/`](chaos/) | Chaos automation: injects faults under load and checks the guarantees |
| [`scripts/`](scripts/) | Database restore from backup and other helper scripts |
| [`manual-tests/`](manual-tests/) | Each day's checklist scripts (`gunN/`) |
| [`docs/`](docs/) | Detailed documentation and measurement results |

## Documentation

| Document | Read it when you want to… |
|---|---|
| [docs/kurulum.md](docs/kurulum.md) | set up the stack beyond the quick start: ports, databases, migrations |
| [docs/invoice-service.md](docs/invoice-service.md) | understand the main service: endpoints, authentication, outbox worker, webhooks, reconciliation, backups |
| [docs/erp-simulator.md](docs/erp-simulator.md) | know which faults the simulator produces and how to configure them |
| [docs/operasyon-ekrani.md](docs/operasyon-ekrani.md) | use the operations UI and its interventions |
| [docs/izleme.md](docs/izleme.md) | find a metric, dashboard panel, alert or trace |
| [docs/testler.md](docs/testler.md) | run the tests, the load test or the chaos automation, and read their results |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | learn the code structure: layers, ports, flows and design decisions |
| [docs/SECURITY-REVIEW.md](docs/SECURITY-REVIEW.md) | see the security findings and how they were handled |
| [docs/FELAKET-KITAPCIGI.md](docs/FELAKET-KITAPCIGI.md) | recover after the invoice database is lost |
| [docs/ERP-GECIS.md](docs/ERP-GECIS.md) | move from the ERP's v1 API to v2 |
| [docs/gunler.md](docs/gunler.md) | see what was delivered on each day of the internship |
| [docs/results/](docs/results/) | check how the numbers above were measured |

## Context

Built during a 26-day internship at Obase. Each day's delivered state is preserved as a git tag (`gun-1` … `gun-26`); see [docs/gunler.md](docs/gunler.md).
