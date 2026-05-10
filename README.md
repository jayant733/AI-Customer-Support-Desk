# AI Customer Support Desk

[![CI](https://github.com/jayant733/AI-Customer-Support-Desk/actions/workflows/ci.yml/badge.svg)](https://github.com/jayant733/AI-Customer-Support-Desk/actions/workflows/ci.yml)
![Ruby](https://img.shields.io/badge/Ruby-3.3.8-CC342D?logo=ruby&logoColor=white)
![Rails](https://img.shields.io/badge/Rails-8-D30001?logo=rubyonrails&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Multi-tenant customer support desk built with Ruby on Rails 8, PostgreSQL, `pgvector`, Hotwire, and optional Qwen3 retrieval services.

## Local Setup

```bash
git clone https://github.com/jayant733/AI-Customer-Support-Desk.git
cd AI-Customer-Support-Desk
bundle install

export RAILS_ENV=development
export M1_SYNTHETIC_DEMO=YES

bin/rails db:create db:migrate
bin/rails runner db/seeds/m1_full_business_records.rb
bin/rails server -b 127.0.0.1 -p 3000
```

See [docs/LOCAL_DEVELOPMENT.md](docs/LOCAL_DEVELOPMENT.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for more details.

## License

MIT — see [LICENSE](LICENSE). Copyright © 2026 Jayant Sharma.
