# api-server

API server for the Doki Stack platform. The Backend-for-Frontend (BFF) that connects the Next.js UI to agents and MCP servers. Handles authentication, authorization, SSE streaming, and request routing.

## Purpose

The API server is the single entry point for the Platform UI. It validates JWTs against Auth0, enforces RBAC, routes requests to agents and MCP servers, and streams real-time events via Server-Sent Events (SSE).

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | Go 1.22+ |
| Router | github.com/go-chi/chi/v5 |
| Database | github.com/jackc/pgx/v5 (PostgreSQL) |
| Auth | JWT validation against Auth0 JWKS (go-jose/v4) |
| Message Queue | github.com/rabbitmq/amqp091-go (RabbitMQ) |
| Cache | github.com/redis/go-redis/v9 (Dragonfly) |
| SSE | Standard net/http streaming |
| Observability | go.opentelemetry.io/otel |
| Logging | go.uber.org/zap |
| Shared Module | github.com/doki-stack/shared-go |

## API Routes

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/tasks` | Create a new task (sends to agent-orchestrator) |
| `GET` | `/api/v1/tasks` | List tasks for the current org |
| `GET` | `/api/v1/tasks/:id` | Get task details |
| `POST` | `/api/v1/tasks/:id/approve` | Approve a plan |
| `POST` | `/api/v1/tasks/:id/reject` | Reject a plan |
| `GET` | `/api/v1/tasks/:id/logs` | SSE log stream |
| `GET` | `/api/v1/audit` | Audit log |
| `GET` | `/api/v1/health` | Health check |

## Implementation Phase

**Phase 1** (Weeks 7-12) — Built alongside the Platform UI.

## License

Apache License 2.0 — see [LICENSE](LICENSE)
