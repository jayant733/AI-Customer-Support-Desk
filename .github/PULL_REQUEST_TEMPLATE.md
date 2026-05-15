# Pull Request

## Summary

What changed and why? Link any related issue if applicable.

## Checklist

- [ ] Scope is focused on one change without unrelated refactoring
- [ ] Tenant isolation and `PlatformAdmin` boundaries are preserved
- [ ] No API keys, credentials, model weights, or real customer data included
- [ ] Migrations and synthetic seed/fixture scripts remain intact
- [ ] Local tests and doc checks run (`script/check_public_docs.py`, `script/validate_approved_blueprint.py`, `rails test`)

## Verification notes

Summarize commands run and results observed locally.
