# AI Customer Support Desk

[![CI](https://github.com/jayant733/AI-Customer-Support-Desk/actions/workflows/ci.yml/badge.svg)](https://github.com/jayant733/AI-Customer-Support-Desk/actions/workflows/ci.yml)
![Ruby](https://img.shields.io/badge/Ruby-3.3.8-CC342D?logo=ruby&logoColor=white)
![Rails](https://img.shields.io/badge/Rails-8-D30001?logo=rubyonrails&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Qwen models: Apache 2.0](https://img.shields.io/badge/Qwen%20models-Apache--2.0-orange.svg)](docs/MODEL_LICENSES.md)

Multi-tenant customer support desk built with Ruby on Rails 8, PostgreSQL, `pgvector`, Hotwire, and optional Qwen3 retrieval services.

The app combines day-to-day support operations (tickets, customer profiles, staff RBAC, and versioned knowledge articles) with read-only AI search and explicit human approval for any customer-facing or state-changing action.

> Note: All organizations, staff accounts, policies, orders, and tickets in this repo are synthetic fixtures for development and testing. The passwordless `/demo/sign_in` route is strictly for local use.

## Features

- **Tickets & conversations**: Create, filter, assign, and update ticket statuses; post public replies or internal staff notes.
- **Customer & business context**: Read-only lookups for **TeamFlow Cloud** (subscriptions, invoices, activation events, export jobs, service incidents) and **NovaMart Store** (orders, payments, partial shipments, returns, warranty claims).
- **Multi-tenant RBAC**: Organization-scoped `Membership` roles (`owner`, `admin`, `agent`, `viewer`) enforced server-side via `SupportDeskAccessPolicy`.
- **Knowledge base**: Versioned articles (`KnowledgeArticle` / `KnowledgeArticleVersion`), side-by-side diffs, approval workflow, and chunked content.
- **AI-assisted search**: Optional `Qwen/Qwen3-Embedding-4B` + `pgvector` candidate retrieval, `Qwen/Qwen3-Reranker-4B` scoring, relevance/scope gates, and Solid Queue background runs (`KnowledgeAiSearchJob`).
- **Isolated Platform Admin**: Separate `PlatformAdmin` identity model with password login, TOTP MFA, recovery codes, login throttling, and dedicated audit logs (`/platform/*`). Platform admins cannot read tenant tickets or customer data.
- **Frontend**: Server-rendered ERB views with Turbo and Stimulus via Importmap and Propshaft (no Node bundler required).

## Architecture

```mermaid
flowchart LR
    Agent[Support agent browser] --> Rails[Rails 8 app]
    Rails --> Policy[Tenant RBAC & session auth]
    Rails --> DB[(PostgreSQL + pgvector)]
    Rails --> Queue[Solid Queue worker]
    Queue --> AI[Optional Modal Qwen3 services]
    AI --> DB
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for details on models, role boundaries, and the retrieval pipeline.

## Synthetic Demo Domains

| Organization | Scenario | Key Entities |
| --- | --- | --- |
| **TeamFlow Cloud** | B2B SaaS billing & workspaces | `TfWorkspace`, `TfSubscription`, `TfInvoice`, `TfActivationEvent`, `TfExportJob`, `TfServiceIncident` |
| **NovaMart Store** | E-commerce orders & fulfillment | `NmProduct`, `NmOrder`, `NmPayment`, `NmShipment`, `NmReturnRequest`, `NmWarrantyClaim` |

More details on fixtures and blueprints are in [docs/DEMO_DATA.md](docs/DEMO_DATA.md).

## Tech Stack

- **Backend**: Ruby 3.3.8, Rails 8.1, Active Record, PostgreSQL + `pgvector`
- **Background jobs**: Solid Queue (`AiSearchRun`, `KnowledgeAiSearchJob`, `MaintainAiSearchRunsJob`)
- **Frontend**: ERB, Turbo, Stimulus, Importmap, Propshaft
- **AI integration**: Modal ASGI services (`modal_app/`) using `Qwen/Qwen3-Embedding-4B` (`vector(2560)`) and `Qwen/Qwen3-Reranker-4B`
- **Testing**: Minitest (integration, job, service, unit tests) and Python fixture/doc checks

## Local Setup

Requirements: Ruby `3.3.8`, Bundler, PostgreSQL with the `pgvector` extension, and Python 3.12+.

```bash
git clone https://github.com/jayant733/AI-Customer-Support-Desk.git
cd AI-Customer-Support-Desk
bundle install

export PGHOST=127.0.0.1
export PGPORT=5432
export PGUSER=postgres
export PGPASSWORD=postgres
export PGDATABASE=rails8_ai_support_desk_development
export RAILS_ENV=development
export M1_SYNTHETIC_DEMO=YES

bin/rails db:create db:migrate
bin/rails runner db/seeds/m1_full_business_records.rb
bin/rails server -b 127.0.0.1 -p 3000
```

Visit `http://127.0.0.1:3000/demo/sign_in` for quick local account switching, or `/auth/sign_in` for password sign-in. See [docs/LOCAL_DEVELOPMENT.md](docs/LOCAL_DEVELOPMENT.md) for full setup notes.

## Running Tests

Set up a separate test database with `pgvector` enabled:

```bash
RAILS_ENV=test bin/rails db:migrate
RAILS_ENV=test bin/rails test
```

Static and fixture checks:

```bash
python3 script/check_public_docs.py
python3 script/validate_approved_blueprint.py
python3 -m unittest discover -s test -p 'test_m2_knowledge.py' -v
```

## Project Layout

```text
app/                  Controllers, models, services, jobs, helpers, views, Stimulus controllers
config/               Routes, locales, database/queue/environment configs
data/                 Policy blueprints and synthetic business/KB/ticket fixtures
db/                   PostgreSQL/pgvector migrations and seed scripts
docs/                 Architecture, local setup, security, API, and testing docs
lib/                  Preview and sandbox gates
modal_app/            Optional Qwen3 embedding and reranker Modal apps
preview/              Static HTML previews for KB and editorial review
review/               Evaluation manifests and editorial review datasets
script/               Validation, fixture generation, and verification utilities
test/                 Minitest suite and Python offline fixture/smoke tests
THIRD_PARTY_LICENSES/ Apache 2.0 license text for upstream Qwen models
```

## Documentation

- [Documentation Index](docs/INDEX.md)
- [System Architecture](docs/ARCHITECTURE.md)
- [Local Development](docs/LOCAL_DEVELOPMENT.md)
- [Synthetic Demo Data](docs/DEMO_DATA.md)
- [Routes and HTTP Endpoints](docs/API.md)
- [Security Boundaries](docs/SECURITY.md)
- [Testing and Verification](docs/TESTING.md)
- [Model Licenses](docs/MODEL_LICENSES.md)

## License & Maintainer

MIT License — see [LICENSE](LICENSE). Copyright © 2026 Jayant Sharma.

Maintainer: **Jayant Sharma** (`jayant.sharma2023@vitstudent.ac.in`)
