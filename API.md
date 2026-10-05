# API

Base path `/articles`. Every request needs the header `API-Version: v1`.

_Status as of 2026-10-05. Update this table when an endpoint changes._

| Method | Path | Params / body | Returns | Status |
|---|---|---|---|---|
| GET | `/articles` | `expirationDate?`, `replaced?` (default `false`) | 200 list | ✅ Works |
| GET | `/articles/{id}` | `replaces?` (unused) | 200 item | ✅ Works. Unknown id returns 500, not 404 (see [[Known Issues]] #4). |
| GET | `/articles/barcode/{barcode}` | `expirationDate` (required) | 200 item | ❌ Fails (see [[Known Issues]] #2) |
| POST | `/articles` | `ArticleItemDto` | 201 created item | ✅ Works |
| POST | `/articles/batch` | `ArticleItemDto[]` | 200 list | ❌ `saveAll` not implemented (500) |
| PUT | `/articles` | `ArticleItemDto` (with `id`) | 200 updated item | ✅ Works. Does a PATCH upstream. |
| DELETE | `/articles/{id}` | | 204 | ❌ `deleteById` not implemented (500) |

## Payload (`ArticleItemDto`)

```json
{
  "id": 1,
  "article_name": "Canned beans",
  "created_at": "2026-10-05T10:00:00.000+00:00",
  "expiration_date": "2027-03-01T00:00:00.000+00:00",
  "barcode": "7038010000000",
  "qr_code": null,
  "active": true,
  "expired": false,
  "placement": "Basement shelf 2",
  "replaced": false
}
```

## Conventions to keep (or change deliberately)

- Versioning by header, not path. A breaking change means `API-Version=v2` on a new handler.
- JSON fields are snake_case, matching the Supabase columns.
- Create returns `201` with the stored entity, including the generated `id`.
