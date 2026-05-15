# Security Policy

## Scope

This repository is a development and evaluation project running on synthetic business fixtures rather than a hosted production SaaS. Security reports should target reproducible issues on the `main` branch.

## Reporting a vulnerability

Email **jayant.sharma2023@vitstudent.ac.in** with:

- Affected commit or file path
- Minimal reproduction using synthetic fixtures
- Expected impact and sanitized logs

Please do not open public issues with exploit payloads, credentials, or sensitive deployment details.

## Core security boundaries

- Tenant `User`/`Membership` accounts and `PlatformAdmin` accounts are completely separate models and sessions.
- All tenant access checks are enforced server-side on every controller/service action.
- AI retrieval suggestions cannot approve KB versions, trigger refunds, update orders, or send replies automatically.
- Passwordless `/demo/sign_in` is strictly for local synthetic testing and must never be exposed publicly.

See [docs/SECURITY.md](../docs/SECURITY.md) for architecture details.
