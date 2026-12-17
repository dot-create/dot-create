# AB Solid — Construction Inspection & Project Management SaaS

**A full-stack SaaS platform for construction inspection, safety coordination, and project management.**

AB Solid connects office teams and field inspectors through a web application and dedicated mobile API. It digitizes the inspection lifecycle, helping construction and safety-coordination firms manage clients, projects, inspection schedules, deviations, scoring, and report delivery.

**Professional contribution:** Laravel API development and Angular application features as part of the AB Solid engineering team.

**Platform:** [app-solid.be](https://app-solid.be)  
**Languages:** Dutch · English · French  
**Status:** In production use, with ongoing development (as described in the project brief).

[Workflow](#inspection-lifecycle) · [Core modules](#core-modules) · [Architecture](#system-architecture) · [Engineering highlights](#engineering-highlights) · [Technology stack](#technology-stack)

---

## Inspection lifecycle

![Complete inspection lifecycle: onboarding clients, planning projects, field inspections, scoring and PDF report delivery](../assets/ab-solid-inspection-workflow.svg)

1. **Onboard:** Administrators manage clients, contractors, contacts, and contracts.
2. **Plan:** Configure projects, assign inspectors, and define inspection frequency and scoring systems.
3. **Inspect:** Field inspectors record deviations, severity, photographs, measurements, and follow-up actions.
4. **Score:** Calculate the inspection score using severity-based rules and client-specific configurations.
5. **Report:** Generate a branded PDF with inspector signatures and send it to the client and internal archive.

Historical inspections, project records and reports remain available for search, filtering, and Excel export.

## Core modules

| Module | Functionality |
| --- | --- |
| Dashboard | Project, inspector and client statistics; summary cards and charts. |
| Projects | Active and closed projects, assignments, inspection history, documents and activity logs. |
| Inspections | Create, edit or clone inspections; document deviations and photos; score and send reports. |
| Contacts, clients and contractors | Record management, search, pagination and Excel import with deduplication. |
| Contracts | Contract lifecycle, inspector assignments and attachments. |
| Planning | Weekly inspector calendar, map view and open inspections. |
| Users and roles | User invitations, module-level permissions and role management. |
| Settings and profile | Checklists, scoring rules, email templates, language and two-factor authentication. |
| Mobile API | Scoped endpoints supporting the companion Flutter field-inspection app. |

## System architecture

![High-level architecture showing Angular and Flutter clients, Laravel API, services, relational database and communications](../assets/ab-solid-architecture.svg)

The monorepo contains two coordinated applications: a Laravel REST backend and an Angular single-page frontend. The field-inspector app integrates through a scoped mobile API. Keeping the web applications together supports coordinated feature and schema changes.

The backend organizes controllers by feature, uses dedicated single-action classes for endpoint responsibilities, and provides consistent JSON response structures. The frontend is built around standalone components, Angular signals, OnPush change detection, and reusable interface primitives.

## Engineering highlights

### Role-based access control

A centralized permissions matrix maps roles to module abilities. Protected API operations enforce authorization on the server, and the frontend uses authenticated permission data to inform navigation and available actions. The mobile API is scoped to the inspector's assigned projects.

### Excel import and data integrity

Downloadable templates include dropdowns and flexible column-header matching. The import workflow uses case-insensitive deduplication, VAT-number validation, and database-level coordination for concurrent imports.

### Automated scoring and PDF reports

Inspection deviations carry configurable severity levels. Scoring rules can vary by client and use templates from prior inspections. Branded reports bring together scores, deviation photographs, follow-up contacts and signatures; sending a report also supports internal email archiving.

### Trilingual application

Dutch, English and French translations are managed through a shared localization layer with user-specific language preferences. Settings support translation updates without requiring a frontend redeploy.

### Frontend usability

List pagination persists in URLs, allowing users to refresh or navigate back while retaining list state. Progressive disclosure keeps list views concise and presents related documents and activity history in detail views.

### Authentication and application security

Laravel Sanctum bearer-token authentication, time-based two-factor authentication, signed onboarding and password-reset flows, server-side access checks and authentication rate limits support secure application workflows.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Backend | Laravel 12, PHP 8.2+, Sanctum, Eloquent |
| Frontend | Angular 21, TypeScript, standalone components, signals, RxJS, Tailwind CSS 4, Angular Material |
| Field application | Flutter companion app via dedicated REST API |
| Documents and data | PhpSpreadsheet, DomPDF, relational storage (SQLite in development; MySQL or PostgreSQL support) |
| Visualization and editing | Leaflet, Chart.js, Quill |
| Infrastructure | Database-backed sessions, cache and queues; SMTP email; Netlify-ready frontend configuration |
| Testing tooling | PHPUnit 11, Vitest |

## Project status and credits

AB Solid is an ongoing professional team project. Its product capabilities and technical details are described from the supplied project brief; this showcase does not claim independently measured performance, test results, or sole authorship.

Built and maintained by the **AB Solid engineering team**. My portfolio contribution focuses on Laravel APIs and Angular application features.

This is a documentation-only case study. Client-owned source code, credentials, production records and internal implementation details are not published.

[Visit the platform](https://app-solid.be) · [Back to my GitHub profile](https://github.com/dot-create)
