# 🏗️ System Architecture

Talkie is divided into a **React Frontend SPA** and a **NestJS Backend API Server**, communicating over HTTP/REST and WebSockets.

## High-Level Diagram

```mermaid
graph TD
    Client[Client Browser<br/>React + Chakra UI + Vite]
    
    Client -- HTTP/REST --> API[NestJS API Server]
    Client -- WebSocket --> Socket[Socket.IO Gateway]
    
    API --> Postgres[(PostgreSQL<br/>Core Data)]
    API --> Mongo[(MongoDB<br/>Audit Logs)]
    API --> Redis[(Redis<br/>Cache/Queue/Presence)]
    API --> Elastic[(Elasticsearch<br/>Search)]
    
    Socket --> Redis
    Socket --> Postgres
```

## NestJS Backend Architecture

The backend pipeline enforces strict security and processing rules:
1. **ThrottlerGuard** - Rate limiting to prevent abuse.
2. **JwtGuard** - Verifies authentication state.
3. **PermissionsGuard** - Validates CASL-based permissions.
4. **Interceptors** - Correlation IDs, Logging, Cache, and Payload Transformation.

### Core Modules
- **Auth Module**: Handles JWT, OAuth, 2FA, and password resets.
- **Servers & Channels Modules**: Manages server logic, discovery, invites, and channel management.
- **Messages Module**: Chat gateway, message handling, threads, and Elasticsearch integration.
- **Mail Module**: BullMQ email queue and workers.
- **Audit Module**: MongoDB-backed immutable audit logging.

## Data Flow Patterns

| Pattern | Example | Flow |
|---------|---------|------|
| **Request-Response** | Create message | Client → Controller → Service → DB → Response |
| **Event-Driven** | Message broadcast | Service → EventBus → ChatGateway → Socket.IO → Clients |
| **Queued Processing** | Email delivery | EventBus → MailListener → BullMQ → MailWorker → SMTP |
| **Scheduled Jobs** | Message retention | Cron (midnight) → RetentionService → Bulk Delete |
