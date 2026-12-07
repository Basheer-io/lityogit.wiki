# API Reference

Base URL: `https://your-instance.com/api/v1`

## Authentication

```bash
# Get token
curl -X POST /api/v1/auth/login \
  -d '{"username": "user", "password": "pass"}'

# Use token
curl -H "Authorization: Bearer <token>" /api/v1/user
```

## Repositories

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/repos` | List user's repositories |
| POST | `/repos` | Create repository |
| GET | `/repos/{owner}/{name}` | Get repository |
| DELETE | `/repos/{owner}/{name}` | Delete repository |
| GET | `/repos/{owner}/{name}/git/refs` | List refs |
| GET | `/repos/{owner}/{name}/git/commits/{sha}` | Get commit |

## Issues

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/repos/{owner}/{name}/issues` | List issues |
| POST | `/repos/{owner}/{name}/issues` | Create issue |
| GET | `/repos/{owner}/{name}/issues/{number}` | Get issue |
| PATCH | `/repos/{owner}/{name}/issues/{number}` | Update issue |

## Pull Requests

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/repos/{owner}/{name}/pulls` | List PRs |
| POST | `/repos/{owner}/{name}/pulls` | Create PR |
| GET | `/repos/{owner}/{name}/pulls/{number}` | Get PR |
| POST | `/repos/{owner}/{name}/pulls/{number}/merge` | Merge PR |

## Users

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/user` | Current user |
| GET | `/users/{username}` | Get user |
| GET | `/users/{username}/repos` | User's repos |

## Webhooks

```bash
# Create webhook
curl -X POST /api/v1/repos/{owner}/{name}/hooks \
  -H "Authorization: Bearer <token>" \
  -d '{
    "url": "https://example.com/webhook",
    "events": ["push", "issues", "pull_request"],
    "secret": "webhook-secret"
  }'
```

## Pagination

All list endpoints support:
- `?page=1&per_page=30`
- Response headers: `Link`, `X-Total-Count`

## Rate Limits

- 60 requests/minute (authenticated)
- 10 requests/minute (unauthenticated)
- Headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`
