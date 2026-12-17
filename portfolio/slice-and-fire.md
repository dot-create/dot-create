# Slice & Fire — WhatsApp-First Restaurant Ordering & Automation Platform

> A self-hosted direct-ordering platform for independent restaurants, combining conversational commerce, mobile web checkout and kitchen operations.

| Project profile | Details |
| --- | --- |
| Role | Solo full-stack developer |
| Domain | FoodTech · Conversational commerce · Business automation |
| Stack | Node.js, Express, SQLite, Vanilla JavaScript, WhatsApp Cloud API |
| Architecture | Event-driven, single-process application |
| Status | Feature-complete MVP; final production validation pending |
| Quality assurance | 361 passing automated assertions across 50+ scenarios, as reported in project documentation |

## Business problem and solution

Independent restaurants often rely on phone orders or third-party delivery marketplaces. Manual order-taking creates friction during busy periods, while marketplace commissions can reduce order margins. Slice & Fire gives restaurants a direct-to-customer channel using an interface customers already know: WhatsApp.

The platform is designed to reduce manual order entry, simplify fulfillment and preserve direct customer relationships without a separate customer app or marketplace commission on orders placed directly.

## Product experience

### Customer ordering

- Interactive WhatsApp menu with food categories, image and guided prompts.
- Guided and free-text ordering with order review, pickup or delivery selection and confirmation.
- Returning-customer shortcuts, saved name and address, and last-order reordering.
- Optional shared location pin for configurable distance-based delivery pricing.
- Mobile-first web cart accessed from a tokenized WhatsApp link, with server-side menu validation.
- Automated order-status notifications and the option to request human assistance.

### Restaurant operations

- Authenticated browser-based kitchen dashboard with periodic refresh and a clear order-state workflow: **new → preparing → done**.
- One-click status transitions with corresponding WhatsApp notifications.
- Separate two-way customer support handoff, allowing staff to respond without automated conversation interference.
- Map links for delivery orders with shared coordinates.

## Architecture

```mermaid
flowchart TD
    A[Customer on WhatsApp] --> B[WhatsApp Cloud API]
    B --> C[Express webhook signature verification]
    C --> D[Deduplication and per-customer serialization]
    D --> E[Deterministic conversation engine]
    E --> F[(SQLite WAL)]
    A --> G[Tokenized mobile web ordering]
    G --> H[Server-side order validation]
    H --> F
    F --> I[Kitchen dashboard]
    I --> J[Order status and human handoff]
    J --> K[Resilient WhatsApp client]
    E --> K
    K --> B
```

A single Node.js process uses SQLite in write-ahead logging (WAL) mode to persist sessions, orders, web-order tokens and handoff conversations. The framework-free frontend and prepared SQL statements minimize dependency and infrastructure overhead. No Redis, separate message broker, ORM or frontend build step is required by the current design.

## Engineering decisions

| Decision | Why it matters |
| --- | --- |
| Deterministic parser and 10-state conversation engine | Delivers predictable guided and free-text ordering without LLM inference costs or model availability dependencies. |
| Resilient WhatsApp API integration | Explicit request timeouts, fallback handling, per-recipient exponential backoff and credential-safe error logging address transient integration failures. |
| Per-customer asynchronous mutex | Serializes messages from each customer while allowing others to proceed concurrently, reducing session race conditions. Deduplication handles repeat deliveries separately. |
| Atomic single-use web-order tokens | Conditional database updates prevent multiple successful claims of one token; order creation and token consumption must remain transactionally consistent. |
| Webhook authentication and input validation | HMAC-SHA256 signature verification, expiring tokens, rate limits and authoritative menu validation protect ordering workflows. |
| Haversine distance calculation | Computes configurable straight-line delivery tiers from shared coordinates without a paid mapping API. Straight-line distance is not driving distance. |
| Graceful shutdown | Handles server termination and closes the database cleanly, with a bounded shutdown fallback. |

## Testing and reliability

The documented test suite reports **361 passing assertions across 50+ scenarios**. A single-process integration harness starts the Express application, simulates external API responses, exercises signed webhook requests, and verifies database state and outbound messages.

Coverage includes:

- Webhook signature verification, guided and free-text ordering, interactive buttons and image menus.
- Returning-customer information, reorder shortcuts, delivery-area rules, distance pricing and location pins.
- Staff handoffs, dashboard authentication and order-status transitions.
- Web ordering endpoints, token handling and batched webhook concurrency.
- API reliability handling and isolated test-data cleanup.

The harness is designed to run without live external service calls. These figures are reported in the supplied project documentation; they have not been independently rerun for this showcase. Production-number end-to-end tests, failure recovery, capacity testing and deployment checks remain important before a customer-facing rollout.

## Business economics — illustrative scenario

Consider a shop processing 500 direct orders per month, with an assumed average order value of $12 and an assumed 25% marketplace commission.

| Cost component | Illustrative calculation | Monthly cost |
| --- | --- | ---: |
| Marketplace commission | 500 × $12 × 25% | $1,500 |
| Direct-order messaging | 500 × assumed $0.12 per order | $60 |
| Difference between modeled costs | $1,500 − $60 | $1,440 |

This is a scenario, not a measured customer case or current provider tariff. The $0.12 input is illustrative; actual WhatsApp fees vary by market, message category, applicable service windows, and message volume. Hosting, payment processing, staffing, delivery and other expenses are excluded. Direct orders do not incur marketplace commission but may still incur operational costs.

The documented web ordering path uses approximately two WhatsApp messages for link delivery and order confirmation, compared with approximately ten messages during a typical conversational ordering flow. Actual totals depend on customer choices and additional notifications.

## Technology stack

- **Backend:** Node.js, Express, Axios
- **Data:** SQLite (better-sqlite3), WAL, prepared statements
- **Frontend:** Mobile-first HTML, CSS and Vanilla JavaScript
- **Integration:** WhatsApp Cloud API, signed webhooks, REST interfaces
- **Documentation:** Pandoc and headless Chrome for the operator PDF manual

## Lessons learned

- Select the simplest architecture that satisfies product requirements: deterministic intent parsing avoids unnecessary inference dependencies.
- Design integrations for failure, not only successful API responses.
- Combine targeted unit tests with in-process integration tests to exercise real state transitions and database behavior.
- A lean frontend can support fast development and straightforward deployment without requiring a framework or build pipeline.

## Roadmap

- Operational analytics: order volume, average order value, repeat-customer rate and popular items.
- Kitchen ticket printing using ESC/POS-compatible hardware.
- Multi-tenant support: tenant-scoped data, isolated authorization, shop configuration, webhook routing and migrations.
- Localization and expanded Roman Urdu ordering support.
- Production readiness: complete live-number acceptance tests, secure deployment, backup and restore drills, monitoring and capacity benchmarks.

## Scope and confidentiality

This portfolio entry combines the product demonstration and author-provided technical description. It does not claim independently verified production traffic, revenue, performance or realized savings. Proprietary source code, credentials and customer information remain private. The original promotional video is not currently embedded in this repository.

[Back to portfolio](../README.md)
