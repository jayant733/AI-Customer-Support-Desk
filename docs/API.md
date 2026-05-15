# Routes and HTTP Endpoints

[Home](../README.md) · [Documentation Index](INDEX.md)

Routes are defined in [`config/routes.rb`](../config/routes.rb).

## Health and Authentication

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/healthz` | Application health check (`HealthController#show`) |
| `GET/POST/DELETE` | `/demo/sign_in`, `/demo/sign_out` | Local-only synthetic staff demo switcher |
| `GET/POST/DELETE` | `/auth/sign_in`, `/auth/sign_out` | Password-based tenant staff sign-in |

## Tenant Workspace

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Staff dashboard |
| `GET/POST` | `/tickets`, `/tickets/new`, `/tickets/:id` | List, create, and inspect support tickets |
| `POST` | `/tickets/:ticket_id/ticket_messages` | Add public reply or internal note |
| `PATCH` | `/tickets/:id/status`, `/tickets/:id/assign` | Update ticket status or assignee |
| `GET/POST/PATCH` | `/customers`, `/customers/:id`, `/customers/:id/archive` | Manage tenant customer profiles |
| `GET/POST/PATCH` | `/staff_members` | Manage tenant staff memberships and roles |
| `GET/PATCH` | `/settings` | Organization settings |
| `GET/POST` | `/knowledge_articles`, `/knowledge_articles/:id`, `/knowledge_articles/:id/compare`, `/knowledge_articles/:id/approve` | Browse, compare versions, and approve KB articles |
| `GET/POST` | `/kb/ai-search`, `/kb/ai-search/runs/:id` | Trigger and poll async AI knowledge retrieval |
| `GET` | `/records/teamflow/invoice` | Read-only TeamFlow invoice/activation lookup |
| `GET` | `/records/novamart/order` | Read-only NovaMart order/shipment/return lookup |

## Platform Operations

| Method | Path | Purpose |
| --- | --- | --- |
| `GET/POST/DELETE` | `/platform/sign_in`, `/platform/mfa`, `/platform/sign_out` | Platform Admin password + TOTP MFA sign-in |
| `GET` | `/platform` | Platform operator dashboard |
| `GET/POST/PATCH` | `/platform/organizations`, `/platform/organizations/:id/lifecycle` | Organization onboarding and lifecycle actions |
| `POST/PATCH` | `/platform/organizations/:organization_id/owners` | Manage tenant owner assignments |
| `GET` | `/platform/audit` | Platform security and lifecycle audit log |
