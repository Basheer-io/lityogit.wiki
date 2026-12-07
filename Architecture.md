# Architecture

## High-Level Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│   Server    │────▶│  Database   │
│  (Browser/  │     │  (Actix-    │     │ (PostgreSQL)│
│   Git CLI)  │     │   Web)      │     │             │
└─────────────┘     └──────┬──────┘     └─────────────┘
                           │
                    ┌──────▼──────┐
                    │   Cache     │
                    │   (Redis)   │
                    └─────────────┘
```

## Core Components

### Server (`src/main.rs`)
- Actix-web HTTP server
- Request routing and middleware
- Authentication/authorization

### Git Operations (`src/git/`)
- Repository management
- Git protocol handling (smart HTTP, SSH)
- Object storage abstraction

### Database (`src/db/`)
- SQLx with PostgreSQL
- Migrations in `migrations/`
- Models for users, repos, issues, PRs

### Web UI (`src/web/`)
- Server-rendered templates (Tera)
- HTMX for progressive enhancement
- Static assets in `assets/`

### API (`src/api/`)
- RESTful JSON API
- OpenAPI/Swagger docs at `/api/docs`

## Data Flow

1. **Git Push**: `git push` → HTTP handler → `git-receive-pack` → update refs → post-receive hooks → notifications
2. **Web Request**: Browser → Router → Handler → DB/Cache → Template → Response
3. **API Request**: Client → Router → Handler → Service → DB → JSON Response

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Actix-web | High performance, mature ecosystem |
| SQLx | Compile-time checked queries, async |
| Tera | Jinja2-like, familiar syntax |
| Redis | Sessions, caching, rate limiting |
| No ORM | Full control, simpler dependencies |

## Extending

- **Middleware**: Add to `src/middleware/`
- **Git hooks**: Implement in `src/git/hooks/`
- **Webhooks**: Configure in `src/webhooks/`
