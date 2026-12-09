# Screenshots

The API in use against the full compose stack (`task docker:up`: Postgres + RabbitMQ +
Keycloak). Every request below is a real call to the running API, made with
[Playwright](https://playwright.dev/)'s HTTP client using Keycloak tokens for the seeded
users (`operator`, `manager`, `barfly`; password `brewup`). Each request/response pair is
then rendered as a card and captured. The images live in `docs/assets/screenshots/`.

## 1. Production fills the warehouse

A `warehouse-operator` declares a finished production order. The command is accepted
(`202`), and the availability projection is updated from the resulting event:

![Production order](assets/screenshots/01-production-order.png)

## 2. A sales order is allocated by the saga

A `sales-manager` places an order. `POST` returns the pre-generated id at once, and the
read model reports `allocated` once the warehouse's order-allocation saga completes. The
stock goes down accordingly:

![Sales order allocated](assets/screenshots/02-sales-order-allocated.png)

## 3. Shortage → rejected + compensation

An order with one row the warehouse can't cover is `rejected`. The row that was already
allocated is given back (backward recovery), so the IPA stock is unchanged
([ADR 0008](adr/0008-order-allocation-saga.md)):

![Saga rejection and compensation](assets/screenshots/03-saga-rejected-compensated.png)

## 4. Authentication & RBAC

No token → `401`. Writes are gated by role (`sales-manager`, `warehouse-operator`), and
reads need only `viewer` ([ADR 0010](adr/0010-authentication-rbac-keycloak.md)):

![RBAC](assets/screenshots/04-rbac.png)

## 5. Paginated read models

Lists are enveloped as `{items, limit, offset}`:

![Paginated sales list](assets/screenshots/05-sales-list-paginated.png)

## 6. Operability

Open liveness/readiness probes and Prometheus metrics
([ADR 0011](adr/0011-api-hardening-operability.md)):

![Health and metrics](assets/screenshots/06-health-metrics.png)

## 7. Keycloak realm

The `brewup` realm at **http://localhost:8180** (`admin` / `admin`): test users and the
roles that gate the API.

![Keycloak users](assets/screenshots/07-keycloak-users.png)

![Keycloak roles](assets/screenshots/08-keycloak-roles.png)
