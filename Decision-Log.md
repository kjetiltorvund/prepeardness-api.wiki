# Decision Log

Short records of decisions that shape the code. Add new entries at the top. Don't edit old ones: if a decision changes, add a new entry that supersedes the old one.

Template:

```
## NNN. Title
**Date:** YYYY-MM-DD · **Status:** Proposed | Accepted | Superseded by NNN
**Context:** what forced the decision
**Decision:** what we chose
**Consequences:** what gets easier / harder
```

---

## 003. Version the API with a request header
**Date:** _unknown (backfilled)_ · **Status:** Accepted
**Context:** The API needs room to evolve without breaking existing clients.
**Decision:** Controllers map on `headers = "API-Version=v1"` instead of a `/v1` path prefix.
**Consequences:** URLs stay stable. Clients *must* send the header, otherwise they get 404, which is easy to miss when testing with curl or a browser.

## 002. Deploy to a Kamatera VPS with Docker Compose and Nginx
**Date:** _unknown (backfilled)_ · **Status:** Accepted
**Context:** Needs cheap, simple hosting with TLS.
**Decision:** GitHub Actions builds an immutable GHCR image and deploys it over SSH to a VPS running Docker Compose. Nginx handles TLS (Let's Encrypt) and blocks everything except the API and `/actuator/health`.
**Consequences:** Full control and low cost. OS, certificate renewal and backups are maintained by hand.

## 001. Use the Supabase REST API instead of JDBC/JPA
**Date:** _unknown (backfilled)_ · **Status:** Accepted
**Context:** Data is hosted in Supabase. Production should not need a database password or a direct Postgres connection.
**Decision:** `ArticleItemServiceImpl` calls PostgREST over HTTPS with the secret API key.
**Consequences:** No DB credentials on the VPS. On the other hand, queries are hand-built strings (a source of bugs, see [[Known Issues]] #2 and #5), there are no transactions, and batch operations have to be built by hand. Revisit if the data model grows beyond one table.
