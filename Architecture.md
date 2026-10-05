# Architecture

_Last reviewed: 2026-10-05_

## Overview

```
Client ──HTTPS──▶ Nginx (TLS, Let's Encrypt) ──▶ Spring Boot container :8080
                                                   │
                                                   ├── ArticleController  (/articles, header API-Version=v1)
                                                   │      └── ArticleItemService ──HTTP──▶ Supabase REST (PostgREST)
                                                   │                                          table: article_items
                                                   └── CheckExpirationDatesJob (@Scheduled, hourly)
                                                          └── EmailService ──SMTP──▶ Gmail
```

- **Runtime:** Java 21, Spring Boot 3.5.x, Maven.
- **Persistence:** no JPA/JDBC. `ArticleItemServiceImpl` calls the Supabase REST API directly with `java.net.http.HttpClient` and builds PostgREST query strings by hand (`?column=eq.value`).
- **Caching:** Spring cache `articles`. Reads are `@Cacheable` and every write evicts all entries.
- **Mapping:** ModelMapper converts between `ArticleItem` (domain), `ArticleItemDto` (API + Supabase JSON, snake_case via `@JsonProperty`), `CreateArticleItemDto` and `UpdateArticleDto`.
- **API versioning:** a request header (`API-Version: v1`), not a URL prefix.
- **Docs:** springdoc serves Swagger UI at `/swagger-ui.html`. Nginx blocks it in production.

## Code layout

```
no.kjetil.preparednessapi
├── App
├── config/                    Jackson, ModelMapper, OpenAPI, ApplicationConfig (HttpClient, CORS, cache…)
└── features/
    ├── articleitem/
    │   ├── controller/        ArticleController
    │   ├── domain/            ArticleItem
    │   ├── dtos/              ArticleItemDto, CreateArticleItemDto, UpdateArticleDto
    │   └── service/           ArticleItemService(+Impl), ArticleItemServiceProperties (supabase.*)
    ├── email/service/         EmailService(+Impl), EmailProperties (mail.*)
    └── scheduled/             CheckExpirationDatesJob
```

New features should get their own folder under `features/` using the same `controller / domain / dtos / service` split.

## Domain: `ArticleItem`

| Field | Type | Notes |
|---|---|---|
| `id` | long | Assigned by the database |
| `articleName` | String | |
| `createdAt` | Date | Set on save if missing |
| `expirationDate` | Date | |
| `daysUntilExpired` | int | Not in the DTO, so never persisted or returned |
| `expired` | boolean | Default `false`. Nothing updates it yet. |
| `barcode`, `qrCode` | String | Used for lookups |
| `active` | boolean | Default `true` |
| `placement` | String | Where the item is stored. Included in emails. |
| `replaced` | boolean | Default `false`. Filter on `GET /articles`. |

## Configuration

| Property | Env var | Purpose |
|---|---|---|
| `supabase.url` | `SUPABASE_URL` | Supabase project URL |
| `supabase.apiKey` | `SUPABASE_SECRET_API_KEY` | Sent as `apiKey` header |
| `mail.username` / `mail.password` | `MAIL_USERNAME` / `MAIL_PASSWORD` | Gmail SMTP (app password) |

Profile `local` reads `.env`. Only `/actuator/health` is exposed.

## Deployment

GitHub Actions (`deploy-kamatera.yaml`) runs the tests, pushes an immutable image to GHCR and deploys it to a Kamatera VPS with Docker Compose behind Nginx. Infrastructure templates are in `pulumi/`, and the bootstrap and deploy scripts are in `scripts/`. See [DEPLOYMENT.md](https://github.com/kjetiltorvund/prepeardness-api/blob/main/docs/DEPLOYMENT.md).
