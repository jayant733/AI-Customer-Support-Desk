# Synthetic Demo Data

[Home](../README.md) · [Documentation Index](INDEX.md)

All organizations, users, policies, orders, invoices, and support tickets in this repository are synthetic fixtures created for development and testing.

## Fictional Organizations

| Organization | Domain | Sample Records |
| --- | --- | --- |
| **TeamFlow Cloud** | B2B SaaS | Workspaces, subscriptions, invoices, activation events, export jobs, API request logs, service incidents |
| **NovaMart Store** | E-commerce | Products, orders, order items, payments, partial shipments, returns, warranty claims |

## Policy Blueprints and Fixtures

- `data/policy/source_blueprint.json`: baseline synthetic business rules, tier limits, SLA targets, and reference cases for both organizations.
- `data/policy/canonical_blueprint.json`: reviewed baseline with `policy_approval`, `policy_version` (`1.0.0`), and English/Vietnamese implementation clarifications.
- `data/m1_business_records.json`: deterministic business records for TeamFlow Cloud and NovaMart Store.
- `data/m2/knowledge_drafts.json`: bilingual knowledge article drafts and policy mappings.
- `data/m3_synthetic_tickets.json`: synthetic ticket conversations across both organizations.

Run `python3 script/validate_approved_blueprint.py` to verify that policy invariants, quotas, and human-approval defaults remain intact.
