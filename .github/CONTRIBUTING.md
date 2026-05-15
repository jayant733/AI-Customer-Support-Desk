# Contributing

Thanks for taking an interest in this project.

## Before opening a PR

1. Read [Architecture](../docs/ARCHITECTURE.md), [Security](SECURITY.md), and [Model licenses](../docs/MODEL_LICENSES.md).
2. Keep tenant authentication (`User`/`Membership`) and global `PlatformAdmin` identities strictly separate.
3. AI retrieval is read-only/assistive—never introduce automatic mutations or customer-facing sends from model output.
4. Reproduce bugs with synthetic data only. Never commit tokens, private keys, or real user records.

## Local checks

Follow [Local development](../docs/LOCAL_DEVELOPMENT.md) to set up PostgreSQL with `pgvector`, then run:

```bash
python3 script/check_public_docs.py
python3 script/validate_approved_blueprint.py
python3 -m unittest discover -s test -p 'test_m2_knowledge.py' -v
RAILS_ENV=test bundle exec rails test
```

## License

Contributions to project code are licensed under the [MIT License](../LICENSE). Upstream model weights and third-party packages retain their own licenses.
