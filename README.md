# LEXFLOW

LEXFLOW is an AI-assisted contract analysis platform designed to summarize contracts, extract key clauses, and highlight potential risks.

## Repository status

The repository contains initial service directories and infrastructure configuration, but several source areas are placeholders or incomplete:

- `Backend/` - planned FastAPI backend
- `Frontend/` - planned React interface
- `ai-service/` - planned model service
- `api-gateway/` - planned API gateway
- `docker-compose.yml` - local PostgreSQL and Redis infrastructure

No complete end-to-end setup is available yet.

## Local infrastructure

Start the database and cache with Docker Compose:

```bash
docker compose up -d postgres redis
```

The Compose configuration provides:

- PostgreSQL 16 on port `5432`
- Redis 7 on port `6379`

Default local credentials are defined in `docker-compose.yml` and must be replaced before any shared or production deployment.

## Recommended MVP

- Secure document upload and text extraction
- Contract summary and clause categorization
- Rule-based and AI-assisted risk scores
- Source snippets for every generated finding
- Request tracing and structured audit logs
- Authentication and per-user document isolation
- Tests for extraction, analysis, and API contracts

## Safety

LEXFLOW is an assistive tool, not a replacement for legal counsel. A production system should clearly separate model output from verified contract facts and require human review for legal decisions.

## Development checklist

Before treating LEXFLOW as runnable, complete:

1. Implement and document the backend entry point
2. Add frontend dependencies and scripts
3. Define service-to-service API contracts
4. Add database migrations and model schema
5. Add environment-variable examples
6. Add unit and integration tests
