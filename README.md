# OptimetricHub — Backend

**Developer analytics from GitHub data.** OptimetricHub signs users in with GitHub, syncs their repositories, pull requests, commits, reviews, branches and languages into PostgreSQL, and turns that data into user-level and repository-level engineering metrics.

This is the Spring Boot API. The React dashboard lives in [Aptora-Gloria/frontend](https://github.com/Aptora-Gloria/frontend).

> Built by the Aptora-Gloria student team and presented as a university graduation project.

## What it does

- **GitHub OAuth login** → JWT-secured API (`/auth/login`, `/auth/me`)
- **Data ingestion** from the GitHub REST API: repositories, branches, commits, pull requests, reviews, languages — with idempotent writes and a per-repository **sync status** endpoint so the UI knows when data is ready
- **User metrics:** PR merge rate, PR size, review stats, commit-time analysis, language diversity, activity trend
- **Repository metrics:** overview, PRs, commits, reviews, branches, languages, activity, code quality, contributors and a health score

## Tech stack

| | |
|---|---|
| Language / framework | Java 17, Spring Boot 3.5 (Web, WebFlux `WebClient`, Security, OAuth2 Client, Data JPA, Validation) |
| Auth | GitHub OAuth2 + JWT (jjwt) |
| Data | PostgreSQL 15, SQL migrations under `src/main/resources/db/migration` |
| Testing | JUnit 5, Spring Boot Test, H2, **jqwik** property-based tests |
| Tooling | Maven, Spotless, Docker Compose |

## Architecture

A **modular monolith with hexagonal (ports & adapters) modules**:

```
com.optimetric
├── auth      # GitHub OAuth login, JWT issuing, current user
├── github    # GitHub API client, ingestion use cases, persistence
├── metrics   # user & repository metric calculations
└── shared    # common domain types, exceptions, logging
```

Each module is split into `api` (controllers, request/response DTOs, mappers) → `application` (use cases and ports) → `domain` (models, value objects, domain services) ← `infrastructure` (HTTP client, JPA persistence). Controllers depend only on ports; `scripts/verify-repo-slice-architecture.sh` checks the layering rules of the `github` module.

## Running locally

```bash
# 1. Start PostgreSQL
docker compose up -d

# 2. Register your own GitHub OAuth app (callback: http://localhost:5173/auth/callback)
export GITHUB_CLIENT_ID=...
export GITHUB_CLIENT_SECRET=...
export JWT_SECRET=$(openssl rand -hex 32)

# 3. Run the API on http://localhost:8080
./mvnw spring-boot:run
```

Run the tests with `./mvnw test`.

## Documentation

Module-level docs (API, DB schema and flow for `auth`, `github` and `metrics`), metric definitions and the demo walkthrough are indexed in [`docs/README.md`](docs/README.md). The OpenAPI spec is in [`openapi.json`](openapi.json).

## Team

Developed by the [Aptora-Gloria](https://github.com/Aptora-Gloria) team. Backend led by [Arif Erarslan](https://github.com/arifferarslan).
