# Testing and Verification

[Home](../README.md) · [Documentation Index](INDEX.md) · [CI Workflow](../.github/workflows/ci.yml)

## Test Suites

| Check | Command | Scope |
| --- | --- | --- |
| Rails suite | `RAILS_ENV=test bundle exec rails test` | Models, controllers, tenant RBAC, platform admin isolation, jobs, and services |
| Autoloading | `bundle exec rails zeitwerk:check` | Rails constant and directory autoloading |
| Knowledge fixtures | `python3 -m unittest discover -s test -p 'test_m2_knowledge.py' -v` | Bilingual KB fixture integrity and boundary checks |
| Policy blueprint | `python3 script/validate_approved_blueprint.py` | Policy baseline invariants and approval defaults |
| Documentation | `python3 script/check_public_docs.py` | Markdown links, badges, and secret safety |

## Preparing the Test Database

Before running the Rails suite locally, make sure PostgreSQL with `pgvector` is running and migrate the test database:

```bash
RAILS_ENV=test bundle exec rails db:migrate
RAILS_ENV=test bundle exec rails test
```

## CI Pipeline

GitHub Actions (`.github/workflows/ci.yml`) runs two jobs on push to `main` and on pull requests:

1. **Documentation and fixtures**: runs `check_public_docs.py`, `validate_approved_blueprint.py`, and `test_m2_knowledge.py`.
2. **Rails / PostgreSQL / pgvector**: provisions `pgvector/pgvector:pg16`, installs Ruby 3.3.8 + gems, migrates the test database, runs `zeitwerk:check`, and executes the full Rails test suite.
