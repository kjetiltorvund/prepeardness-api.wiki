# Known Issues

Bugs and gaps found by reading the code on 2026-10-05. Move an item to [[Roadmap]] when you schedule it, and delete it here when it's fixed.

Severity: 🔴 broken feature · 🟠 wrong behaviour · 🟡 cleanup

## 🔴 1. Expiry emails never send
`CheckExpirationDatesJob` calls `ArticleItemService.findAllByDatePassedExpirationDate`, which throws `UnsupportedOperationException`. Both hourly jobs fail every run, so the app's main purpose (reminders) doesn't work.

When implementing it, also fix the following:
- The "expired" job passes `new Date(epochSecond)`, but `Date` takes **milliseconds**, so the date ends up in January 1970. Use `Date.from(Instant.now())` or move to `LocalDate` (see #9).
- Exclude items that are `replaced` or not `active`, or they'll be emailed forever.
- Both jobs run hourly, so the same items get emailed 24×/day. Consider running once a day, or tracking what has already been notified (e.g. set `expired = true`).
- The recipient `kjetiltorvund@gmail.com` is hard-coded. Move it to config (`mail.recipient`).

## 🔴 2. `GET /articles/barcode/{barcode}` fails
- The path variable is `{barcode}`, but the method parameter is `barCode`, so Spring can't bind it → 500. Fix: `@PathVariable("barcode")`.
- The fallback `findByBarcode` builds `?barcode.eq=<value>`. The PostgREST syntax is `?barcode=eq.<value>`. The same mistake is in `findByQrCode` and `findByExpirationDate`.

## 🔴 3. Batch create and delete are stubs
`saveAll` and `deleteById` throw `UnsupportedOperationException`. There is a working-looking `deleteArticleItemById`, but its `createDeleteRequest` uses a relative URI (no `apiBaseUrl`) and sends no `apiKey` header. Fix that, then have `deleteById` delegate to it.

## 🟠 4. Not-found handling is inconsistent
`findById` returns `null` for unknown ids. The controller then passes that `null` to `ModelMapper.map`, which throws, so `GET /articles/{id}` returns 500 instead of 404. Errors are thrown as bare `RuntimeException` and become 500s. Consider a `NotFoundException` plus a `@ControllerAdvice` that maps it to 404.

## 🟠 5. Query values aren't URL-encoded
Barcodes, names and dates are concatenated straight into the URL. A value with `&`, `+`, a space, etc. will break the request or change its meaning. Use `URLEncoder.encode(value, UTF_8)` or a small query builder.

## 🟠 6. Cache can serve stale or `null` entries
`findById` and `readArticleItemById` share the `articles` cache with key `#id`, and `null` results get cached as well. Add `unless = "#result == null"`.

## 🟡 7. Duplicate / dead code in `ArticleItemServiceImpl`
- `createArticleItem` vs `save`, `readArticleItemById` vs `findById`, `patchUpdateArticleItem` (which actually sends a PUT) vs `updateArticleItem`, `deleteArticleItemById` vs `deleteById`. Pick one of each and slim down the interface.
- `findByArticleName` is unused.
- `createPostRequest(String, CreateArticleItemDto)` creates its own `new ObjectMapper()` instead of using the injected one.
- `readArticleItemById` strips `[`/`]` from the body by string slicing.

## 🟡 8. Unused / unpersisted fields
- The `replaces` request param on `GET /articles/{id}` is unused.
- `ArticleItem.daysUntilExpired` isn't in the DTO, so it's never filled. Either compute it in the mapper or drop it.
- `ArticleItem.replaced = false` is missing `@Builder.Default` (Lombok warning; harmless while the default is `false`).

## 🟡 9. `java.util.Date` everywhere
Expiry is a calendar date, not an instant. Switching to `LocalDate` would remove the timezone handling in the jobs and in `findByBarcodeAndExpirationDate`. This is an API change, so record it in the [[Decision Log]].

## 🟡 10. Batch endpoint inconsistencies
`POST /articles/batch` has no `@Valid` and returns 200, not 201.
