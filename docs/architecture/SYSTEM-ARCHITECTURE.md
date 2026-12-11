# GCA Pay - System Architecture

## Proposed Architecture

Frontend:
- Customer application
- Administration application
- Content management application

Backend:
- NestJS API
- Business logic
- Authentication integration
- Payment and operational workflows

Infrastructure:
- PostgreSQL
- MySQL where required
- Redis
- Keycloak
- Docker
- Nginx

Communication:
- REST APIs
- OpenAPI contracts
- Webhooks
- Background processing

## Architecture Decisions
The initial architecture is provisional.

Final service boundaries, database selection,
payment architecture and integrations will be
determined after requirements confirmation.

Avoid unnecessary microservices.
Prefer a maintainable architecture with clear modules.
