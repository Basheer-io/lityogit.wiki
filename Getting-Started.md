# Getting Started

## Prerequisites

- Rust 1.75+
- PostgreSQL 14+
- Redis 7+
- Git 2.40+

## Installation

### From Source

```bash
git clone https://github.com/Basheer-io/lityogit.git
cd lityogit
cargo build --release
```

### Docker

```bash
docker run -d \
  -p 3000:3000 \
  -v lityogit-data:/data \
  -e DATABASE_URL=postgres://user:pass@db/lityogit \
  -e REDIS_URL=redis://redis:6379 \
  basheer/lityogit:latest
```

## Quick Start

1. **Configure the database:**
   ```bash
   cp config.example.toml config.toml
   # Edit config.toml with your database/redis URLs
   ```

2. **Run migrations:**
   ```bash
   cargo run -- migrate
   ```

3. **Start the server:**
   ```bash
   cargo run -- serve
   ```

4. **Visit** `http://localhost:3000` and create your first account.

## First Repository

1. Click "New Repository" in the top navigation
2. Fill in the repository details
3. Push your code:
   ```bash
   git remote add origin http://localhost:3000/username/repo.git
   git push -u origin main
   ```

## Next Steps

- [Configuration](Configuration) - Customize your instance
- [Architecture](Architecture) - Understand the internals
- [API Reference](API-Reference) - Integrate with the API
