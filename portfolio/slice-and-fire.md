# Slice & Fire — WhatsApp-first restaurant ordering platform

**Full-stack development · Conversational commerce · Restaurant automation**

**Stack:** Node.js, Express, SQLite (better-sqlite3), HTML, CSS, JavaScript, WhatsApp Cloud API  
**Status:** MVP; production validation pending.  
**Testing:** 361 passing automated assertions reported in project documentation.

## Product overview

Slice & Fire helps independent food businesses accept direct orders through WhatsApp and a mobile web ordering interface, manage fulfillment through a kitchen dashboard, and maintain direct customer relationships without third-party aggregator commissions.

## Business problem

Phone-based ordering creates manual transcription and coordination work, especially during busy periods. Aggregator-based ordering can introduce substantial commissions and limit direct customer relationships. Slice & Fire provides an alternative direct-ordering channel. Actual savings depend on order volumes, order values, messaging fees, hosting and fulfillment costs.

## Product capabilities

| Customer ordering | Restaurant operations |
| --- | --- |
| Grouped menu with image and interactive prompts | Kitchen board with periodic refresh |
| Guided and free-text ordering | New → preparing → done workflow |
| Pickup, delivery, review and confirmation | Automated WhatsApp status notifications |
| Returning-customer reorder shortcuts | Two-way human support handoff |
| Location sharing and distance-based delivery pricing | Map links for delivery locations |
| Mobile web cart via expiring single-use links | Server-side menu and order validation |

The web ordering path is designed to reduce conversational message exchanges while preserving a WhatsApp-based entry and confirmation experience.

## System architecture

```mermaid
flowchart TD
    A[Customer on WhatsApp] --> B[WhatsApp Cloud API]
    B --> C[Verified Express webhook]
    C --> D[Per-customer concurrency control]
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

A lightweight, single-process architecture minimizes infrastructure complexity. SQLite stores sessions, orders, ordering tokens and support conversations. Capacity and production availability require load and deployment testing.

## Engineering highlights

| Design decision | Engineering value |
| --- | --- |
| Deterministic state machine and intent parser | Predictable ordering behavior without LLM inference dependencies |
| Per-customer asynchronous mutex | Serializes concurrent session updates while allowing independent customers to progress |
| Atomic single-use ordering tokens | Prevents concurrent reuse of the same order link |
| HMAC-SHA256 webhook verification | Validates incoming webhook authenticity |
| Expiring tokens, rate limits and server-side validation | Reduces abuse and untrusted cart submissions |
| HTTP timeouts, recipient backoff and credential-safe error handling | Improves integration resilience and protects secrets in logs |
| Haversine distance calculation | Supports configurable straight-line delivery zones without paid mapping API calls |
| Graceful shutdown | Supports orderly server and database closure |

## Quality assurance

Project documentation reports 361 passing automated assertions, including reliability-layer unit tests, 20+ end-to-end webhook scenarios, dashboard authentication and status transitions, support handoff, 13 web-form endpoint scenarios and three web-form bot integration scenarios. The isolated dry-run harness uses test records and avoids external service calls.

These results are reported by the project documentation, not independently rerun for this portfolio. Live production-number ordering, returning-customer behavior and deployment capacity remain subject to validation.

## Business and engineering outcomes

- Direct ordering without a separate consumer app installation.
- Reduced manual order transcription and improved staff visibility as design objectives.
- Low-infrastructure deployment design without a required Redis, queue or microservice stack.
- No LLM inference dependency or paid mapping API requirement for distance calculations.

## Scope and confidentiality

This showcase is based on the supplied product demonstration and technical project description. It does not claim verified production traffic, revenue, cost savings or load-test results. Proprietary source code, credentials, customer records, detailed operational security configuration and the original promotional video are not published here.

[Back to portfolio](../README.md)
