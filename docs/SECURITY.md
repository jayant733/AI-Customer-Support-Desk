# Security Boundaries

[Home](../README.md) · [Documentation Index](INDEX.md)

This codebase is a development and evaluation application using synthetic data, not a hardened production deployment. The following boundaries are enforced in application code and covered by integration tests:

## Tenant Isolation

- Business records, tickets, customers, and knowledge articles belong to a single `Organization`.
- Authorization is checked server-side in controllers and `SupportDeskAccessPolicy` based on the authenticated user's `Membership` role (`owner`, `admin`, `agent`, `viewer`).
- Cross-tenant identifiers passed in params or retrieved via search cannot leak records from another organization.

## Platform Admin Separation

- `PlatformAdmin` is an isolated model with dedicated routes (`/platform/*`), password sessions, TOTP MFA (`PlatformTotp`), recovery codes (`PlatformMfaRecovery`), and throttling (`PlatformLoginThrottle`).
- Platform administrators can manage organization lifecycles and view platform audit events, but cannot read tenant tickets or customer data.

## AI Assist Guardrails

- Knowledge search queries only run against approved knowledge versions inside the caller's organization.
- Relevance and scope gates filter unsupported candidates before rendering suggestions.
- AI outputs never write business records, approve articles, issue refunds, or send customer replies automatically.

## Demo Sign-In Restriction

`/demo/sign_in` provides passwordless switching between synthetic accounts for local development only and must not be enabled on publicly exposed hosts.
