# api-server — High-Level Design

## Overview

The API server is the Backend-for-Frontend (BFF) for the Doki Stack platform. All UI requests flow through this service. It authenticates users via Auth0 JWT tokens, enforces RBAC, proxies requests to agents and MCP servers, and streams real-time events to the UI via SSE.

## Architecture

```
api-server/
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── handler/               # HTTP route handlers
│   │   ├── task.go            # CRUD + approve/reject
│   │   ├── audit.go           # Audit log queries
│   │   ├── stream.go          # SSE streaming endpoint
│   │   └── health.go          # Health and readiness
│   ├── middleware/             # Auth, RBAC, rate limiting
│   │   ├── auth.go            # JWT validation against Auth0 JWKS
│   │   ├── rbac.go            # Role-based access control
│   │   └── ratelimit.go       # Per-user rate limiting via Dragonfly
│   ├── service/               # Business logic
│   │   ├── task.go
│   │   └── event.go           # RabbitMQ consumer for SSE
│   ├── repository/            # Data access (PostgreSQL)
│   │   └── task.go
│   └── model/
│       └── task.go
├── go.mod
├── Dockerfile
├── openapi.yaml
└── README.md
```

## Key Flows

**Task Creation:**
```
UI → POST /api/v1/tasks → Validate JWT → Check RBAC → Insert task in PG → Send to agent-orchestrator via HTTP → Return task ID
```

**Real-Time Streaming:**
```
Agent events → RabbitMQ → api-server consumer → SSE endpoint → UI
```

**Approval Flow:**
```
UI → POST /api/v1/tasks/:id/approve → Validate JWT → Check Approver role → Update PG → Notify agent-orchestrator → Return success
```

## Dependencies

| Dependency | Type |
|-----------|------|
| `shared-go` | Go module |
| `db-schemas` | SQL migrations |
| Auth0 | JWT validation (JWKS endpoint) |
| PostgreSQL | Task and audit storage |
| RabbitMQ | Event consumption for SSE |
| Dragonfly | Rate limiting, session cache |
| Kong | Routes external traffic to this service |
