# Local Development Setup

[Home](../README.md) · [Documentation Index](INDEX.md)

## Prerequisites

- Ruby `3.3.8` (see `.ruby-version`) and Bundler
- PostgreSQL 16+ with the `pgvector` extension enabled
- Python 3.12+ (for fixture validation and documentation checks)

## Clone and Install Dependencies

```bash
git clone https://github.com/jayant733/AI-Customer-Support-Desk.git
cd AI-Customer-Support-Desk
bundle install
```

## Database Configuration

Configure a dedicated local PostgreSQL database using environment variables (do not commit credentials):

```bash
export PGHOST=127.0.0.1
export PGPORT=5432
export PGUSER=postgres
export PGPASSWORD=postgres
export PGDATABASE=rails8_ai_support_desk_development
export PGTESTDATABASE=rails8_ai_support_desk_test
export RAILS_ENV=development
export M1_SYNTHETIC_DEMO=YES
```

Create and migrate the database, then seed the synthetic records:

```bash
bin/rails db:create db:migrate
bin/rails runner db/seeds/m1_full_business_records.rb
```

Additional seed scripts in `db/seeds/` load the knowledge base (`m2_knowledge_base.rb`) and synthetic ticket fixtures (`m3_synthetic_tickets.rb`).

## Running the App

```bash
bin/rails server -b 127.0.0.1 -p 3000
```

Open `http://127.0.0.1:3000/demo/sign_in` to pick a synthetic staff member for local exploration, or use `/auth/sign_in` for password-based sessions.

> Never expose `/demo/sign_in` on a public host. It is intended only for local development and testing.

## Optional Modal AI Services

The core support desk runs without GPU access. If you want to test live semantic search and reranking, configure the Modal services under `modal_app/` (`qwen3_embedding_service.py` and `qwen3_reranker_service.py`) along with their environment credentials and tokens.
