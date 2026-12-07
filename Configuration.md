# Configuration

All configuration is done via `config.toml` (or environment variables).

## Required Settings

```toml
[database]
url = "postgres://user:pass@localhost/lityogit"

[redis]
url = "redis://localhost:6379"

[server]
host = "0.0.0.0"
port = 3000
base_url = "http://localhost:3000"

[auth]
secret = "your-secret-key-here"  # Generate with: openssl rand -hex 32
session_ttl = 86400  # 24 hours
```

## Optional Settings

```toml
[git]
repos_path = "/var/lib/lityogit/repos"
max_repo_size = 1073741824  # 1GB

[storage]
type = "local"  # or "s3"
path = "/var/lib/lityogit/storage"

[email]
smtp_host = "localhost"
smtp_port = 587
smtp_user = ""
smtp_pass = ""
from_address = "noreply@localhost"

[webhooks]
timeout = 10
max_retries = 3

[rate_limit]
requests_per_minute = 60
burst = 10
```

## Environment Variables

All settings can be overridden with env vars (prefix `LITYOGIT_`):

```bash
LITYOGIT_DATABASE__URL=postgres://...
LITYOGIT_SERVER__PORT=3000
LITYOGIT_AUTH__SECRET=...
```

## Production Checklist

- [ ] Strong `auth.secret` (32+ random bytes)
- [ ] PostgreSQL with connection pooling
- [ ] Redis with persistence enabled
- [ ] Reverse proxy (nginx/Caddy) with TLS
- [ ] `base_url` set to public HTTPS URL
- [ ] Email configured for notifications
- [ ] Backup strategy for database + repos
